Responsable : Grégoire Nathan

## Besoins techniques

L'entreprise WoodyToys souhaite rendre disponible un site web vitrine permettant de présenter l'entreprise et un site b2b afin de voir la liste des produits disponibles à la vente et passer éventuellement commande.

Pour cela nous avons besoin d'un serveur web qui permet de publier un site web statique développé en html, css et javascript ainsi qu'un site web dynamique développé en html, css, javascript et un backend php permettant d'effectuer des requêtes sur une base de données MySql.

# Identification et comparaison des solutions possibles

## Solutions possible

Il existe 3 solutions connues:

* Apache : Logiciel de serveur web open source qui existe depuis une vingtaine d'années, il est puissant et l'un des plus populaire.
* Nginx : Logiciel de serveur web actuellement le plus utilisé, il est léger, performant et utile pour gérer de grosse charges de trafic.
* Lighttpd : Logiciel de serveur web léger, rapide et flexible. utile pour gérer de grandes charges de trafic.

## Comparatif

|          | Open Source | Virtual Hosting | SSL | Documentation |             Compatibilité avec PHP             |                                              Trafic supporté                                             |          Configuration          |                     Chiffrement                    |
|:--------:|:-----------:|:---------------:|:---:|:-------------:|:----------------------------------------------:|:--------------------------------------------------------------------------------------------------------:|:-------------------------------:|:--------------------------------------------------:|
|  Apache  |     Oui     |       Oui       | Oui |      Oui      |    Installation pour PHP en quelques étapes    |                                      +- 10 000 requêtes par secondes                                     |     Peu d'étapes nécessaire     | Possibilité de mettre en place un chiffrement fort |
|   Nginx  |     Oui     |       Oui       | Oui |      Oui      | Manipulation de fichiers pour la configuration |                                           512 à 1024 connexions                                          |     Peu d'étapes nécessaire     |        Possibilité d'utiliser Let's encrypt        |
| Lighttpd |     Oui     |       Oui       | Oui |      Peu      |       Utilise FastCGI (Voir ci-dessous)        | Optimisation possible grâce à : Mise en cache, compression de données, limitation de bande passante, ... | Peu de module chargé par défaut |       Possibilité d'ajouter un certificat SSL      |

grâce à : Mise en cache, compression de données, limitation de bande passante, ...      | Peu de module chargé par défaut |       Possibilité d'ajouter un certificat SSL      |

* FastCGI : Protocole de communication entre un serveur web et un programme externe, souvent utilisé pour améliorer les performances des sites web dynamiques, et il est compatible avec PHP.


Concernant la popularité des 2 technologies les plus connues, Apache et Nginx sont autant utilisé l'une que l'autres.
Ce diagramme montre la tendance historique du pourcentage de sites web utilisant Apache et Nginx en fonction du temps.
![](https://w3techs.com/diagram/history_comparison/web_server/ws-apache,ws-nginx)

# Choix et justification de la solution

### Pour le site web vitrine :

  * Comme demandé dans le cahier de charges, le site web vitrine sera réalisé en HTML et en CSS.

### Pour le site web B2B :

  * Comme demandé dans le cahier de charges, le site web B2B sera réalisé en PHP.

### Pour la base de données :

  * Comme demandé dans le cahier de charges, la base de données sera réalisé avec MySQL.

### Pour le choix du serveur web :

  * Nous avons choisi d'utiliser Apache 2 pour répondre aux besoins de notre client car il est suffisant en termes de trafic et de performances pour nos deux sites web. La configuration d'un serveur Apache est simple et nous pouvons retrouver beaucoup de documentation complète.

## Eléments de configuration

- [ ] Vérifier la configuration par défaut du serveur web
- [ ] Installer Apache
- [ ] Modifier les fichiers de configurations nécessaires
- [ ] Mettre en place HTTPS
- [ ] Ajouter une base de donnée MySQL
- [ ] Configurer le backend PHP pour la communication entre le site web et la base de donnée

## Sources

* Lighttpd Wikipedia. https://fr.wikipedia.org/wiki/Lighttpd
* Nginx Wikipedia. https://fr.wikipedia.org/wiki/NGINX
* Apache serveur Wikipedia. https://fr.wikipedia.org/wiki/Apache_HTTP_Server
* Apache trafic serveur. https://trafficserver.apache.org/
* Install and Config Nginx. https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview
* Install and Config Apache2. https://ubuntu.com/tutorials/install-and-configure-apache#1-overview
* Install PHP Nginx. https://www.php.net/manual/fr/install.unix.nginx.php
* Nginx. https://www.nginx.com/
* Comparaison Apache / Nginx. https://w3techs.com/technologies/comparison/ws-apache,ws-nginx