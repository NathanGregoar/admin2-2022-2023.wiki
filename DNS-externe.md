# Organisation des configurations 
Dans notre dossier DNS nous avons configurer les fichiers suivants pour correspondre à la configuration de notre serveur, ceux ci sont les fichiers importants à maitriser pour le bon fonctionnement du service.

* Le fichier [named.conf] est le fichier de configuration principal du serveur DNS. Il nous permet d'ajouter les autres fichier de configuration ci-dessous à la configuration principale.

* Le fichier [named.conf.local] contient la configuration locale du serveur DNS. Ici, cela nous permettent de définir d'une part, une access-list et d'autre part de l'accessibilité aux réseaux interne et externe ainsi que les zones associée au domaine.

* Le fichier [named.conf.option] contient l'ensemble des options de configuration du serveur DNS. Il nous permet ici de définir des Forwarders à qui le serveur DNS va transmettre les requêtes qu'il ne sait pas résoudre.

* Le fichier [named.conf.default-zones]contient les zones par défaut du serveur DNS.
 
# Maintenance

Commandes utiles pour la mise en place du service et voir son état

* Lancer le service bind9.
`service named start` ou named -g -& (-& permet de lancer le service en arrière plan)

* Arrêter le service bind9.
`service namedstop`

* Affichage du status du service bind9.
`service namedstatus`

## Procédure pour mettre à jour le(s) logiciel(s) serveur

* Arrêtez le service bind.

`service bind9 stop`

* Mettre à jour Bind9.

` apt-get update`
` apt-get upgrade Bind`

* Mettre à jour Bind9.

`apt-get install bind9`

# ajouter/supprimer/modifier

## named.conf


## fichiers de zone

Lors de l'ajout d'une nouvelle zone il faut bien configurer le $ORIGIN qui sera le nom de la zone.

ATTENTION : ne pas oublier le "." à la fin 

Ajout de service dans votre fichier de zone:

`[nom du service] IN [ressource records][ adresse IP du vps sur lequelle le service est hébergé]`

### Les différents RR

* A : contient une adresse IPv4
* AAAA : contient une adresse IPv6
* SOA : contient des informations concernant au serveur autoritaire du domaine
* CNAME : Définition d'un alias
* MX : renvoie vers un un serveur mail
* NS : Indique quel serveur DNS fait autorité
* SRV : contient des informations sur un serveur d'autres services

Lorsque l'on ajoute de nouveaux éléments dans la configuration de Bind il vous faut relancer le serveur DNS afin que les changements soient prit en compte. Pour cela il faut executer cette commande:

`service bind9 restart`

# Troubleshooting

## Procédures et collecte d'information

En cas de problèmes, voici les éléments à observer pour trouver des informations de debug : 

* Les logs de Bind9 qui se trouvent dans le dossier /var/log/named/named.log
* Netstat : Affiche toutes les connexions TCP actives et les ports TCP et UDP sur lesquels l'ordinateur écoute.
* ps -A: Affichage des processus qui tournent sur la machine.
* named-checkconf -z : Permet de vérifier la configuration du fichier etc/bind/named.conf mais aussi la configuration des qui sont listé dans celui-ci.
* named-checkzone [fichier de zone] : Permet de vérifier la configuration d'un fichier de zone.
* dig : dig @[adresse DNS] [nom qui doit être testeé]
* ping 
* nmap : Permet d'identifier et lister les ports ouverts.
* dnsutils : package contenant divers outils aidant à debug des services dns.
comment installer install ?

apt-get install -y dnsutils

* tcpdump : Alternative à Wireshark en ligne de commande.

comment installer tcpdump ?

`apt-get install tcpdump`

pour lancer tcpdump.

`tcpdump -i [nom de l'interface sur laquelle on veut une capture]`

## Erreurs fréquentes

- Oubli de mettre un point à la fin de chaque FQDN -> cause une répétition du nom de domaine à la fin du FQDN erroné
- Erreur délégation ( glue records ) -> bien s'assurer d'avoir ajouté la délégation dns au niveau du DNS parent via une glue records