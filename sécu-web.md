Grégoire Nathan

# Sécurisation du service web

## Les différentes attaques possibles

1) DOS/DDOS (Attaque par déni de service/ Attaque distribuée par déni de service)

Replay attack : Envoi répété de requêtes dans de courts intervalles de temps, ce qui peut entraîner une surcharge du service.

- Lorsque l'attaque provient d'une seule machine, on parle de DOS (attaque par déni de service).

- Lorsque l'attaque provient de nombreuses machines zombies, on parle de DDOS (attaque distribuée par déni de service).

2) Injection SQL

L'injection SQL est une attaque visant à accéder et modifier une base de données en exploitant les vulnérabilités d'un site web. Cela se produit lorsque le site ne protège pas correctement les formulaires contre les commandes et caractères spéciaux malveillants. Les attaquants injectent du code SQL dans les flux de données pour manipuler la base de données à distance. Utiliser des ORM qui interagissent avec la base de données permet d'empêcher les attaques d'injections SQL. 

3) HTTP

Le protocole HTTP envoie les données en clair sur le réseau. N'importe qui se placent entre l'utilisateur et le serveur web pourrait récupérer les requêtes qui y sont envoyées et en faire ce qu'ils en souhaitent. HTTPS est donc obligatoire à mettre en place.

4) Brocken accès control

Un contrôle d'accès est essentiel pour gérer l'accès aux contenus en fonction des autorisations. En l'absence de cette protection, des failles de sécurité peuvent être exploitées par des attaquants. Ils peuvent ainsi accéder à des fonctionnalités ou des données non autorisées, comme les comptes d'autres utilisateurs, les fichiers sensibles, ou modifier des données et des droits d'accès.

5) Attaques de force brute, cette technique consiste à tenter une multitude de combinaison pour deviner un mot de passe ou une clé secrète. Pour s'en protéger on peut limiter le nombre de tentative de connexion au serveur, forcer les utilisateur à utiliser des mots de passe forts ( plusieurs caractères de tout types d'au moins 12 caractères). Mettre des captcha ou double authentification à fin de contrer les attaques automatisés.

6) Vol de session, utilisé des cookies sécuriser pour s'assurer que les cookies ne sont envoyés que par connexion HTTPS sécurisée. Générer des identifiants de session aléatoire ou token et valider les identifiant à chaque session.

## Solution possible à mettre en place

* Mettre en place un échange sécurisé entre le client et le serveur web en utilisant HTTPS.

* Implémenter un mécanisme de contrôle d'accès suffisent.

* Limiter les droits au différents utilisateurs.

* Maintenir régulièrement à jour les logiciels utilisés.

* Mettre en place un second serveur qui permet de remplacer le serveur principal en cas d'attaque sur celui-ci.

# Tableau des risques
| Menace |Probabilité  	|Impact|  Estimation du risque|   Contre mesure| 
|---   |---	|---	|---	|---	|
| DOS/DDOS|   Forte|  Moyen	|   Moyen	|   FireWall | 
|Injection SQL|  Forte |  Fort |   Fort	|   Utilisation ORM | 
|HTTP|  Moyenne |   	Fort	|   Faible |   Chiffrement, utilisation de certificat HTTPS	|
| Brocken accès control|   Faible|   	Fort	   | Fort	|   contrôle d'accès |
| Attaques de force brute |   Forte|   	Fort	|  Fort	| Forcer des mots de passe forts |
| Vol de session |   Moyenne|   	Fort	|  Fort	| Chiffrement, utilisation de certificat HTTPS |

## Solution mise en place

HTTPS : Sécurise les communications entre un client et un serveur web en utilisant un certificat SSL. Il garantit la confidentialité et l'intégrité des données échangées, protégeant les informations sensibles des utilisateurs contre les attaques.

En mettant en place HTTPS, les sites web renforcent la confiance des utilisateurs et offrent une expérience en ligne plus sécurisée.
Nous avons mis en place HTTPS à l'aide de zeroSSL, pour ce faire nous avons du nous créer un compte sur zeroSSL pour pouvoir générer une demande de certificat. Notre domaine à du être vérifier par zeroSSL via un enregistrement DNS, cela leur permet de s'assurer que nous sommes bien propriétaire du domaine.
Une fois la vérification effectuer nous recevons alors le certificat, il ne reste alors plus qu'a préciser le chemin vers ce certificat et le copier grâce au Dockerfile dans le fichier "etc/ssl/ et etc/ssl/private/".
