# Analyse
## Besoins techniques 
- Le client a besoin de la mise en place d'un portail web ayant l'url (www.woodytoys.be). Ce site web permettra aux utilisateurs de pouvoir visualiser la gamme de produits de l'entreprise. Concernant le développement celui s'effectuera en HTML/CSS.  
  
- Le client souhaite un portail web pour ses revendeurs uniquement. Il aura comme objectif la vente en ligne de leurs produits. L'url sera (www.b2b.woodytoys.be). Du côté du développement cela se fera en PHP/MySQL.  

## Solutions proposées
- Apache HTTP Server  
C'est le plus populaire concernant les serveurs web. C'est le logiciel le plus documenté et il possède http/2. Il fonctionne avec une architecture modulaire et évolutive.  
  
- Nginx 
Ce logiciel repose sur une architecture évènementielle asynchrone. C'est également un des plus populaires concernant le service web.  
   
- Apache Tomcat  
Ce logiciel est plutôt tourné pour des applications avec du java. Il peut également fonctionner comme serveur web en passant par coyote.
   
- Node.js  
Concernant node.js, c'est environnement Javascript qui peut être utilisé en tant que serveur web. Il utilise une architecture évènementiels capable de gérer des entrées et sorties de manière asynchrone. Il fait partie de la partie web directement et pas de là partie logiciel tel que Apache ou Nginx.  
  
- Lighttpd   
Pour lighttpd son avantage est sa faible utilisation de la mémoire, cpu tout en étant très rapide. Il repose sur une architecture évènementielle également.
## Solutions choisie
Nous hésitions entre Apache HTTP Server et Nginx pour la partie web du projet. La grande différence est que Apache se base sur les processus pour la gestion des connexions tant dis que Nginx a une approche évènementielle. Nous avons décidé de sélectionner Nginx pour plusieurs raisons. Il est plus performant que Apache dû à sa structure légère et sa rapidité. Selon plusieurs avis, il est plus simple d'utilisation concernant la partie configuration. Une des personnes de notre groupe a déjà utilisé Nginx c'est également une raison de note choix.
## Etapes de configuration
Nginx se lance automatiquement via la commande :  
- sudo service nginx start  
  
Nginx fonctionne avec des signaux il y a 4 possibilités :  
- sudo nginx -s stop : Ceci va interrompre Nginx.  
- sudo nginx -s quit : Interruption après que toutes les requêtes actives ont obtenu une réponse.  
- sudo nginx -s reload : Le fichier de configuration est à nouveau chargé sans que le serveur soit interrompu.  
- sudo nginx -s reopen : Les log-files sont relancés.  
  
Pour afficher la liste des processus exécutés :  
- sudo ps -ax | grep nginx  
    
## Sources
  
- https://www.ionos.fr/digitalguide/serveur/configuration/tutoriel-nginx-premiers-pas-avec-nginxconf/
- https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm
- https://kinsta.com/fr/blog/nginx-vs-apache/
- https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/
- https://webdock.io/en/docs/how-guides/shared-hosting-multiple-websites/how-configure-nginx-to-serve-multiple-websites-single-vps
- https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/#:~:text=On%20dit%20que%20NGINX%20offre,fichier%20de%20configuration%20principal%20HTTPd.&text=Les%20fichiers%20.


  

  
# Configurations
# Documentation
# Sécurisation