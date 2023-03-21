MAIL
# Besoin techniques
L'entreprise désire avoir un serveur mail et disposer de trois types d'adresse mail. Chaque email aura un but précis et sera si besoin redirigé vers le bon service. 
Ces adresses mail sont : 
* contact@wodytoys.be, redirigé vers le secrétariat.
* b2b@wodytoys.be, redirigé vers les commerciaux.
* nom.prenom@wodytoys.be, une adresse par employé, accessible depuis n'importe où.

# Identification et comparaison des solutions possibles
* A. Postfix : transfert de mail via SMTP, un des plus utilisé et est le serveur de messagerie par défaut sur plusieurs systèmes Unix. Il est performant et permet la gestion simultanée de plusieurs utilisateurs. Communauté très active il permet de trouver aisément des ressources.
* B. MailU: Service messagerie OpenSource, Il est concu pour être facile à utiliser et à installer sans demandé beaucoup d'expérience. Il prend en charge les protocoles d'envoie et de reception des mails. il comprend également la sécurité SSL/TLS pour crypter la communication.
* C. Sendmail : Servie de messagerie open source également, un service de messagerie des plus anciens et populaire. Prend en charge les service d'envoie et de réception comme STMP, ESMTP, IMAP et POP3. Permet l'authentification des utilisateurs, gestion des quotas et gestion des filtres. Il contient des fonctionnalités intégrés pour le blocage des spam les virus et menaces de sécurité. Il est complexe à configurer et nécessite une expertise technique.
* D. Dovecot : Open Source, il permet de stocker et d'accéder aux mails des utilisateurs. Il nécessite un serveur SMTP pour fonctionner, celui ce ne prenant en charge que les protocoles IMAP et POP3. Dovecot est connu pour sa sécurité, il est modulaire ce qui permet de le configurer et personnaliser.
* E Cyrus IMAP : Alternative à Dovecot, il prend en charge les protocoles IMAP, POP3 et SMTP. Il est fiable performant et dispose d'une architecture modulaire et gestion efficace de la mémoire pour optimiser la de manière efficace les ressources. Il permet également de mettre en place les protocoles SSL et TLS pour garantir la sécurité.
# Comparatif
| Solution |Prix par an  	|Protocole|  Avantages|   Inconvénients| Type de protocol | open source
|---   |---	|---	|---	|---	| ---   | --- |
| Postfix|   Gratuit |   	SMTP |   Très bonne sécurité, Documentation disponible pour la configuration, très fiable connu pour savoir gérer de gros volumes	|   Ne prends que le protocole SMTP en charge	| Envoie de mail | oui
|Sendmail|  Gratuit  	|   	SMTP |   Configuration aisé	|   Niveau de sécurité faible	| Envoie de mail |oui
|MailU|  Gratuit  	|   	SMTP |   Configuration aisé	|   Niveau de sécurité faible	| Envoie de mail |oui
| Dovecot|   Gratuit 	|   	IMAP POP3|   Axé sur la sécurité	|   Nécéssite l'installation de Postfix au préalable	| Réception de mail |oui
| Cyrus|   Gratuit 	|   	IMAP/IMAP-S, JMAP, POP3/POP3-S or KPOP3|  Sécurité, fiabilité, optimisation des performances	|  Difficile d'installation, demande de l'expérience	| Réception et envoie de mail | oui


# Choix, descriptif précis et justification de la solution
* Nous avons chois de travailler avec MailU pour n'avoir qu'un seul service à implémenter. Celui ci incluant les protocoles dont nous avons besoin (SMTP, IMAP,..),  nous n'aurons qu'a le déployer et le configurer de manière optimale. Ce qui pour nous sera plus facile à prendre en main et en oeuvre comparé à Postfix souvent utilisé mais au quel il faut ajouter un autre service comme Dovecot. il y a donc plus de travail et de risque d'erreurs. De plus que MailU est compatible Docker ce qui est un avantage à ne pas négligé pour notre mise en oeuvre. MAilU est entièrement stocker sur le cloud, ce qui nous permet d'alléger notre serveur, il est parfaitement adapté a ce projet car offre beaucoup de fonctionnalités et permet donc de s'adapater à toutes les tailles d'entreprise. Facile d'utilisation et dispose d'un bon support technique.
# Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [ ] Disposer d'un serveur DNS
- [ ] Ajouter un ressource record MX pour le service mail
- [ ] Installer et configurer MAilU
- [ ] Créer les différents adresse mail 
- [ ] Envoyer/Recevoir des mail en interne
- [ ] Envoyer/Recevoir des mails vers l'extérieur

Sources:
* OpenAI. About OpenAI. https://openai.com/about/
* Wikipédia, Postfix. Dans Wikipédia, l'encyclopédie libre. Récupéré le 5 mars 2023, à partir de https://fr.wikipedia.org/wiki/Postfix
* doc.ubuntu-fr, Postfix. Dans ubuntu-fr. Récupéré le 5 mars 2023, à partir de https://doc.ubuntu-fr.org/postfix
* Wikipédia, Sendmail. Dans Wikipédia, l'encyclopédie libre. Récupéré le 5 mars 2023, à partir de https://fr.wikipedia.org/wiki/Sendmail
* Wikipédia, Dovecot. Dans Wikipédia, l'encyclopédie libre. Récupéré le 5 mars 2023, à partir de https://fr.wikipedia.org/wiki/Dovecot
* AlternativeTo. Cyrus IMAP alternatives. Récupéré le 20 mars 2023, à partir de https://alternativeto.net/software/cyrus-imap/about/
* Dovecot. Dovecot - Secure IMAP and POP3 email server. Récupéré le 6 mars 2023, à partir de https://www.dovecot.org/
* Mailu. Mailu: Free and open source mail server. Récupéré le 20 mars 2023, à partir de https://mailu.io/1.9/

