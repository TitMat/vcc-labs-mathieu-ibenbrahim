# Étape 1
![Architecture](./archi.jpeg)

## Étape 2 :
1) vm-calc est la seule VM avec une IP flottante. Elle héberge le frontend calc-service, publié en 50000:80, donc l'utilisateur envoie ses requêtes sur le port 50000. Elle sert aussi de bastion SSH (TCP 22) pour accéder aux quatre VM internes, vm-sum, vm-sub, vm-mul et vm-div, et c'est elle qui les appelle pour faire les calculs.

2) Chaque service a sa propre VM, avec un seul conteneur. Sur une seule machine, une panne couperait toute l'application et les services se partageraient les ressources. Là, chaque VM est indépendante, on peut la redémarrer ou la redimensionner sans toucher aux autres, et les services d'opération restent sur le réseau privé, inaccessibles depuis Internet.

## Étape 3 :
1) L'utilisateur vers vm-calc sur son IP flottante, en TCP 50000 pour le HTTP et TCP 22 pour le SSH. Ensuite, sur le réseau privé 192.168.20.0/24, vm-calc vers vm-sum en TCP 50001, vm-sub en 50002, vm-mul en 50003 et vm-div en 50004. Le SSH vers les VM internes passe par vm-calc.

2) Chaque port ouvert est un risque en plus. Les services d'opération ne doivent répondre qu'à vm-calc, pas à Internet. On ouvre donc seulement le 50000 et le 22 sur vm-calc, et les ports 50001 à 50004 sur le réseau privé, avec des règles limitées aux groupes de sécurité.

3) Non. Docker Compose déploie sur une seule machine, il ne peut pas répartir les services sur plusieurs VM. Il faudrait un orchestrateur comme Docker Swarm ou Kubernetes. Ici, on lance chaque conteneur directement sur sa VM.
