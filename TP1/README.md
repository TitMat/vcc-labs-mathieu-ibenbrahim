
ETAPE 1 : 

question 1 : une machine virtuelle, c'est un espace d'une machine auquel on alloue des ressources ( de la machines ur laquelle la vm est ). Elle contient, un environnement complet de developpement partant de l'os. On peut creer une vm a partir d'une image.

question 2 : Separation des differents service pour une meme application, et optimisation des ressources d'une meme machine hote. Les ressources ( cpu, ram, espace memoire) sont optimise pour faire fonctionner plusieurs VM si l'on veut.

question 3 : La machine virtuelle est une partie de notre ordiateur cloisonne et ce qu'il se passe dedans reste dedans. Elle a des ressources de la machine hote mais pas toute, donc elle peut etre plus lente mais permet de travailler sur un os different par exemple.


on est en 172.17.0.2 cnt1 et 10.0.2.15 VM1 on remarque qu'on peut ping dans les 2 sens. 

ETAPE 2 : 

1) Un conteneur docker un environnemment d'execution sur la machine hote qui contient ses prores librairies, et dependance. 

2) Il n'y a pas d'os entre dans le conteneur alors que sur la vm oui. Puis c'est bien plus leger qu'une VM, c'est tres portatif. 

3) Parce que c'est tres leger et que ca permet de separer les services. C'est aussi tres facilement reproductible et rapidement. 

ETAPE 3 : 

1) Un Dockerfile, est plus simple pour creer plusieurs containeur, car si l'on veut modifier l'environnement creer pour une image il suffit de le modifier lui seul et pas relancer toute les commandes manuelles. c'est reproductible et facile a envoyer. 

2) Une image docker est le modele reproductible de l'environnement qui permet de creer et demarrer un container. Le container est l'environnement d'exection lance. 

Cela fonctionne si on a la fait le lien entre la vm et le service calculator sur les bon ports (5550:80)

ETAPE 4 : 

le docker compose est plus rapide. 

il a pour but de structurer les fichers. 



