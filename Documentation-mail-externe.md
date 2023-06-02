# Organisation des configurations 

Pour configurer et utiliser correctement notre serveur mail nous avons du configurer plusieurs fichier différents dont les plus importants sont ceux-ci.
On peut les retrouver dans le dossier MAIL.

* le fichier main.cf : Il s'agit du fichier principal de configuration de postfix

Fichier principale de configuration de Dovecot

Un dockerfile, qui contient les commandes néceraire au fonctionnement du serveuren installant les services nécessaire et copiant les fichiers de configuration.

Dans le container, tout les fichiers de configuration seront ajoutés dans le dossier etc/bind.
 
# Maintenance

## commandes utiles
Voici quelques commandes utiles que nous avons du utiliser pour installer et configurer correctement notre serveur

Installer Postfix.
`apt-get install Postfix`

Lancer le service Postfix.
`postfix start`

Arrêter le service Postfix.
`postfix stop`

Affichage du status du service Postfix.
`postfix status`

Lancer le service dovecot .
`service dovecot start`

Arrêtez le service dovecot .

`service dovecot stop`

Mettez à jour Dovecot.

` apt-get update`
` apt-get upgrade Dovecot`

## Procédure pour mettre à jour le(s) logiciel(s) serveur
Voici les démarches à suivre pour pouvoir mettre correctement à jour les différents services:

Arrêtez le service Postfix.

`postfix stop`

mettez à jour Postfix.

` apt-get update`
` apt-get upgrade Postfix`

Arrêtez le service dovecot .

`service dovecot stop`

mettez à jour Dovecot.

` apt-get update`
` apt-get upgrade Dovecot`


## Ajouter un utilisateur sur un post client

` adduser [nom de l'utilisateur] `

ajouter dans le dossier /home/[nom de l'utilisateur] un fichier .muttrc dans lequel il faut mettre les consignes de configuration de mutt.

exemple : 

``` 
set from="[username]@NOM_DE_DOMAINE
set ssl_starttls=no
set ssl_force_tls=no
set smtp_url = "smtp://NOM_DE_DOMAINE.be:25"

# Imap settings
set spoolfile="imap://[username]@NOM_DE_DOMAINE.be/"
set imap_user = "[username]@NOM_DE_DOMAINE.be"
set imap_pass = "[password]"
set folder = "imap://[username]@mail.NOM_DE_DOMAINE.be/"

set editor = "nano"
```

L'utilisateur pourra rentre utiliser l'interface mutt en lançant la commande suivante :
`mutt`

## supprimer un utilisateur

`userdel -f [nom d'utilisateur]`

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les différentes possibilités pour trouver d'où provient l'erreur que l'on rencontre et pouvoir la résoudre à l'aide des logs que l'on peut y trouver ;

* Les logs de Postfix qui se trouvent dans le dossier /var/log/mail.log
* Les logs de dovecotqui se trouvent dans le dossier /var/log/dovecot.log
* Netstat : affiche toutes les connexions TCP actives et les ports TCP et UDP sur lesquels l'ordinateur écoute. (apt install net-tools)
* ps -A: Affichage des processus qui tournent sur la machine.
* postfix check : Permet de vérifier la configuration des fichiers de postfix.
* nmap : Permet d'identifier et de lister les ports ouverts.
* mailutils (apt install mailutils )
* la commande mail qui permet l'envoie de mail simple afin de tester les envoies
* telnet (apt install telnet)

* apt-get install -y mailutils

* tcpdump : Alternative à Wireshark en ligne de commande.

comment installer tcpdump ?

* apt-get install tcpdump`

* pour lancer tcpdump.

`tcpdump -i [nom de l'interface sur laquelle on veut une capture]`


# Sources
* NeptuneT. (2023, mai 15). messagerie-debian. Récupéré de https://neptunet.fr/messagerie-debian/
* Postfix.org (2023, mai 15). DEBUG_README.html. Récupéré de https://www.messagerie-debian/DEBUG_README.html
* Postfix.org (2023, mai 15). documentation.html. Récupéré de https://www.postfix.org/documentation.html