# Solutions possibles

### AWS
Avantages
* Permet d'ajuster rapidement ses ressources, augmenter ou diminuer la rapidité de calcul ou l'espace de stockage.
* Fiabilité élevée, AWS à une infrastructure mondiale étendue, avec des centres dans plusieurs partie du monde, offrant un temps d'arrêt réduit grâce à cette redondance.
* Sécurité, AWS met en place une sécurité avancée pour protéger les données et applications. Ils proposent entre autre, l'authentification double facteur, gestion des clés, chiffrement.

Inconvénients  
 * Très complexes à prendre en main, au vu de la diversité des service proposée chez AWS, l'apprentisage pour une utilisation et configuration optimale est assez longue et compliquée.
 * Dépendance à AWS, vu qu'il proposent tout les service, en cas de changement d'hébergeur la migrations des données peut être plus complexe.
 * LE coût peut vite s'avérer élevé, la tarification à l'utilisation est avantageuse mais elle peut aussi vite devenir importante lorsque l'on emploie plusieurs service avec une utilisation excessive


## Microsoft Azure

Avantages
* Large gamme de service comme le stockage, base de données ou l'intelligence artificielle
* Intégration des outils Microsoft, si on utilise déjà un ou des services Microsoft comme Windows Server, Active Directry, etc... Azure assure un intégration aisé de ces outils.
* Sécurité avancée : Azure offre des fonctionnalités de sécurité avancées, telles que le chiffrement des données au repos et en transit, la gestion des identités et des accès à fin de garantir la sécurité des données et des applications.

Inconvénients  
* Complexité initiale : il peut y avoir un apprentissage initiale complexe pour comprendre et configurer correctement l'infrastructure Azure. La gestion des ressources peut également être complexe, en particulier pour les déploiements.
*  Dépendance à Azure, vu qu'il proposent tout les service, en cas de changement d'hébergeur la migrations des données peut être plus complexe.

## DigitalOcean
Avantages  
* Simplicité d'utilisation : DigitalOcean se distingue par sa simplicité d'utilisation. Leur interface utilisateur conviviale et leur documentation détaillée facilitent la création, la configuration et la gestion des ressources cloud.
* Mise en place rapide : Déploiement rapidement des serveurs virtuels en quelques minutes. Ce qui permet de gagner du temps lors du déploiement de nouvelles applications ou de la mise à jour des ressources existantes.
* Performances solides :  Les serveurs étant basés sur des disques SSD ceci se traduit par des performances rapides et fiables pour les applications hébergées. Leur réseau est également réputé pour sa stabilité et sa faible latence.

Inconvénients 
* Gamme de services limitée : En comparaison avec WS ou Azure, DigitalOcean offre une gamme de services plus limitée. Bien qu'ils proposent des services essentiels tels que les serveurs virtuels, le stockage et les bases de données, ils n'ont pas autant de diversité.
* Flexibilité: En simplifiant les configurations pour les rendre plus conviviales cela peut limiter certaines options de personnalisation avancées disponibles dans d'autres plateformes cloud.

# Comparatif
| Solution | Coût	| Complexité |  Gamme d'offre
|---   |---	|---	|--- |
| AWS|  Bas de base, augmente rapidement|   Forte |  Complet, dispose de tout les services |
|Microsoft Azure |  Elevé|   	Forte|    Complet, dispose de tout les services  |
|DigitalOcean|  Faible|   Raisonable|   Faible, service de base |


# Notre choix s'est porté sur DigitalOcean

* Pour la faciliter d'apprentissage en comparaison des autres services cité ci dessus. Il nous permettait également en tant qu'étudiant de bénéficier de crédits gratuits pour implémenter nos service. En ayant commencer le projet un peu en retard nous nous sommes également dirigé vers DigitalOcean et non Azure car nous avons appris qu'il bloquait le port 25 utile au service mail. Nous avons également trouve l'interface de DigitalOcean simple et efficace pour la configuration de base et obtenir le serveur.

#Sources 

* https://chat.openai.com/
* (consulter le 1 juin 2023) aws. (n.d.). aws.amazon.com. https://aws.amazon.com/fr/
* (consulter le 1 juin 2023) digitalOcean. (n.d.). digitalocean.com. https://www.digitalocean.com/
* (consulter le 1 juin 2023) micrsoft azure. (n.d.). v. https://azure.microsoft.com/fr-fr

