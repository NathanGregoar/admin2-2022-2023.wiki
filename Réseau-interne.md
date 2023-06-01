## Organisation des fichiers du réseau interne

Voici comment sont organisé nos différents fichiers pour notre réseau interne. Vous pouvez les consulter [ici](https://github.com/NathanGregoar/admin2-2022-2023).

![](https://i.goopics.net/ybgsfm.png)

## Différents fichiers pour différents services.

### Docker Compose
Le fichier Docker Compose est utilisé pour démarrer chacun des services. Le sous-réseau "secure_zone" est créé, et chaque machine reçois une adresse IP.

### Client
Les 2 machines client `Nathan` et `Francois` sont utilisées pour simuler les utilisateurs internes de l'entreprise. Chacune de ces machines possède un fichier de configuration .muttrc définissant leur identité pour le serveur mail.

### DB
La base de données est composée d'un fichier .sql qui est chargé lors du lancement du conteneur. Le conteneur est exposé sur le port 3306.

### Mail
Le serveur mail est divisé en deux services: Postfix et Dovecot. Chacun d'eux possède son propre fichier de configuration.

### Resolver
Le résolveur de l'entreprise contient le fichier de configuration named.conf, les fichiers de zone de woodytoys.lab et son reverse. Il est en TCP et en UDP sur le port 53.

### Web
Le serveur web interne fonctionne avec Apache2. Nous utilisons également PHP pour récupérer les données de la base de données MySQL. Le dossier "html" est la racine de notre site web et tourne sur le port 80.

### Organisation des configurations
Les configurations du SOA interne se trouvent dans le dossier `/dns/interne`. Le résolveur lui se trouve dans un dossier séparé afin de pouvoir facilement faire la distinction entre les deux configurations.<br>
Ce dossier est organisé de la même manière que le dossier [/dns/externe](https://github.com/MagnesSimon/AdminSystem2021/wiki/Documentation-DNS)<br>

Les configuration de l'intranet se trouvent dans le dossier `/web`. <br>


Pour la base de données:
* Le fichier `mysql.cnf` contient les options de configuration de la base de données.
* Le fichier `database.sql` contient les instructions SQL à exécuter afin de créer et remplir la base de données.
* Le fichier `setup` contient les instructions à suivre pour se connecter au service mysql.

## Mise à jour:
* La procédure pour mettre à jour le SOA interne est la suivante 👍 # Maintenance

### Procédure pour lancer le serveur

Il faut définir un [Dockerfile ](https://github.com/MagnesSimon/AdminSystem2021/blob/main/dns/Dockerfile) dans lequel on installe un serveur DNS bind9 et on ajoute nos fichiers de configuration.

Pour construire le container:<br>
`docker build -t nomImage:latest ./Chemin/Dockerfile/` ou `Docker build -t nomImage:latest https://url/du/docker/surDockerHub`

Pour lancer le container: <br>
`docker run -idt --name nomContainer --net=host nomImage:latest`

Pour arrêter le container:<br>
`docker stop nomContainer`

Pour supprimer le container: <br>
`docker container rm nomContainer`
* La procédure de mise à jour de l'intranet est ;

Tout d'abord définir le Dockerfile dans le quel on va installer un serveur WEB sous Apache, on y ajoutera nos fichiers de configuration par la suite.

Pour construire le container:<br>
`docker build -t nomImage:latest ./Chemin/Dockerfile/` 

Pour lancer le container: <br>
`docker run -t -d --name nomContainer --net=host nomImage:latest`

Pour arrêter le container:<br>
`docker stop nomContainer`

Pour supprimer le container: <br>
`docker container rm nomContainer`


* Pour mettre à jour la base de données:<br>
`service mysql stop`<br>
`apt update`<br>
`apt-get upgrade mysql`<br>
`service mysql start`<br>

## Ajout suppression modification
* La procédure à suivre pour le SOA interne est la même que pour le 
* La procédure à suivre pour l'intranet est la même que pour le 

### Pour la base de données
* Dans le fichier mysql.cnf, on peut ajouter ou supprimer un user de la base de données avec la commande CREATE user, DELETE user.
* Dans le fichier mysql.cnf, on peut ajouter, supprimer, modifier une base de données avec la commande CREATE DATABASE, DROP DATABASE ou ALTER DATABASE.
* Dans le fichier mysql.cnf, on peut ajouter, supprimer, modifier une table avec la commande CREATE TABLE, DROP TABLE ou ALTER TABLE.

### Ajouter et supprimer un nouveau post User<br>
Pour Ajouter un nouveau post utilisateur il vous suffit de créer un nouveau container et de lui attribuer un ip correspondante au réseau (Voir schéma) voici la commande:<br>
`sudo docker run -idt --name postdirection --net=test --ip=172.19.18.2 postdirection:latest`

Vous devrez adapter l'ip et le nom du container en fonction de ceux déjà créés. Pour voir toutes les infos sur le réseau (ex: Les ips déjà données):<br>
`sudo docker network inspect test`

Dans les cas ou voudriez supprimer un utilisateur, il suffit de supprimer le bon containers:<br>
`sudo docker stop containers`
`sudo dokcer rm containers`

Si vous voulez avoir la liste des containers tournants:<br>
`sudo docker ps -a`
## Troubleshooting
* Les logs du SOA interne et du résolveur sont visible dans le fichier `/var/lib/bind/bind.log`
* Les logs du serveur web sont disponible dans le fichier `/var/log/apache2/access.log`
* Les logs de la base de données sont disponible dans le fichier `/var/log/mysql`
* Les logs de php sont disponible dans le fichier `/var/log/php`