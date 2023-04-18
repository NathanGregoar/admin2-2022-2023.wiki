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