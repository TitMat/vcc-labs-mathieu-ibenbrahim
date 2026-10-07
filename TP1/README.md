
ETAPE 1 :
1) une machine virtuelle, c'est un espace d'une machine auquel on alloue des ressources ( de la machines sur laquelle la vm tourne ). Elle contient un environnement complet, partant de l'os. On peut creer une vm a partir d'une image.

2) Séparation des différents services pour une même application.
   optimisation des ressources ( cpu, ram, espace disque) d'une même machine hote. Les ressources sont mutualisés pour faire fonctionner plusieurs VM si l'on veut.

3) La machine virtuelle est une partie cloisonnée de notre ordinateur et ce qui se passe dedans reste dedans. Elle ne dispose que d'une partie des ressources de la machine hôte, donc elle peut être plus lente mais permet par exemple de travailler sur un os différent.

ETAPE 2 : 
1) Un conteneur docker un environnemment d'execution sur la machine hote qui contient ses prores librairies, et dépendances. 

2) Il n'y a pas d'os complet dans le conteneur alors que sur la vm oui. Puis c'est bien plus leger qu'une VM, c'est tres portatif. 

3) Parce que c'est très léger et que ca permet de séparer les services. C'est aussi très facilement reproductible et démarrent rapidement.

ETAPE 3 : 
1) Un Dockerfile est plus simple pour créer plusieurs conteneurs : si l'on veut modifier l'environnement d'une image, il suffit de modifier ce seul fichier au lieu de relancer toutes les commandes manuelles. C'est reproductible et facile à partager.
   
2) Une image docker est le modèle reproductible de l'environnement qui permet de créer et demarrer un container. Le conteneur est l'instance en cours d'exécution de cette image.

ETAPE 4 : 
1) le docker compose est plus rapide (une seule commande : docker compose up) lance tous les conteneurs au lieu de démarrer un par un. en plus tout est décrit au même endroit donc moins de sources d'erreurs.

2) C'est le descriptif de l'application multi-conteneurs : il déclare chaque service (image ou build, ports, réseaux, dépendances). Il structure la configuration.

3) Il ne gère qu'un seul hôte : pas de déploiement réparti sur plusieurs machines.
   si on modifie le docker compose et qu'on relance, le compose recrée les conteneurs donc l'application est coupée le temps du redémarrage.



