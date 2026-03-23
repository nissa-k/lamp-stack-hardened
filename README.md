# lamp-stack-hardened

> Déploiement d'un serveur LAMP sécurisé sur Debian 12 Trixie — avec Apache, FTP, SSL, firewall et détection d'intrusion.

---

## Description

**LampForge** est un projet de mise en place d'un serveur web LAMP complet sur Debian 12 Trixie. Il couvre la configuration réseau multi-interfaces, le déploiement d'Apache avec VirtualHosts, la sécurisation HTTPS par certificat SSL wildcard, un serveur FTP restreint, un pare-feu UFW, une protection anti-DDoS et un système de détection d'intrusion communautaire via CrowdSec.

---

## Stack technique

| Composant | Version |
|-----------|---------|
| OS | Debian 12 Trixie |
| Apache | 2.4.65 |
| vsftpd | 3.0.5 |
| CrowdSec | 1.4.6 |
| UFW | — |
| mod_evasive | — |
| OpenSSL | RSA 2048 bits |

---

## Architecture réseau

Trois interfaces réseau isolées :

| Interface | Réseau | Adresse IP | Mode |
|-----------|--------|------------|------|
| ens33 | Intranet | 192.168.10.10 | Statique |
| ens34 | Extranet | 150.10.0.10 | Statique |
| ens35 | NAT | DHCP | Dynamique |

---

## Installation & Configuration

### 1. Mise à jour système & Apache

```bash
apt update && apt upgrade -y && apt full-upgrade -y
apt install apache2 -y
mkdir -p /var/www/intranet && mkdir -p /var/www/extranet
chown -R www-data:www-data /var/www/ && chmod -R 755 /var/www/
```

### 2. VirtualHosts

Deux VirtualHosts configurés :
- **Intranet** → `192.168.10.10` / DocumentRoot : `/var/www/intranet`
- **Extranet** → `150.10.0.10` / DocumentRoot : `/var/www/extranet`

### 3. HTTPS — Certificat SSL Wildcard

Certificat auto-signé RSA 2048 bits, valable 365 jours, couvrant `*.valserac.local` :

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/wildcard.key \
  -out /etc/ssl/certs/wildcard.crt \
  -subj "/C=FR/ST=IDF/L=Paris/O=Valserac/CN=*.valserac.local"
```

Modules Apache activés :

```bash
a2enmod ssl && a2enmod rewrite && a2enmod headers
systemctl restart apache2
```

Ports déclarés dans `ports.conf` : `80`, `443`, `192.168.10.10:5501`, `192.168.10.10:5502`

Redirection HTTP → HTTPS active sur l'intranet (5501 → 5502).

### 4. Serveur FTP — vsftpd

```bash
apt install vsftpd -y
```

Deux comptes utilisateurs FTP :

| Utilisateur | Répertoire | Rôle |
|-------------|------------|------|
| devweb | /var/www | Accès complet sources web |
| graphiste | /var/www/extranet/img | Accès limité aux images |

Configuration `vsftpd.conf` : accès local uniquement, chroot activé, mode passif sur les ports `40000–40100`, liste blanche via `userlist`.

### 5. Firewall — UFW

Politique par défaut : **deny incoming**. Ouvertures minimales :

| Port / Plage | Action | Source |
|--------------|--------|--------|
| 22 | ALLOW IN | Anywhere |
| 80 | ALLOW IN | Anywhere |
| 443 | ALLOW IN | Anywhere |
| 5501/tcp | ALLOW IN | 192.168.10.0/24 |
| 5502/tcp | ALLOW IN | 192.168.10.0/24 |
| 21/tcp | ALLOW IN | 192.168.10.0/24 |
| 40000:40100/tcp | ALLOW IN | 192.168.10.0/24 |

### 6. Protection Anti-DDoS — mod_evasive

```bash
apt install libapache2-mod-evasive -y
mkdir -p /var/log/mod_evasive
chown -R www-data:www-data /var/log/mod_evasive
```

Bloque automatiquement les IPs dépassant les seuils configurés (`DOSPageCount`, `DOSSiteCount`, `DOSBlockingPeriod`).

### 7. Détection d'intrusion — CrowdSec

```bash
apt install crowdsec
```

CrowdSec analyse les logs Apache et bloque les IPs malveillantes via des listes communautaires (CAPI). Enregistrement LAPI local et CAPI cloud actifs au démarrage.

---

## Résultats de performance (ApacheBench)

Test : 200 requêtes, 20 connexions simultanées

| Métrique | Valeur |
|----------|--------|
| Requêtes totales | 200 |
| Requêtes échouées | 0 |
| Requêtes/seconde | 1825.47 req/s |
| Temps moyen/requête | 10.956 ms |
| Débit | 19568.51 KB/s |
| Requête la plus longue | 41 ms |

---

## Récapitulatif des services

| Service | Version | Statut | Démarrage auto |
|---------|---------|--------|----------------|
| apache2 | 2.4.65 | Actif | Oui |
| vsftpd | 3.0.5 | Actif | Oui |
| ufw | — | Actif | Oui |
| crowdsec | 1.4.6 | Actif | Oui |

---

## Auteur

**Nissa Karadag** — Réalisé sur Debian 12 Trixie
