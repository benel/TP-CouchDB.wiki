* Installez [Node.js](http://nodejs.org)
* Installez les bibliothèques qui nous seront nécessaires :

        npm install follow emailjs ldapjs

Adaptateur (inversé) vers SMTP
------------------------------

* Nous utiliserons les bibliothèques [follow](https://github.com/iriscouch/follow/blob/master/README.md) et [emailjs](https://github.com/eleith/emailjs/blob/master/Readme.md).Regardez comment les utiliser.

Mandataire d'authentification (LDAP)
------------------------------------

* Étudiez le code Node.JS d'un [proxy HTTP](http://www.catonmat.net/c/41023). Expliquez pourquoi et comment le "streaming" est utilisé.
* Inspirez vous de ce code pour écrire un reverse proxy capable de déléguer toutes les requêtes de `http://localhost:8080/FOO` vers ` http://lo10.iriscouch.com/students_mobility/_design/VOTRENOM/_rewrite/FOO`.
* Modifiez ce code pour que seuls les étudiants et personnels de l'UTT puissent faire des requêtes. Pour cela votre reverse proxy se connectera au serveur LDAP de l'UTT. Vous utiliserez les commandes `bind` et `unbind` de la bibliothèque [ldapjs](http://ldapjs.org/).