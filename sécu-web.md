Grégoire Nathan

# Sécurisation du service web

## Les différentes attaques possibles

1) DOS/DDOS (Attaque par déni de service/ Attaque distribuée par déni de service)

Replay attack : Envoi répété de requêtes dans de courts intervalles de temps, ce qui peut entraîner une surcharge du service.

- Lorsque l'attaque provient d'une seule machine, on parle de DOS (attaque par déni de service).

- Lorsque l'attaque provient de nombreuses machines zombies, on parle de DDOS (attaque distribuée par déni de service).

2) Injection SQL

L'injection SQL est une attaque visant à accéder et modifier une base de données en exploitant les vulnérabilités d'un site web. Cela se produit lorsque le site ne protège pas correctement les formulaires contre les commandes et caractères spéciaux malveillants. Les attaquants injectent du code SQL dans les flux de données pour manipuler la base de données à distance.

3) HTTPS

Le protocole HTTP envoie les données en clair sur le réseau. N'importe qui se placent entre l'utilisateur et le serveur web pourrait récupérer les requêtes qui y sont envoyées et en faire ce qu'ils en souhaitent. HTTPS est donc obligatoire à mettre en place.

4) Brocken accès control

Un contrôle d'accès est essentiel pour gérer l'accès aux contenus en fonction des autorisations. En l'absence de cette protection, des failles de sécurité peuvent être exploitées par des attaquants. Ils peuvent ainsi accéder à des fonctionnalités ou des données non autorisées, comme les comptes d'autres utilisateurs, les fichiers sensibles, ou modifier des données et des droits d'accès.

## Solution possible à mettre en place

* Mettre en place un échange sécurisé entre le client et le serveur web en utilisant HTTPS.

* Implémenter un mécanisme de contrôle d'accès suffisent.

* Limiter les droits au différents utilisateurs.

* Maintenir régulièrement à jour les logiciels utilisés.

* Mettre en place un second serveur qui permet de remplacer le serveur principal en cas d'attaque sur celui-ci.

## Solution mise en place

HTTPS : Sécurise les communications entre un client et un serveur web en utilisant un certificat SSL. Il garantit la confidentialité et l'intégrité des données échangées, protégeant les informations sensibles des utilisateurs contre les attaques.

En mettant en place HTTPS, les sites web renforcent la confiance des utilisateurs et offrent une expérience en ligne plus sécurisée.