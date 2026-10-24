 # Mission 1 :  Cartographier et justifier ses observations
## 1a. Qui répond ? 

**sudo nmap -sn 172.21.0.0/24**
* Nmap scan report for 172.21.0.10
* Nmap scan report for 172.21.0.11
* Nmap scan report for 172.21.0.13
* Nmap scan report for 172.21.0.14
* Nmap scan report for 172.21.0.1 --> gateway

**sudo nmap -sn 172.22.0.0/24**

* Nmap scan report for 172.22.0.12
* Nmap scan report for 172.22.0.13
* Nmap scan report for 172.22.0.14
* Nmap scan report for 172.22.0.1 --> gateway

## 1b. Quels ports, quels service ? 


## Scan Nmap — DMZ

**Commande exécutée :**

`nmap -sV -oN ~/tp2-traces/scan-dmz.txt 172.21.0.10,11,13,14`

### 172.21.0.10

```text
Nmap scan report for 172.21.0.10

PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.69 ((Unix))

MAC Address: 7A:36:D7:77:A5:22 (Unknown)
```

### 172.21.0.11

```text
Nmap scan report for 172.21.0.11

PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.18 (Ubuntu Linux; protocol 2.0)

MAC Address: 5A:3F:D2:37:12:76 (Unknown)
```

### 172.21.0.13

```text
Nmap scan report for 172.21.0.13

Not shown: 1000 closed tcp ports (reset)

MAC Address: 5A:17:65:06:69:A2 (Unknown)
```

### 172.21.0.14

```text
Nmap scan report for 172.21.0.14

All 1000 scanned ports on 172.21.0.14 are in ignored states.
Not shown: 1000 closed tcp ports (reset)

MAC Address: EE:8D:23:B4:B7:55 (Unknown)
```


## Scan Nmap — LAN

**Commande exécutée :**

`nmap -sV -oN ~/tp2-traces/scan-lan.txt 172.22.0.12,13,14`

### 172.22.0.12

```text
Nmap scan report for 172.22.0.12
Not shown: 999 closed tcp ports (reset)

PORT     STATE SERVICE VERSION
3306/tcp open  mysql   MySQL 8.0.43

MAC Address: EE:F9:A8:92:B3:56 (Unknown)
```

### 172.22.0.13

```text
Nmap scan report for 172.22.0.13
Not shown: 998 closed tcp ports (reset)

PORT    STATE SERVICE     VERSION
139/tcp open  netbios-ssn Samba smbd 4
445/tcp open  netbios-ssn Samba smbd 4

MAC Address: 62:CB:A4:6E:58:D0 (Unknown)
```

### 172.22.0.14

```text
Nmap scan report for 172.22.0.14
All 1000 scanned ports on 172.22.0.14 are in ignored states.
Not shown: 1000 closed tcp ports (reset)

MAC Address: 3A:B3:F8:45:A9:E7 (Unknown)
```


## Scan Nmap — Redis

**Commande exécutée :**

`nmap -sV -p6379 -oN ~/tp2-traces/scan-redis.txt 172.21.0.13`

### 172.21.0.13

```text
Nmap scan report for 172.21.0.13

PORT     STATE SERVICE VERSION
6379/tcp open  redis   Redis key-value store 7.4.11

MAC Address: 5A:17:65:06:69:A2 (Unknown)
```
**Quelles cibles sont restées discrètes ?**

Aucun port n'a été ouvert n'a été détecté pendant le scan:

```
* 172.21.0.14
* 172.22.0.14
```

**Pourquoi « hôte vivant » et « aucun port ouvert trouvé » ne se contredisent-ils pas ?**

Un service peut tourner sans forcément exposer de ports, ou même les ports ouverts peuvent être en dehors du range du scan.

**Avez-vous testé tous les ports et UDP ?**

Non, car scanner des ports UDP prendrait trop de temps, si on veut scanner des ports UDP, il faut les lister.

### Scan SNMP - 172.22.0.14


`sudo nmap -sU -sV -p161 172.22.0.14`

```Nmap scan report for 172.22.0.14
Host is up (0.0026s latency).

PORT    STATE SERVICE VERSION
161/udp open  snmp    SNMPv1 server; SNMP Laboratories (formerly 'pysnmp') SNMPv3 server (public)
MAC Address: 3A:B3:F8:45:A9:E7 (Unknown)
Service Info: Host: enum-edge-router-01
```

## 1c. Comparer deux façons de scanner

## 1d. Un script pour une question précise


### 1. Informations supplémentaires révélées par NSE

**Serveur Apache — 172.21.0.10**

Le script NSE `http-methods` a révélé que le serveur HTTP autorise potentiellement la méthode `TRACE`.

**Serveur Redis — 172.21.0.13**

Le script `redis-info` a révélé plusieurs informations :

- Version : Redis 7.4.11
- Rôle : master
- Clients connectés : 1
- Interfaces d'écoute : `*` et `-::*`

La configuration indique que Redis écoute sur toutes les interfaces IPv4 et IPv6.

### 2. Différence entre deux scans

Lors du premier scan TCP de `172.21.0.13`, aucun port ouvert n'avait été détecté.

En ciblant spécifiquement le port `6379/TCP`, Nmap a découvert un service Redis 7.4.11.

Cela s'explique par le fait que Nmap ne teste par défaut que les 1000 ports TCP les plus courants.

**Conclusion :** l'absence de ports ouverts détectés ne signifie pas qu'aucun service n'est présent sur la machine.

### 3. Deux observations utiles à un attaquant et à un défenseur

#### Observation 1 — Méthode HTTP TRACE

- **Preuve :** le script NSE `http-methods` signale `Potentially risky methods: TRACE`.
- **Pour un attaquant :** identifier une fonctionnalité HTTP pouvant présenter un risque.
- **Pour un défenseur :** vérifier si TRACE est nécessaire et la désactiver dans le cas contraire.
- **Limite :** aucune vulnérabilité exploitable n'a été démontrée.

#### Observation 2 — Configuration Redis

- **Preuve :** le script `redis-info` indique `Bind addresses: *`.
- **Pour un attaquant :** identifier un service qui écoute sur toutes les interfaces réseau IPv4.
- **Pour un défenseur :** limiter l'écoute aux interfaces nécessaires et filtrer les accès au service.
- **Limite :** cette information ne prouve pas que Redis est accessible depuis n'importe quel réseau ni qu'un accès non autorisé est possible.


# Mission 2 :  Faire parler les services

## 2a. SMB : qu'est-ce qui change avec un compte

### SMB — Analyse des partages

**Quels partages existent ?**

Le serveur SMB `172.22.0.13` possède trois partages :

- `public` : partage de fichiers accessible en invité.
- `staff` : partage réservé aux utilisateurs autorisés.
- `IPC$` : partage utilisé pour les communications internes SMB.

**Lequel se lit en invité ?**

Le partage `public` est accessible sans authentification. Il permet de consulter les fichiers `WELCOME.txt` et `policy.txt`.

Le partage `staff` refuse l'accès en invité avec l'erreur `NT_STATUS_ACCESS_DENIED`. Ce refus est normal et indique que les permissions limitent l'accès au partage.

**Quelles informations utiles le document public révèle-t-il ?**

Le fichier `policy.txt` révèle plusieurs informations internes :

- Les sauvegardes sont effectuées chaque nuit.
- Elles utilisent un compte de service nommé `adminservice`.
- Le service NOC peut être contacté à l'adresse `noc@enum.lab`.
- Le réseau interne est réservé aux usages professionnels autorisés.

Ces informations peuvent être utiles à un attaquant, notamment le nom du compte `adminservice`, qui pourrait servir de point de départ pour rechercher d'autres accès.

Cependant, aucun mot de passe ni accès non autorisé n'a été découvert à ce stade.


### SMB — Accès au partage staff

**Qu'obtenez-vous de plus avec le compte fourni ?**

Avec le compte `jdoe`, nous pouvons accéder au partage `staff`, qui était inaccessible en invité.

Le fichier `staff_roster.txt` révèle :
- Un annuaire interne contenant les noms, identifiants, départements et adresses e-mail des employés.
- Des informations sur le fonctionnement des sauvegardes.
- Un avertissement concernant le stockage du mot de passe de sauvegarde dans la base MySQL.

**Quel compte de service apparaît dans les documents ?**

Le compte `adminservice` est utilisé pour effectuer les sauvegardes nocturnes.

Le document indique que son mot de passe devrait être conservé uniquement dans le gestionnaire de mots de passe de l'équipe, mais qu'il pourrait également être stocké dans la table `system_config` de MySQL.

**L'accès au partage public est-il forcément un défaut ?**

Non, un partage public n'est pas forcément un problème de sécurité.

Cela dépend des documents qui y sont publiés. Si les fichiers sont destinés à être accessibles à tous et ne contiennent aucune information sensible, cet accès peut être légitime.

En revanche, publier des informations internes comme des noms de comptes de service ou des détails sur l'infrastructure peut faciliter la reconnaissance d'un attaquant.

## 2b. MySQL :inspection avec l'accès administrateur fourni

### Quelle donnée métier est sensible ?

La table `salaries` contient des informations confidentielles sur les employés :

- Les salaires annuels (`annual_salary`).
- Les coordonnées bancaires (`bank_account`).
- Un indicateur de confidentialité (`confidential = 1`).

Ces données sont sensibles car elles concernent les informations financières et personnelles des employés.

### Quel secret technique est stocké de façon lisible ?

La table `system_config` contient les identifiants utilisés pour les sauvegardes :

- **Compte :** `adminservice`
- **Mot de passe :** `BaK-2024-c0ld!`

Le mot de passe est stocké en clair dans la base de données, ce qui représente un risque de sécurité.

### Quel est le lien avec le compte mentionné dans SMB ?

Dans le fichier `staff_roster.txt` du partage SMB `staff`, nous avions découvert que le compte `adminservice` était utilisé pour les sauvegardes nocturnes.

Le document précisait également que son mot de passe devait être conservé dans le gestionnaire de mots de passe de l'équipe et non dans la table `system_config`.

La consultation de MySQL confirme que ce mot de passe est effectivement stocké en clair dans cette table.

### Qu'avons-nous prouvé et que reste-t-il à vérifier ?

**Ce qui est prouvé :**

- Le compte `root` fourni permet de consulter les données sensibles.
- Les salaires et coordonnées bancaires des employés sont accessibles avec ce compte.
- Le mot de passe du compte `adminservice` est stocké en clair dans MySQL.
- Le compte `adminservice` est mentionné à la fois dans les documents SMB et dans la configuration MySQL.

**Ce qui reste à vérifier :**

- Si le mot de passe découvert fonctionne réellement sur un autre service.
- Quels sont les privilèges exacts du compte `adminservice`.
- Si d'autres utilisateurs disposent d'un accès à ces informations sensibles.

**Conclusion :** nous avons démontré une mauvaise pratique de stockage des secrets, mais pas un accès non autorisé à MySQL ni une exploitation du mot de passe sur un autre service.

## 2c. NMP : le profil d'un équipement

**Partie générée avec IA car j'ai eu du mal à comprendre  et synthétisé ce que j'ai trouvé**

### 1. Modèle, nom, contact et emplacement

La commande `snmpwalk -v2c -c public 172.22.0.14 1.3.6.1.2.1.1` a permis de récupérer les informations suivantes :

| Information | Valeur |
|---|---|
| Modèle annoncé | Cisco ENUM-2901 |
| Version logicielle | Cisco IOS 15.7(3)M3 |
| Nom de l'équipement | enum-edge-router-01 |
| Contact | noc@enum.lab |
| Emplacement | HQ Datacenter - Rack 12 - Edge Rack |
| Uptime annoncé | 79 jours, 5 h 25 min |
| Community SNMP | public |

### 2. Quelles informations pourraient aider à préparer une attaque ?

Plusieurs informations récupérées via SNMP peuvent être utiles à un attaquant :

- **Modèle et version :** permettent de rechercher d'éventuelles vulnérabilités connues.
- **Nom de l'équipement :** donne des indications sur son rôle dans le réseau.
- **Emplacement :** révèle des informations sur l'organisation physique de l'infrastructure.
- **Contact :** fournit une adresse e-mail interne pouvant être utilisée pour préparer une attaque ciblée.

Ces informations facilitent la reconnaissance, mais ne prouvent pas qu'une vulnérabilité est exploitable.

### 3. Condition d'accès et protection adaptée

L'accès aux informations SNMP a été obtenu grâce à la community string `public`, utilisée avec SNMPv2c.

Cette chaîne est un secret partagé très courant et facilement devinable. De plus, SNMPv2c ne chiffre pas les communications.

**Protections recommandées :**

- Utiliser SNMPv3 avec authentification et chiffrement.
- Limiter l'accès SNMP aux machines de supervision autorisées.
- Éviter les community strings par défaut comme `public`.

L'accès légitime des administrateurs aux informations de supervision doit être préservé.

### 4. Deux constats argumentés

#### Constat 1 — Exposition d'informations via SNMP

- **Preuve :** `snmpwalk` a permis de récupérer le modèle, la version, le nom et l'emplacement de l'équipement.
- **Condition d'accès :** connaissance de la community string `public` et accès réseau au service SNMP.
- **Risque :** divulgation d'informations facilitant la reconnaissance de l'infrastructure.
- **Protection :** utiliser SNMPv3 et restreindre les accès aux machines autorisées.

#### Constat 2 — Mot de passe de sauvegarde stocké en clair dans MySQL

- **Preuve :** la table `system_config` contient le compte `adminservice` et son mot de passe lisible.
- **Condition d'accès :** connexion à MySQL avec le compte administrateur `root` fourni pour le TP.
- **Risque :** récupération du secret par toute personne disposant des droits de lecture sur cette table.
- **Protection :** supprimer le mot de passe de la base, le renouveler et le conserver dans un gestionnaire de secrets sécurisé.

### 5. Quelles corrections apporter sans empêcher les accès légitimes ?

| Service | Correction | Accès à préserver |
|---|---|---|
| SMB public | Retirer les informations internes inutiles | Lecture des documents destinés au public |
| SMB staff | Maintenir les restrictions d'accès | Accès des employés autorisés |
| MySQL | Supprimer le mot de passe stocké en clair et le renouveler | Accès nécessaires aux administrateurs et au système de sauvegarde |
| SNMP | Passer à SNMPv3 et filtrer les accès | Supervision des équipements par les administrateurs |

### 6. Recoupement des informations SMB et MySQL

Le document SMB `staff_roster.txt` indique que le compte `adminservice` est utilisé pour les sauvegardes nocturnes.

La table MySQL `system_config` confirme que ce compte est configuré comme utilisateur de sauvegarde et que son mot de passe est stocké en clair.

Ce recoupement permet de relier les informations provenant de deux services différents.

**Limite :** nous avons confirmé la présence du compte et du secret dans MySQL, mais nous n'avons pas vérifié si ce mot de passe permet réellement de s'authentifier sur un autre service.

La comparaison détaillée de l'annuaire SMB avec les tables `employees` et `departments` reste à effectuer.


## 2d. Capturer puis expliquer une trace 


### Mission 2d — Analyse du PCAP

**1. Qui sollicite quel port ?**
- `172.22.0.1` (Kali) sollicite le port `445/TCP` de `172.22.0.13` (SMB).
- Le serveur répond par un paquet `SYN-ACK`, confirmant que le port est ouvert.

**2. Quelles preuves avons-nous ?**
- Le fichier `~/tp2-traces/reseau.pcapng` contient les paquets du scan TCP.
- Le trafic SNMP révèle la community `public` en clair.

**3. Qu'apprend un observateur sans voir notre terminal ?**
- Les adresses IP des machines qui communiquent.
- Les ports et protocoles utilisés.
- Le secret SNMP `public`, ainsi que les informations échangées.

**4. Un secret plus long suffirait-il ?**
Non. SNMPv2c transmet la community sans chiffrement, quelle que soit sa longueur. Il faudrait utiliser SNMPv3 avec chiffrement.

**5. Avons-nous prouvé qu'un IDS a déclenché une alerte ?**
Non. Nous avons capturé le trafic, mais aucune alerte IDS n'a été observée.

**6. Preuve, risque, protection et limite**
- **Preuve :** community `public` visible en clair dans le PCAP.
- **Risque :** interception du secret SNMP.
- **Protection :** SNMPv3 avec chiffrement.
- **Limite :** ne protège pas contre les accès abusifs réalisés avec des identifiants légitimes.

# Mission 3 :  Une version, une CVE, une preuve 


### Identification de la vulnérabilité

**Produit et version :** Apache HTTP Server 2.4.49 (Unix).

**Vulnérabilité identifiée :** CVE-2021-41773 — Path Traversal, permettant potentiellement de lire des fichiers en dehors du répertoire web. SearchSploit référence l'exploit `50383.sh`.

**La version suffit-elle ?** Non. L'exploitation dépend aussi de la configuration :
- Les fichiers ciblés ne doivent pas être protégés par `Require all denied`.
- L'exécution de commandes à distance nécessite également l'activation de CGI sur les chemins concernés.

La version indique donc une vulnérabilité potentielle, mais ne prouve pas qu'elle est exploitable.

**Quel répertoire le serveur ne devait-il pas laisser atteindre ?**

Le serveur ne devait pas permettre l'accès au fichier `/etc/passwd`, situé en dehors des répertoires autorisés du serveur web.

**Pourquoi encoder un point en `%2e` ?**

`%2e` est l'encodage URL du caractère `.`. Son utilisation dans `.%2e` permet de représenter `..` et d'exploiter une mauvaise gestion des chemins par Apache 2.4.49 pour remonter dans l'arborescence.

**Quel lien avec « encoder n'est pas chiffrer » ?**

L'encodage modifie la représentation d'un caractère sans le rendre secret. `%2e` représente simplement un point et peut être décodé facilement.

### Conclusion

- **Preuve :** la requête normale vers `/etc/passwd` retourne `404`, tandis que la requête utilisant `.%2e` permet de lire son contenu.
- **Impact :** lecture non autorisée du fichier `/etc/passwd`, sans récupération de mots de passe en clair ni obtention d'un shell.
- **Correction :** mettre à jour Apache vers une version maintenue et corrigée, et interdire l'accès aux fichiers situés hors des répertoires web autorisés.

# Mission 4 : Extension : d'un vieux service à un shell

Exploitation de la backdoor vsftpd

**1. Quelle différence avec la mission 3 ?**

- **Mission 3 (Apache) :** exploitation d'un Path Traversal permettant de lire `/etc/passwd`, sans contrôle du système.
- **Mission 4 (vsftpd) :** exploitation d'une backdoor permettant d'exécuter des commandes avec les privilèges `root` dans le conteneur cible.

**2. Que permet ce nouvel accès ?**

Un shell root permet potentiellement de lire, modifier ou supprimer des fichiers, d'exécuter des programmes et de manipuler des processus dans le conteneur.

`uid=0(root)` confirme les privilèges root dans le conteneur, pas sur Kali ni sur Windows.

**3. Quelle protection empêcherait l'exploitation ?**

Remplacer la version compromise de vsftpd 2.3.4 par une version fiable et maintenue, sans backdoor. Restreindre également l'accès au port FTP (21/TCP) aux machines autorisées.
