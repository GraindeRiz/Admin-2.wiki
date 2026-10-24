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









