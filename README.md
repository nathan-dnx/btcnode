# Bitcoin Full Node & Electrum Server Deployment (Bitcoind + Tor + Fulcrum)

## 1. Project Overview
Déploiement d'un nœud complet Bitcoin (**Bitcoin Core / `bitcoind`**) sur un VPS Linux OVH, intégré à **Tor** pour la confidentialité réseau, géré en tant que service `systemd` avec démarrage automatique, et couplé à un serveur Electrum (**Fulcrum**) pour l'indexation des adresses et la connexion d'un wallet.

---

## 2. Architecture & Component Selection
* **Bitcoin Core (`bitcoind` / `bitcoin-cli`) :** implémentation de référence pour la validation complète des blocs et des transactions sans tiers de confiance.
* **Tor (`tor`) :** couche d'anonymisation réseau permettant de masquer l'adresse IP publique du VPS et d'acheminer le trafic P2P Bitcoin via des connexions `.onion`.
* **Fulcrum :** serveur Electrum haute performance en C++ indexant la blockchain locale depuis `bitcoind` pour servir des wallets légers (Electrum / Sparrow).
* **Stockage dédié (`/data`) :** volume additionnel dédié pour héberger la blockchain Bitcoin et l'index Electrum afin d'éviter la saturation de la partition système.

---

## 3. Storage & System Preparation
Lors de la synchronisation initiale, la partition système (`/dev/sda1`) a atteint **100 % d'occupation**. Pour résoudre cette contrainte :
1. Formatage et montage du volume additionnel sur `/data`.
2. Configuration du montage persistant dans `/etc/fstab` afin que le disque soit disponible dès le démarrage avant le lancement des services.
3. Déplacement du répertoire de données Bitcoin (`datadir`) vers `/data/bitcoin` et mise à jour de `bitcoin.conf` en conséquence.

---

## 4. Bitcoin Core Installation & Configuration

### 4.1 Téléchargement et installation
Téléchargement de l'archive Bitcoin Core dans `~/downloads`, vérification des empreintes SHA256/GPG, extraction et installation des binaires dans `/usr/local/bin` :

```bash
mkdir -p ~/downloads && cd ~/downloads
# Téléchargement de l'archive officielle Bitcoin Core + SHA256SUMS + SHA256SUMS.asc
sha256sum --ignore-missing --check SHA256SUMS
tar -xvf bitcoin-*.tar.gz
sudo install -m 0755 -o root -g root -t /usr/local/bin bitcoin-*/bin/*
bitcoind --version
```

### 4.2 Configuration de Tor (`/etc/tor/torrc`)
Activation du port de contrôle et de l'authentification par cookie pour permettre à `bitcoind` de créer automatiquement son service caché et de router ses pairs via Tor :

```ini
ControlPort 9051
CookieAuthentication 1
CookieAuthFileGroupReadable 1
```

L'utilisateur système exécutant `bitcoind` est ajouté au groupe `debian-tor` puis le service est redémarré :

```bash
sudo usermod -aG debian-tor $USER
sudo systemctl enable --now tor
sudo systemctl restart tor
```

### 4.3 Configuration du nœud (`~/.bitcoin/bitcoin.conf`)
Configuration du nœud complet avec serveur RPC local, indexation des transactions (`txindex=1`, requis pour Fulcrum) et routage via le proxy SOCKS5 local de Tor :

```ini
# Stockage sur le volume dédié
datadir=/data/bitcoin

# Mode serveur & indexation complète (pour Fulcrum)
server=1
txindex=1
daemon=0

# Sécurité RPC (restreint à localhost, authentification cookie / rpcauth)
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcport=8332

# Confidentialité réseau via Tor
proxy=127.0.0.1:9050
listen=1
listenonion=1
onlynet=onion
```

---

## 5. Systemd Service & Auto-start

Création de l'unité `/etc/systemd/system/bitcoind.service` afin de lancer automatiquement le nœud au démarrage du VPS après le montage de `/data` et le lancement de Tor :

```ini
[Unit]
Description=Bitcoin Core Daemon
After=network-online.target local-fs.target tor.service
Wants=network-online.target

[Service]
Type=simple
User=adm-mesifi
ExecStart=/usr/local/bin/bitcoind -conf=/home/adm-mesifi/.bitcoin/bitcoin.conf
ExecStop=/usr/local/bin/bitcoin-cli -conf=/home/adm-mesifi/.bitcoin/bitcoin.conf stop
Restart=on-failure
RestartSec=10
TimeoutStopSec=600

[Install]
WantedBy=multi-user.target
```

Activation et vérification :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now bitcoind
sudo systemctl status bitcoind --no-pager
```

---

## 6. Electrum Server (Fulcrum)
Une fois la synchronisation de `bitcoind` engagée avec `txindex=1`, déploiement de **Fulcrum** connecté en local au RPC de `bitcoind` (`127.0.0.1:8332`) avec base de données dédiée sur `/data/fulcrum` et exposition SSL (`50002`) :

* **Connexion RPC :** `bitcoind = 127.0.0.1:8332` (authentification synchronisée avec `bitcoin.conf`).
* **Certificat TLS :** génération d'un certificat auto-signé (`openssl req -newkey rsa:2048 ...`) pour chiffrer la connexion entre le client Electrum et le serveur Fulcrum.
* **Service dédié :** exécution via `systemd` dépendant de `bitcoind.service`.

---

## 7. Node Monitoring & Verification Commands
Commandes utilisées pour suivre la synchronisation, vérifier les connexions Tor et contrôler l'état des services :

```bash
# Avancement de la synchronisation blockchain et espace disque
bitcoin-cli getblockchaininfo

# Vérification du routage Tor (adresses .onion et pairs)
bitcoin-cli getnetworkinfo
bitcoin-cli getpeerinfo | grep -E "addr|network"

# Vérification des services et des logs
systemctl status bitcoind tor --no-pager
journalctl -u bitcoind -n 50 --no-pager
```

---

## 8. Troubleshooting
* **Saturation critique de la partition racine (`/dev/sda1` à 100 %) :** la synchronisation initiale dans le répertoire par défaut `~/.bitcoin` a saturé le disque principal du VPS, bloquant `bitcoind` et les commandes système. **Résolution :** arrêt propre de `bitcoind`, nettoyage de l'espace libérable, montage persistant du volume additionnel sur `/data` via `/etc/fstab`, puis migration des blocs vers `/data/bitcoin` via l'option `datadir`.
* **Permissions Tor (`CookieAuthentication`) :** `bitcoind` ne pouvait initialement pas lire le cookie d'authentification Tor sur le port `9051`. **Résolution :** ajout de `CookieAuthFileGroupReadable 1` dans `/etc/tor/torrc`, ajout de l'utilisateur au groupe `debian-tor` et redémarrage des deux services.
* **Accès VPS post-TP :** le VPS OVH utilisé durant le workshop n'est plus accessible (`Network is unreachable`), le présent rapport consolide donc l'architecture, les fichiers de configuration et les résolutions d'incidents appliqués lors du déploiement.
