# Web externe

## Sites de l'entreprise Woodytoys

Site vitrine : http://www.m2-5.ephec-ti.be

Site B2B : http://b2b.m2-5.ephec-ti.be

## Disposition des fichiers de configurations

Voici l'arborescence des différents fichiers utiles pour le web public.

![](https://i.goopics.net/ngql8l.png)

## Procédure pour ajouter un nouveau site

Pour ajouter un nouveau site, créer un fichier contenant le code du site et le placer dans un dossier html ou php et ajouter la configuration pour le [virtual hosting](https://github.com/NathanGregoar/admin2-2022-2023/tree/main/reseau%20externe/web/conf/virtualhosting).

Exemple de Virtual Hosting :

```
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/
    ServerName www.m2-5.ephec-ti.be
    ServerAlias www.m2-5.ephec-ti.be
    ErrorLog ${APACHE_LOG_DIR}/html/vitrine_errors.log

    <Directory /var/www/html>
        AllowOverride All
    </Directory>

</Virtualhost>
```

Lorsque vous configurez le virtual hosting, le nom que vous choisissez influence la façon d'accéder à la page web. Assurez-vous que chaque virtual host a un ServerName différent pour éviter les conflits.

Quand vous avez ajouter le fichier Virtual Host, ajouter la commande dans le Dockerfile :

`RUN a2ensite <fichier de configuration(fichier.conf)>`

Cette commande permet d'active le lien de configuration entre le fichier Virtual Host et le serveur. 

Vérifier si le site est correctement fonctionnel en affichant les fichiers dans le dossier "sites-enabled" :

`ls -l /etc/apache2/sites-enabled`

## Ajouts du nouveau site au DNS

Après avoir créé et configuré le virtual host pour le nouveau site, vous devez l'ajouter au [fichier de zone](https://github.com/NathanGregoar/admin2-2022-2023/blob/main/reseau%20externe/resolver/m2-5.ephec-ti.be.zone) correspondant, qu'il s'agisse de la zone SOA externe ou interne. Pour cela, vous devez spécifier l'adresse IP sur laquelle le site web est hébergé et lui attribuer un nom de domaine unique pour pouvoir y accéder.

Ajouter `"nom de domaine".m2-.ephec-ti.be`

## Configuration du serveur Apache

Pour configurer le serveur apache, il est important de modifier le fichier apache2.conf. Dans notre cas, nous utilisons la configuration de base car il répond à nos besoins. Nous ajoutons simplement les configurations spécifiques des Virtual Hosts.

Ensuite, copier le fichier apache2.conf dans la configuration de votre Dockerfile : `COPY ./config/apache2.conf /etc/apache2/`

## Troubleshooting

1) Vérifier les logs Apache :

Consultez les fichiers de log dans `/var/log/apache2/` pour identifier les erreurs et les événements importants liés à Apache.

2) Vérifiez la configuration Apache :

Utilisez la commande `apachectl configtest` pour vérifier la validité de la configuration d'Apache.

3) Vérifiez les permissions des fichiers / répertoires : 

Assurez-vous que les fichiers et les répertoires utilisés par Apache ont les permissions correctes.

4) Vérifiez les ports d'écoute : 

Utilisez la commande `netstat -tuln` pour vérifier les ports TCP sur lesquels Apache écoute.

5) Vérifiez les modules Apache : 

Utilisez la commande `apachectl -M` pour vérifier les modules Apache activés.

6) Vérifiez les DNS et la résolution des noms de domaine : 

Assurez-vous que les noms de domaine sont correctement résolus vers l'adresse IP du serveur.

7) Redémarrez Apache : 

Après avoir apporté des modifications, redémarrez Apache pour les appliquer avec la commande `systemctl restart apache2` si vous n'utilisez pas Docker. Sinon, relancer votre container avec la commande `docker-compose up -d`.