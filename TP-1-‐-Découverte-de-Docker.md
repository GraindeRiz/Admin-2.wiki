
Noms de l'auteur : Ly Grégory
Date de réalisation : 08 février 2026

Réalisation faite avec un IA générative pour trouver certaines commande ainsi que la façon de procéder pour certains exercices.


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

1) Le client contacte le docker daemon.
2) Le docker daemon télécharge l'image "hello-world" du Docker Hub.
3) Le docker daemon crée le container qui utilise l'image qu'il vient de télécharger puis démarre l'exécutable qui affiche un output qui confirme que l'installation de docker fonctionne bien.
4) Le docker daemon envoie l'output au client docker qui l'envoie au terminal

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
**715efaebfc21**
2. Quel est son nom ? 
**jolly_mcclintock**
3. Quel est son état ? 
**Exited (0) 5 minutes ago**
4. Quel est le nom de son image?  
**hello-world**
Avez-vous vu au point 1.1. d''où cette image provenait? 
**https://hub.docker.com/**
5. Quelle commande le container a-t-il exécuté? 
**/hello**
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 
**Oui**

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 
* On peut voir toutes les images téléchargées. Ainsi que pour plusieurs informations comme l'usage du disque, leur id,... .
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
* Ils sont similaires
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

* docker image rm (ID ou Nom de l'image)

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
* I : Interactive --> Permet d'envoyer des commandes au contenair. (Maintient l'entrée STDIN ouverte)

* T : TTY --> Permet d'ouvrir un pseudo-shell
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

* Il exécute la commande **bash**

3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 

* bash : PID --> A
* ps : PID --> 9

4. Avec quel utilisateur êtes-vous loggé? 

* root

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

* Oui mais il faut installer les packets IP. Avec inutile par exemple.
* Son résolveur est le DNS interne de Docker.

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

* 172.17.0.2

2.  Votre container a-t'il des **ports** ouverts?  

* Aucun port n'est ouvert car aucun service n'est lancé (J'ai du installer netstat)

### 2.3. Faire tourner un service dans un container

- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 

* En lançant le service nginx, le port 80 du container s'ouvre.
<img width="777" height="133" alt="image" src="https://github.com/user-attachments/assets/cd04250d-1186-4dd6-9780-cf153125bcee" />


## 3. Construire des images

### 3.1. Figer un container 

<img width="829" height="133" alt="image" src="https://github.com/user-attachments/assets/0f90d425-b6f3-40f9-ad51-d24ae798e6a8" />


### 3.2. Créer une image sur base d'un Dockerfile

* <img width="737" height="777" alt="image" src="https://github.com/user-attachments/assets/a6121ad4-ed61-4319-8b05-130d7d5d8d14" />


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache

1. Téléchargement + création du container Apache : 
<img width="1171" height="226" alt="image" src="https://github.com/user-attachments/assets/4b1d8196-c1d2-4fb2-a4ef-b1b6a25c9715" />

-d : detached --> permet de lancer en arrière plan

-p 80:80 : mapping de port 


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python