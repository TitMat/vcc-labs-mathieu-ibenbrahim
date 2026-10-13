## Étape 1 :
1) On peut dire qu'un réseau privé, c'est un réseau accessible par des machines spécifiques. Son rôle dans une infrastructure cloud, c'est de séparer les responsabilités et limiter l'accès au cloud à des machines spécifiques. Le rôle d'un routeur externe, c'est de jouer le rôle d'une porte d'entrée à ce réseau depuis l'extérieur. 
2) Pour répondre aux différents besoins des différents services et VM selon le besoin de calcul qu'ils ont 
3) Les paquets arrivent de VPN externe au routeur, qui les cheminent vers le réseau privé Net-Discovery. (??)

## Étape 2 :
1) Il faut générer une paire de clés SSH et associer une adresse IP flottante à notre machine virtuelle, et ensuite, depuis la machine hôte, se faire un SSH avec la machine virtuelle.
2) l'adresse IP privée permet à notre machine virtuelle de communiquer avec son réseau privé. L'adresse IP flottante, elle permet de communiquer avec l'extérieur et avec Internet. Les groupes de sécurité permettent de jouer le rôle d'un pare-feu et de gérer les entrées-sorties sur le réseau. 
3) * Si chaque machine virtuelle avait une adresse publique, alors toutes les machines pourront accéder à notre machine virtuelle, et ça peut poser des problèmes au niveau de la sécurité. On n'aura pas suffisamment d'adresses IP IPv4 pour tout le monde.

## Étape 3 :
1) Pour filtrer les requêtes entrantes et sortantes ??
2) La requête part de mon ordinateur vers l'IP flottante sur le port 5000. Le routeur externe la reçoit, traduit l'adresse destination vers l'IP privée de la VM (NAT), le groupe de sécurité autorise le passage (TCP/5000), et le paquet atteint hello-api qui écoute sur le port 5000 de la VM.

NB: le routeur fait le NAT de l'adresse IP flottante, sachant que l'adresse IP flottante, elle, appartient à la VM. 

## Étape 4 :
1) Une image officielle contient un système d'exploitation vierge, tandis qu'un snapshot conserve l'état d'une VM à un instant donné, avec sa configurations 
2) Il permet d'adapter les ressources (CPU, RAM) selon les besoins, d'améliorer les performances sans réinstaller la VM 
3) Lorsqu'on souhaite reproduire ou remplacer rapidement une VM en conservant sa configurations, sans devoir tout réinstaller 