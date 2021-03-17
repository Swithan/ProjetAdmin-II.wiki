# Analyse
## Besoins techniques:

•Chaque employé doit avoir son adresse e-mail personnel avec pour format: nom.prenom@woodytoys.be .
En plus de ces addresses, une adresse "contact@woodytoys.be" doit rediriger avec le secrétariat et une autre adresse "b2b@woodytoys.be" doit rediriger vers les commerciaux.

•Le courrier e-mail doit être accessible via un client mail classique.

•Les e-mails doivent être accessibles depuis l'entreprise, le domicile ou en déplacement.


## Solutions:
Postfix: A beaucoup de documentation et une grande communauté. C'est sécurisé et rapide.

Exim: N'est disponible que sur Unix-like.

OpenSMTPD: Est assez récent mais moins connu que d'autres.

qmail: Est peu connu.

Sendmail: Est rapide, facile à configurer et rapide mais moins sécurisé.


## Choix:
Notre choix s'est tourné vers Postfix pour ça facilité de configuration, sa rapidité, sa sécurité et surtout car c'est le plus connu.
Postfix est depuis longtemps le plus utilisé dans son domaine.



### Sources: https://www.alsacreations.com/tuto/lire/614-Serveur-mail-Postfix.html       https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique   https://blog.mailtrap.io/postfix-sendmail-exim/
# Configurations
# Documentation
# Sécurisation