# Résolveur DNS
## Analyse

### Besoins techniques
Un résolveur DNS doit être implémenté afin de garantir l'accès aux différents services internes et externes pour les employés de l'entreprise. 

### Identification et comparaison des solutions possibles
1. Bind9: Peut être utilisé comme résolveur ou comme serveur autoritaire. Il est également le plus largement rependu ce qui facilite le travail de recherche et augmente la probabilité de trouver une solution à un problème.
2. Unbound: Unbound ne peut pas servir comme serveur autoritaire, mais est très modulaire. 
3. PowerDNS: Comporte les mêmes fonctionnalités que Bind sauf qu'il n'est configurable qu'en ligne de commandes. L'avantage cependant est qu'il offre la possibilité de séparer les fonctions autoritaires des fonctions récursives. 
4. Dnsmasq: Est gratuit, rapide, léger et facile. Peut faire DHCP et DNS forwarder. N'est disponible qu'en CLI. Est plutôt recommandé pour les petits network. Est GPL licence.

5. Erl-DNS: Est écrit en Erland d'où le nom. Est autoritaire et assez rapide.

6. Microsoft DNS: DNS pour Windows.


### Choix du DNS:
Notre choix s'est porté sur Bind9 la dernière version de Bind car il convient aux besoins de ce projet.
Bind permet de configurer les serveurs en tant que DNS authoritaire et récursive.
Il est le plus populaire des logiciel DNS et donc avec la plus importante communauté et le plus de documentation.
Il est aussi est compatible avec toutes les plateformes.
 
### Éléments de configuration
1. Routes vers les différents services
2. Docker

## Configurations
## Documentation
## Sécurisation

# DNS Interne
## Analyse
### Besoins techniques
Un serveur DNS doit être implémenté afin de garantir l'accès aux différents services internes. 

### Identification et comparaison des solutions possibles
Différents logiciel DNS peuvent répondre aux besoins du client. Les principaux sont comparés ci-dessous.

1. Bind: Existe depuis plus de 30ans et est un des meilleurs, le plus utilis. Il inclut ipv6/dnssec/tsig et autoritaire ou récursive name server. Bind est intuitif et facile à implémenter. Il est disponible via une interface ou via CLI sur toutes les plateformes.

2. Unbound: Plus récent avec des technologies et des fonctionnalités modernes. Il n'est utilisable qu'en tant que recursive name server et sur Unix ou Windows.

3. PowerDNS: Est similaire à Bind avec une importante communauté mais n'est disponible qu'en CLI.

4. Dnsmasq: Est gratuit, rapide, léger et facile. Peut faire DHCP et DNS forwarder. N'est disponible qu'en CLI. Est plutôt recommandé pour les petits network. Est GPL licence.

5. Erl-DNS: Est écrit en Erland d'où le nom. Est autoritaire et assez rapide.

6. Microsoft DNS: Pour Windows. Peut faire un serveur DNS autoritaire ou recursive. Est disponible via interface ou en CLI.

### Technologie choisie 

Notre choix s'est porté sur Bind9 la dernière version de Bind car il convient aux besoins de ce projet. Bind permet de configurer les serveurs en tant que DNS authoritaire et récursive. Il est le plus populaire des logiciel DNS et donc avec la plus importante communauté et le plus de documentation. Il est aussi est compatible avec toutes les plateformes.

### Éléments de configuration
1. Fichier de zones
2. Résolution de nom
3. Docker


## Configurations
## Documentation
## Sécurisation

# Web interne
## Analyse
### Besoins techniques 
Un outil ERP (Enterprise Resource Planning) Web est nécessaire pour l'organisation et la gestion de l'entreprise. Ce site doit être accessible uniquement en interne et utilise des technologies telles que MySql et PHP afin de rendre ce dernier dynamique. 

### Identification et comparaison des solutions possibles
1. Apache HTTP Server : C'est le plus populaire concernant les serveurs web. C'est le logiciel le plus documenté et il possède http/2. Il fonctionne avec une architecture modulaire et évolutive.

2. Nginx : Ce logiciel repose sur une architecture évènementielle asynchrone. C'est également un des plus populaires concernant le service web.

3. Apache Tomcat : Ce logiciel est plutôt tourné pour des applications avec du java. Il peut également fonctionner comme serveur web en passant par coyote.

4. Node.js : Concernant node.js, c'est environnement Javascript qui peut être utilisé en tant que serveur web. Il utilise une architecture évènementiels capable de gérer des entrées et sorties de manière asynchrone. Il fait partie de la partie web directement et pas de là partie logiciel tel que Apache ou Nginx.

5. Lighttpd : Pour lighttpd son avantage est sa faible utilisation de la mémoire, cpu tout en étant très rapide. Il repose sur une architecture évènementielle également.

### Solution choisie

Nous hésitions entre Apache HTTP Server et Nginx pour la partie web du projet. La grande différence est que Apache se base sur les processus pour la gestion des connexions tant dis que Nginx a une approche évènementielle. Nous avons décidé de sélectionner Nginx pour plusieurs raisons. Il est plus performant que Apache dû à sa structure légère et sa rapidité. Selon plusieurs avis, il est plus simple d'utilisation concernant la partie configuration. Une des personnes de notre groupe a déjà utilisé Nginx c'est également une raison de notre choix. Dernièrement, nous utilisons également Ngingx pour le site web vitrine (externe). Il est plus facile de répéter une configuration que de devoir découvrir une nouvelle solution. 

### Éléments de configuration
1. Site web PHP
2. Base de données (MySql)
3. Serveur web (solution non définie)

## Configurations
## Documentation
## Sécurisation

# Postes utilisateurs
## Analyse
### Besoins techniques
Un plan d'adressage doit être proposé. Celui-ci permettra d'identifier les sous-réseaux attribués à chaque département. 

### Éléments de configuration
1. Liste des départements
2. Attribution des adresses IP

## Configurations
## Documentation
## Sécurisation
