MAIL
# Besoin techniques
L'entreprise désire avoir un serveur mail et disposer de trois types d'adresse mail. Chaque email aura un but précis et sera si besoin redirigé vers le bon service. 
Ces adresses mail sont : 
* contact@wodytoys.be, redirigé vers le secrétariat.
* b2b@wodytoys.be, redirigé vers les commerciaux.
* nom.prenom@wodytoys.be, une adresse par employé, accessible depuis n'importe où.

# Identification et comparaison des solutions possibles
* A. Postfix : transfert de mail via SMTP, un des plus utilisé et est le serveur de messagerie par défaut sur plusiseurs systèmes Unix. 
* B. MailU: Complet, simple à implémenter et à maintenir, comprend les service Imap et SMTP.
* C. Sendmail : Lent, maintenance assez complexe en comparaison à Postfix.
* D. Dovecot : Serveur Imap et POP3 conçu pour les système Unix avec pour but premier la sécurité. Simple à utiliser et à configurer

# Comparatif
| Solution |Prix par an  	|Protocole|  Avantages|   Inconvénients| Type de service
|---   |---	|---	|---	|---	| ---   |
| Postfix|   Gratuit |   	SMTP |   Très bonne sécurité, Documentation disponible pour la configuration	|   Ne prends que le protocole SMTP en charge	| Envoie de mail
|Sendmail|  Gratuit  	|   	SMTP |   Configuration aisé	|   Niveau de sécurité faible	| Envoie de mail
| Dovecot|   Gratuit 	|   	IMAP POP3|   Axé sur la sécurité	|   Nécéssite l'installation de Postfix au préalable	| Réception de mail



# Choix, descriptif précis et justification de la solution
* Nous avons chois de travailler avec Postfix pour son haut niveau de performance qui garantira au client un résultat optimal. Postfix à également l'avantage de permettre une forte sécurisation garantissant au client une bonne fiabilité du système.
Postfix ne prenant en charge que le protocole SMTP, nous implémenteront Dovecot pour les protocoles IMAP et POP3.
# Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [ ] Disposer d'un serveur DNS
- [ ] Ajouter un ressource record MX pour le service mail
- [ ] Installer et configurer Postfix
- [ ] Installer et configurer Dovecot
- [ ] Créer les différents adresse mail 
- [ ] Envoyer/Recevoir des mail en interne
- [ ] Envoyer/Recevoir des mails vers l'extérieur

Sources:
* https://fr.wikipedia.org/wiki/Postfix
* https://doc.ubuntu-fr.org/postfix
* https://fr.wikipedia.org/wiki/Sendmail
* https://fr.wikipedia.org/wiki/Dovecot
* https://www.dovecot.org/