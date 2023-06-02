Grégoire Nathan

# Sécurisation du service web

## Les différentes attaques possibles

1) DOS/DDOS (Attaque par déni de service/ Attaque distribuée par déni de service)

Replay attack : Envoi répété de requêtes dans de courts intervalles de temps, ce qui peut entraîner une surcharge du service.

- Lorsque l'attaque provient d'une seule machine, on parle de DOS (attaque par déni de service).

- Lorsque l'attaque provient de nombreuses machines zombies, on parle de DDOS (attaque distribuée par déni de service).

2) HTTP

Le protocole HTTP envoie les données en clair sur le réseau. N'importe qui se placent entre l'utilisateur et le serveur web pourrait récupérer les requêtes qui y sont envoyées et en faire ce qu'ils en souhaitent. HTTPS est donc obligatoire à mettre en place.

3) Brocken acces control

Un contrôle d'accès est essentiel pour gérer l'accès aux contenus en fonction des autorisations. En l'absence de cette protection, des failles de sécurité peuvent être exploitées par des attaquants. Ils peuvent ainsi accéder à des fonctionnalités ou des données non autorisées, comme les comptes d'autres utilisateurs, les fichiers sensibles, ou modifier des données et des droits d'accès.

4) Attaques de brut force

Cette technique consiste à tenter une multitude de combinaison pour deviner un mot de passe ou une clé secrète. Pour s'en protéger on peut limiter le nombre de tentative de connexion au serveur, forcer les utilisateur à utiliser des mots de passe forts ( plusieurs caractères de tout types d'au moins 12 caractères). Mettre des captcha ou double authentification à fin de contrer les attaques automatisés.

5) Vol de session

Utilisé des cookies sécuriser pour s'assurer que les cookies ne sont envoyés que par connexion HTTPS sécurisée. Générer des identifiants de session aléatoire ou token et valider les identifiant à chaque session.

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
|HTTP|  Moyenne |   	Fort	|   Faible |   Chiffrement, utilisation de certificat HTTPS	|
| Brocken accès control|   Faible|   	Fort	   | Fort	|   contrôle d'accès |
| Attaques de brut force |   Forte|   	Fort	|  Fort	| Forcer des mots de passe forts |
| Vol de session |   Moyenne|   	Fort	|  Fort	| Chiffrement, utilisation de certificat HTTPS |

## Solution mise en place

HTTPS : Sécurise les communications entre un client et un serveur web en utilisant un certificat SSL. Il garantit la confidentialité et l'intégrité des données échangées, protégeant les informations sensibles des utilisateurs contre les attaques.

En mettant en place HTTPS, les sites web renforcent la confiance des utilisateurs et offrent une expérience en ligne plus sécurisée.
Nous avons mis en place HTTPS à l'aide de zeroSSL, pour ce faire nous avons du nous créer un compte sur zeroSSL pour pouvoir générer une demande de certificat. Notre domaine à du être vérifier par zeroSSL via un enregistrement DNS, cela leur permet de s'assurer que nous sommes bien propriétaire du domaine.
Une fois la vérification effectuer nous recevons alors le certificat, il ne reste alors plus qu'a préciser le chemin vers ce certificat et le copier grâce au Dockerfile dans le fichier "etc/ssl/ et etc/ssl/private/".

# Sources

* https://chat.openai.com/
* (consulter le 1 juin 2023) Kaspersky Lab. DDoS attacks. https://www.kaspersky.fr/resource-center/threats/ddos-attacks
* (consulter le 1 juin 2023) Wikipedia.org Attaque_par_force_brute. https://fr.wikipedia.org/wiki/Attaque_par_force_brute
* (consulter le 1 juin 2023) portswigger.net web-security/access-control. https://portswigger.net/web-security/access-control
* https://zerossl.com/

