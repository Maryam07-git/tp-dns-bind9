# TP Service DNS : serveur BIND9

TP du cours **Services Réseaux Avancés** (L3 GLSI, ESP-UCAD, 2026-2027), encadré par Dr Keba GUEYE.

**Auteure :** Ndeye Marieme GUEYE

## Objectif

Le TP comporte deux parties :

1. **Explorer la hiérarchie DNS réelle** depuis Windows avec `nslookup` et `Resolve-DnsName` : serveurs racine, domaine `.sn`, domaine `esp.sn`, réponses avec et sans autorité.
2. **Installer et configurer un serveur DNS BIND9** sur Ubuntu pour gérer la zone `glsi.local` et sa zone inverse, puis le tester avec `nslookup` et `dig`.

## Environnement

- Machine virtuelle Ubuntu sous VirtualBox
- Carte `enp0s3` en NAT (`10.0.2.15`) pour l'accès à Internet
- Carte `enp0s8` avec l'adresse fixe `192.168.1.9/24` : c'est l'adresse du serveur DNS
- BIND9 (paquets `bind9`, `bind9utils`, `bind9-doc`)

## Contenu du dépôt

```
tp-dns-bind9/
├── README.md
├── Rapport_TP_DNS.docx        # rapport complet avec les captures d'écran
└── config/
    ├── named.conf.options     # options générales du serveur
    ├── named.conf.local       # déclaration des zones
    └── zones/
        ├── db.glsi            # zone directe glsi.local
        └── db.inv             # zone inverse 1.168.192.in-addr.arpa
```

Sur la machine, ces fichiers se placent ici :

- `named.conf.options` et `named.conf.local` dans `/etc/bind/`
- `db.glsi` et `db.inv` dans `/etc/bind/zones/` (dossier à créer)

## Configuration réalisée

**Options du serveur.** Le serveur écoute sur `127.0.0.1` et `192.168.1.9`. Les requêtes et la récursivité sont limitées à la machine locale et au réseau `192.168.1.0/24`, pour ne pas avoir de résolveur ouvert. Les requêtes externes passent par les forwarders `8.8.8.8` et `1.1.1.1`, et la validation DNSSEC est activée.

**Zone directe `glsi.local`.** Elle contient :

- le serveur de noms `ns1`
- les machines `www` (`192.168.1.10`), `mail` (`192.168.1.9`) et `cl1` (`192.168.1.11`)
- un alias `web` qui pointe vers `www` (CNAME)
- un enregistrement MX de priorité 10 vers `mail.glsi.local.`

**Zone inverse `1.168.192.in-addr.arpa`.** Elle contient les enregistrements PTR de `ns1`, `www`, `mail` et `cl1`.

## Vérification et tests

Vérification de la syntaxe avant de redémarrer le service :

```bash
sudo named-checkconf
sudo named-checkzone glsi.local /etc/bind/zones/db.glsi
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/zones/db.inv
sudo systemctl restart named
```

Résultats obtenus (détails et captures dans le rapport) :

- `www.glsi.local` donne `192.168.1.10`, avec le drapeau `aa` (réponse faisant autorité)
- `web.glsi.local` renvoie le CNAME vers `www.glsi.local.` puis l'adresse
- Le MX de `glsi.local` est `10 mail.glsi.local.`
- La résolution inverse de `192.168.1.10` donne `www.glsi.local.`
- `google.com` passe par les forwarders (pas de drapeau `aa`) et la deuxième requête vient du cache

## Points à retenir

- Les noms complets se terminent par un **point** (`ns1.glsi.local.`), sinon BIND rajoute le nom de la zone.
- Le **serial** doit être augmenté à chaque modification d'une zone.
- Un **CNAME** ne se met jamais à l'apex de la zone.
- `named-checkzone` vérifie la syntaxe, pas le contenu : une mauvaise adresse IP passe sans erreur.
- Le message `.local is reserved for Multicast DNS` affiché par `dig` est un simple avertissement.
