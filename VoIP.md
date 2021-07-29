# Analyse  
## Besoins techniques
Il faut concevoir un plan d'adressage en téléphonie IP avec comme besoins : 
- Accessible en VoIP depuis internet à l'adresse (contact@woodytoys.be), les appels sont redirigés vers la secrétaire
- Les employés doivent pouvoir communiquer en interne et les commerciaux vers l'extérieur également, les postes détaillés : 
- La secrétaire doit disposer d'un softphone pour appeler n'importe qui via un PC
- Les ouvriers ont un poste téléphonique IP dans l'atelier et le hangar pour les communication interne avec les autres départements
- Le service comptable est séparé en 2 bureaux, c'est un numéro unique ainsi qu'un numéro spécifique par bureau. Ils peuvent joindre l'extérieur ainsi que tout le service interne sauf le directeur
- Les commerciaux sont réunis dans un seul bureau, ils peuvent joindre l'extérieur et tout le monde en interne sauf le directeur. Ils disposent de smartphone pour les déplacements
- La direction dispose d'un numéro qui est capable de joindre l'extérieur ainsi que tout le service interne. Dans le sens inverse les appels sont redirigés vers la secrétaire d'abord
Les employés ont besoin d'une boîte vocal.
## Solutions proposées
- Asterisk : C'est un framework open source leader dans le marché.
- 3CX : Grand concurrent d'Asterisk.
- FreeSWITCH : Similaire a Asterisk.
- Elastix : Basé sur Asterisk accompagné d'une interface web.
## Solution choisie
Notre choix s'est porté vers Asterisk et C3X car ils ont tous les deux de beaux profils en tant que PBX. Ils ont tous une version gratuit et payante donc de ce point de vue là, c'est égalité. Les deux logiciels sont capables de supporter tous les types d'entreprises, Asterisk est open-source. Il a été présenté au cours ce qui donne un grand avantage. Il possède en grosse communauté ce qui donne beaucoup de tutoriels et une présence en cas de problèmes.
## Sources
- https://www.3cx.fr/voip-sip/voix-sur-ip/
- https://telecomreseller.com/2020/09/09/all-about-freeswitch-and-how-it-compares-with-asterisk/
- https://techprojournal.com/3cx-vs-asterisk/
- https://www.voip-info.org/3cx/
- https://www.sangoma.com/blog/asterisk-freepbx-difference/#:~:text=Asterisk%20is%2C%20in%20fact%2C%20a%20communications%20toolkit.&text=FreePBX%2C%20as%20per%20the%20definition,PBX%20from%20that%20Asterisk%20core.
- http://selfserveur.com/elastix-serveur-dedie.php
- https://www.3cx.fr/blog/elastix-5/
- https://www.3cx.fr/societe/
- https://comparisons.financesonline.com/3cx-vs-asterisk

## Etapes de configuration
- https://www.3cx.fr/docs/manuel/configurer-votre-pbx/
- https://www.youtube.com/watch?v=PWJ6vDfKku8
# Configurations
# Documentation
# Sécurisation