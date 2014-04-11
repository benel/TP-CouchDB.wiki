Note installation sous Mac
------------------------------

* Installez [Node.js](http://nodejs.org)
* Installez les bibliothèques qui nous seront nécessaires :

        npm install follow emailjs ldapjs

Note installation sous Windows XP
------------------------------
* Créez un répertoire pour votre application de TP dans votre espace personnel.

* Lancez l'invite de commande, puis rendez vous dans votre répertoire de travail.

* Installez les modules follow et emailjs :

        npm install follow emailjs

L'installation du module ldapjs sous windows se déroule en deux étapes. 

* Installez tout d'abord le module node-gyp avec le paramètre d'environnement de compilation, comme suit :

        npm install node-gyp --msvs=2009
		
* De là, installez ldapjs

        npm install ldapjs
		
* Quelques messages d'erreurs vont apparaître dû à la tentative d'installation d'une version plus récente de node-gyp. Ceux-ci n'auront pas de conséquences pour notre utilisation du module.

Adaptateur (inversé) vers SMTP
------------------------------

* Consultez (rapidement) la documentation de CouchDB sur les [notifications de mise à jour](http://guide.couchdb.org/editions/1/fr/notifications.html). Quel est l'intérêt de cette technique vue en cours ?
* Consultez les bibliothèques [follow](https://github.com/iriscouch/follow/blob/master/README.md) et [emailjs](https://github.com/eleith/emailjs/blob/master/Readme.md).
* À l'aide de ces bibliothèques, écrivez avec Node.js un petit client qui scrutera les modifications de votre logiciel de gestion des départs à l'étranger. À chaque modification d'une convention d'étude concernant la filière MPL, le logiciel m'enverra un courriel via le serveur SMTP de l'UTT.

Mandataire d'authentification (LDAP)
------------------------------------

* Étudiez le code Node.js d'un [proxy HTTP](http://www.catonmat.net/c/41023). Expliquez pourquoi et comment le "streaming" est utilisé.
* Inspirez vous de ce code pour écrire un reverse proxy capable de déléguer toutes les requêtes de `http://localhost:8080/FOO` vers ` http://couchdb.test.hypertopic.org/abroad/_design/VOTRENOM/_rewrite/FOO`.
* Modifiez ce code pour que seuls les étudiants et personnels de l'UTT puissent faire des requêtes. Pour cela votre reverse proxy se connectera au serveur LDAP de l'UTT. Vous générerez une erreur 401, puis [récupérerez le login et le mot de passe dans la requête HTTP](http://stackoverflow.com/questions/5951552/basic-http-authentication-in-node-js/5957629#5957629), et utiliserez les commandes `bind` et `unbind` de la bibliothèque [ldapjs](http://ldapjs.org/).
* Dans quel cas pourrait-on faire en parallèle les requêtes aux deux services ? Comment faire pour ne répondre qu'à la réception des deux ?