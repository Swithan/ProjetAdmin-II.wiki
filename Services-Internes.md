# Résolveur DNS
## Analyse

### Besoins techniques
Un résolveur DNS doit être implémenté afin de garantir l'accès aux différents services internes et externes pour les employés de l'entreprise. 

### Identification et comparaison des solutions possibles
1. Bind9: Peut être utilisé comme résolveur ou comme serveur autoritaire. Il est également le plus largement rependu ce qui facilite le travail de recherche et augmente la probabilité de trouver une solution à un problème.
2. Unbound: Unbound ne peut pas servir comme serveur autoritaire, mais est très modulaire. 
3. PowerDNS: Comporte les mêmes fonctionnalités que Bind sauf qu'il n'est configurable qu'en ligne de commandes. L'avantage cependant est qu'il offre la possibilité de séparer les fonctions autoritaires des fonctions récursives. 
4. Dnsmasq: Est gratuit, rapide, léger et facile. Peut faire DHCP et DNS forwarder. N'est disponible qu'en CLI. Est plutôt recommandé pour les petits network. Est GPL licence.

•Erl-DNS: Est écrit en Erland d'où le nom. Est autoritaire et assez rapide.

•Microsoft DNS: DNS pour Windows.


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
Voir [DNS Externe](https://github.com/Swithan/ProjetAdmin-II/wiki/DNS-Interne#analyse)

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
Voir [Web externe](https://github.com/Swithan/ProjetAdmin-II/wiki/Web-Externe#analyse)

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
