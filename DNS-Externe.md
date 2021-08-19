# Analyse
## Besoins techniques:

•Il faut un sous domaine pour implémenter 2 sites et 1 outil web. Le premier site est le site grand public (www.woodytoys.be), le deuxième est pour les revendeurs b2b (b2b.woodytoys.be) enfin, l'outil web est pour les utilisateurs des services internes (réseau interne).

•Il doit pouvoir obtenir des infos sur le gestionnaire du Name Server du domaine Parent pour récupérer les requêtes.

•Les postes de travail internes doivent avoir accès au réseau externe.

## Solutions:
Différents logiciel DNS peuvent répondre aux besoins du client. Les principaux sont comparés ci-dessous.

•Bind: Existe depuis plus de 30ans et est un des meilleurs, le plus utilis. Il inclut ipv6/dnssec/tsig et autoritaire ou récursive name server. Bind est intuitif et facile à implémenter. Il est disponible via une interface ou via CLI sur toutes les plateformes.

•Unbound: Plus récent avec des technologies et des fonctionnalités modernes. Il n'est utilisable qu'en tant que recursive name server et sur Unix ou Windows.

•PowerDNS: Est similaire à Bind avec une importante communauté mais n'est disponible qu'en CLI.

•Dnsmasq: Est gratuit, rapide, léger et facile. Peut faire DHCP et DNS forwarder. N'est disponible qu'en CLI. Est plutôt recommandé pour les petits network. Est GPL licence.

•Erl-DNS: Est écrit en Erland d'où le nom. Est autoritaire et assez rapide.

•Microsoft DNS: Pour Windows. Peut faire un serveur DNS autoritaire ou recursive. Est disponible via interface ou en CLI.


## Choix du DNS:
Notre choix s'est porté sur Bind9 la dernière version de Bind car il convient aux besoins de ce projet.
Bind permet de configurer les serveurs en tant que DNS authoritaire et récursive.
Il est le plus populaire des logiciel DNS et donc avec la plus importante communauté et le plus de documentation.
Il est aussi est compatible avec toutes les plateformes.



### Sources:
https://blog.hostdns.com/top-dns-server-software/
https://tinydns.org/compare-different-dns-servers/

# Configurations
Les fichiers de configurations sont disponibles ici : [DNS externe](https://github.com/Swithan/ProjetAdmin-II/tree/main/DNS_externe)

# Documentation
## Organisation

* [Fichier de zone](https://github.com/Swithan/ProjetAdmin-II/blob/main/DNS_externe/zones/db.m1-6) : Contient tout les records du domaine
* [Hosts](https://github.com/Swithan/ProjetAdmin-II/blob/main/DNS_externe/hosts) : Contient les configurations d'adresses IP (dont l'IP du container Docker)
* [Configuration des zones](https://github.com/Swithan/ProjetAdmin-II/blob/main/DNS_externe/named.conf.local) : Contient les liens vers les fichiers de zone
* [Options](https://github.com/Swithan/ProjetAdmin-II/blob/main/DNS_externe/named.conf.options) : Contient les configurations des options
## Installation
- docker pull swithan/projet-admin:dns_externe
- docker run -dit -p 53:53/udp -p 53:53/tcp --name=soa -h ns swithan/projet-admin:dns_externe
## Maintenance
La maintenance du DNS consiste à tenir à jour les différentes configurations en cas de changement dans la structure du réseau de l'entreprise.<br/>
Cela se fait via la modification des fichiers de configuration.
Il est aussi nécessaire que le serveur et ses outils soit à jour.<br/>
Pour cela, il faut utiliser les commandes suivantes:

`apt-get update`
`apt-get upgrade`
`apt-get update bind9`
## Troubleshooting
Les principaux outils de troubleshooting DNS sont:
- dig: Dig demande des informations au serveur telles que l'adresse ip d'un serveur dont on connait le nom. Cela permet de voir si le DNS fonctionne correctement. 
- Wireshark/Tcpdump: Ces deux outils similaires permettent de voir le flux de paquets entrant et sortant, y compris les paquets DNS.
- Les fichiers de log: Des erreurs peuvent apparaître dans le fichier /var/log/messages. Le consulter en cas de problème peut aider à débugger le DNS.
## Erreurs fréquentes
- La seule erreur lors de la configuration était d'exposer le port 53 en UDP et TCP => La commande était : -p 53:53/udp -p 53:53/tcp
# Sécurisation 