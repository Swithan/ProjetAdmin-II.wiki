# Analyse
## Besoins techniques:

•Il faut un sous domaine pour implémenter 2 sites et 1 outil web. Le premier site est le site grand public(www.woodytoys.be), le deuxième est pour les revendeurs b2b (b2b.woodytoys.be) enfin, l'outil web est pour les utilisateurs des services internes (réseau interne).

•Il doit pouvoir obtenir des infos sur le gestionnaire du Name Server du domaine Parent pour récupérer les requêtes.

•Les postes de travail internes doivent avoir accès au réseau externe.

## Solution:
Différents logiciel DNS peuvent répondre aux besoins du client. Les principaux sont comparés ci-dessous.

•Bind: depuis +30ans un des meilleurs/+utilisé inclut ipv6/dnssec/tsig/p-ê autoritative our recursive name server/intuitif et facile/interface ou via CLI/toutes plateformes

•Unbound: Plus récent avec des technologies et des fonctionnalités modernes/Que pour recursive name server/unix ou win

•PowerDNS: Similaire à Bind avec grosse commu mais que CLI

•Dnsmasq: gratuit/rapide/léger/facile/dhcp et dns forwarder/que CLI/recommandé pour petit network/GPL licence

•Erl-DNS: Ecrit en Erland d'où le nom/authoritative ns/rapide

•Microsoft DNS: Pour win/autho ou recurs/DNS zone file/inter ou cli/dnssec/dynamic dns/nsec3/...


## Choix du DNS:
Notre choix s'est porté sur Bind9 la dernière version de Bind car il convient aux besoins de ce projet.
Bind permet de configurer les serveurs en tant que DNS authoritaire et récursive.
Il est le plus populaire des logiciel DNS et donc avec la plus importante communauté et le plus de documentation.
Il est aussi facile à implémenter et est compatible avec toutes les plateformes.



### sources:
https://blog.hostdns.com/top-dns-server-software/
https://tinydns.org/compare-different-dns-servers/
# Configurations
# Documentation
# Sécurisation