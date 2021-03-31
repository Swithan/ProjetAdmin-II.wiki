# Analyse
## Besoins techniques:

•Chaque employé doit avoir son adresse e-mail personnel avec pour format: nom.prenom@woodytoys.be .
En plus de ces addresses, une adresse "contact@woodytoys.be" doit rediriger avec le secrétariat et une autre adresse "b2b@woodytoys.be" doit rediriger vers les commerciaux.

•Le courrier e-mail doit être accessible via un client mail classique.

•Les e-mails doivent être accessibles depuis l'entreprise, le domicile ou en déplacement.


## Solutions:
Postfix: A beaucoup de documentation et une grande communauté. Postix est encore entretenu et évolue toujours. Ca permet des améliorations, des corrections en cas de bugs ou de failles de sécurité. C'est orienté sécurité. Il est possibile d'avoir un anti-spam intégré avec des addons.

Exim: N'est disponible que sur Unix-like et est donc spécialisé pour ceux-ci. Exim a une syntaxe semblable à la programmation et permet de réaliser des configurations complexes.

OpenSMTPD: Est assez récent mais moins connu que d'autres.

qmail: Est peu connu.

Sendmail: Est rapide et facile à configurer mais moins sécurisé. Sendmail subi un important déclin depuis plus de deux décennies. 


## Choix:
Notre choix s'est tourné vers Postfix pour son importante documentation, le fait que ça soit toujours actif et son orientation sécurité avec son anti-spam en addons. Nous laissons le choix au client pour son logiciel de messagerie mail mais nous lui conseillons Thunderbird qui est gratuit et intègre un anti-spam alors que Outlook est moins sécurisé, payant et est la principale cible des attaques virales.

### Sources: 
https://www.alsacreations.com/tuto/lire/614-Serveur-mail-Postfix.html       https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique   https://blog.mailtrap.io/postfix-sendmail-exim/  https://www.zdnet.fr/pratique/outlook-express-ou-thunderbird-quel-logiciel-de-messagerie-choisir-39332480.htm#:~:text=Thunderbird%20est%20un%20%C3%A9quivalent%20libre,manque%20en%20revanche%20un%20agenda.
# Configurations
# Documentation
# Sécurisation