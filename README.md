# Compte-rendu — TD Bitcoind 101 (Bitcoin Core + Tor + Fulcrum)

## 1. Environnement
* **Serveur :** VPS OVH (`vps-d2d98f1b.vps.ovh.net`), utilisateur `adm-mesifi` (Debian Linux, 8 vCPU, 22 Go RAM).
* **Stockage :** partition système `/dev/sda1` (~200 Go) + volume additionnel `/dev/sdb` (1 To) monté sur `/data`.
* **Stack déployée :** Bitcoin Core (`bitcoind` / `bitcoin-cli`), Tor (`tor`), serveur Electrum (**Fulcrum**) avec SSL.

---

## 2. Partie 1 — Déploiement du nœud Bitcoin (`bitcoind`)

### 2.1 Téléchargement, vérification et installation
Téléchargement de Bitcoin Core dans `~/downloads`, vérification de l'intégrité (`SHA256SUMS`) et des signatures GPG des builders (`SHA256SUMS.asc`), puis installation système dans `/usr/local/bin` :

```bash
mkdir -p ~/downloads && cd ~/downloads
# Téléchargement de l'archive officielle Bitcoin Core, SHA256SUMS et SHA256SUMS.asc
sha256sum --ignore-missing --check SHA256SUMS
gpg --verify SHA256SUMS.asc SHA256SUMS
tar -xvf bitcoin-*.tar.gz
sudo install -m 0755 -o root -g root -t /usr/local/bin bitcoin-*/bin/*
bitcoind --version
```

### 2.2 Stockage dédié (`/data`)
La synchronisation initiale dans `~/.bitcoin` a saturé la partition racine `/dev/sda1` à **100 %**. Le volume de 1 To (`/dev/sdb`) a été formaté en `ext4`, monté sur `/data` avec persistance dans `/etc/fstab`, puis utilisé pour stocker la blockchain et les index (`datadir=/data/bitcoin`).

### 2.3 Configuration (`~/.bitcoin/bitcoin.conf`) et authentification RPC
Génération d'un hash `rpcauth` via le script officiel `rpcauth.py` afin de ne jamais stocker le mot de passe RPC en clair dans la configuration :

```bash
wget [https://raw.githubusercontent.com/bitcoin/bitcoin/master/share/rpcauth/rpcauth.py](https://raw.githubusercontent.com/bitcoin/bitcoin/master/share/rpcauth/rpcauth.py)
python3 rpcauth.py tduser
```

Configuration appliquée (mode serveur, `txindex=1` requis par Fulcrum, ZMQ et routage Tor) :

```ini
# Stockage sur le disque de 1 To
datadir=/data/bitcoin

# Mode serveur & indexation complète
server=1
txindex=1
daemon=1

# Configuration RPC
rpcport=8332
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
whitelist=127.0.0.1
rpcauth=tduser:<salt>$<hmac-sha256>

# Flux ZMQ
zmqpubrawblock=tcp://127.0.0.1:28332
zmqpubrawtx=tcp://127.0.0.1:28333
zmqpubhashblock=tcp://127.0.0.1:28334

# Intégration Tor (IPv4, IPv6 et Onion via proxy SOCKS5)
proxy=127.0.0.1:9050
listen=1
bind=127.0.0.1
onlynet=ipv4
onlynet=ipv6
onlynet=onion
```

### 2.4 Démarrage automatique (`systemd`)
Déploiement de `/etc/systemd/system/bitcoind.service` avec lancement automatique au boot (`systemctl enable --now bitcoind`), redémarrage sur erreur et directives de durcissement (`PrivateTmp=true`, `ProtectSystem=full`, `NoNewPrivileges=true`, `MemoryDenyWriteExecute=true`) :

```ini
[Unit]
Description=Bitcoin daemon
After=network-online.target local-fs.target tor.service
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/bitcoind -daemon \
  -pid=/run/bitcoind/bitcoind.pid \
  -conf=/home/adm-mesifi/.bitcoin/bitcoin.conf \
  -datadir=/data/bitcoin \
  -startupnotify="systemd-notify --ready"
Type=notify
PIDFile=/run/bitcoind/bitcoind.pid
User=adm-mesifi
RuntimeDirectory=bitcoind
Restart=on-failure
TimeoutStartSec=infinity
TimeoutStopSec=600
PrivateTmp=true
ProtectSystem=full
NoNewPrivileges=true
MemoryDenyWriteExecute=true

[Install]
WantedBy=multi-user.target
```

### 2.5 Intégration Tor (`/etc/tor/torrc`)
Activation du port de contrôle Tor et de l'authentification par cookie lisible par le groupe `debian-tor` :

```ini
ControlPort 9051
CookieAuthentication 1
CookieAuthFileGroupReadable 1
```

```bash
sudo usermod -aG debian-tor adm-mesifi
sudo systemctl enable --now tor
sudo systemctl restart tor bitcoind
```

### 2.6 Vérification du nœud et de la masse monétaire
Commandes utilisées pour contrôler la synchronisation, la connectivité Tor et auditer localement l'offre en circulation sans tiers de confiance :

```bash
bitcoin-cli getblockchaininfo
bitcoin-cli getnetworkinfo
bitcoin-cli getconnectioncount
bitcoin-cli -rpcclienttimeout=0 gettxoutsetinfo
```

* **Audit de la masse monétaire (`gettxoutsetinfo`) :** cette commande parcourt l'ensemble du set UTXO local (`chainstate`) et calcule `total_amount` ainsi que son empreinte (`hash_serialized_3`). En comparant cette somme au calendrier d'émission théorique (50 BTC divisés par 2 tous les 210 000 blocs, hors les 50 BTC non dépensables du bloc genesis), on vérifie directement le plafond des 21 millions — le léger écart négatif correspondant aux pièces définitivement retirées de l'UTXO set (coinbases dupliquées BIP30, sorties `OP_RETURN`, récompenses partiellement non réclamées).

---

## 3. Partie 2 — Serveur Electrum (Fulcrum)

### 3.1 Installation et certificat SSL
Téléchargement de Fulcrum, création du répertoire dédié et génération du certificat TLS auto-signé pour chiffrer les connexions wallet sur le port `50002` :

```bash
mkdir -p ~/fulcrum && cd ~/fulcrum
openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 -keyout key.pem -out cert.pem
```

### 3.2 Configuration (`fulcrum.conf`), bannière et service `systemd`
Configuration de Fulcrum connecté au RPC local de `bitcoind`, avec bannière personnalisée (`banner.txt`) et gestion par `systemd` (`After=bitcoind.service`) :

```ini
datadir = /data/fulcrum
bitcoind = 127.0.0.1:8332
rpcuser = tduser
rpcpassword = <mot-de-passe>

ssl = 0.0.0.0:50002
cert = /home/adm-mesifi/fulcrum/cert.pem
key = /home/adm-mesifi/fulcrum/key.pem

banner = /home/adm-mesifi/fulcrum/banner.txt
db_mem = 5000
```

* **Connexion wallet :**
  * **Electrum :** `electrum --oneserver --server vps-d2d98f1b.vps.ovh.net:50002:s`
  * **Sparrow :** *Preferences → Server → Private Electrum*, hôte `vps-d2d98f1b.vps.ovh.net`, port `50002`, SSL activé.

---

## 4. Incidents rencontrés & limites du rendu
* **Saturation du disque principal (`/dev/sda1` à 100 %) :** la synchronisation par défaut dans `~/.bitcoin` a rempli la partition système. Résolu en montant le disque additionnel `/dev/sdb` (1 To) sur `/data` de manière persistante via `/etc/fstab` et en déplaçant `datadir` vers `/data/bitcoin`.
* **Permissions du cookie Tor :** erreur initiale de lecture du cookie sur le port `9051`, résolue par `CookieAuthFileGroupReadable 1`, l'ajout de `adm-mesifi` au groupe `debian-tor` et le redémarrage des services.
* **Indisponibilité post-TP du VPS :** le VPS OVH (`vps-d2d98f1b.vps.ovh.net`) n'est plus accessible en SSH au moment du rendu (`Network is unreachable`), ce qui empêche de joindre des captures ou sorties RPC récentes. Le présent rapport documente fidèlement l'installation, la configuration et les correctifs effectivement appliqués sans fabriquer de journaux artificiels.
