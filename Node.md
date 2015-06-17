* Vérifiez que `node` est disponible en ligne de commande.
* Installez dans votre dossier de travail les bibliothèques qui nous seront nécessaires :

        npm install follow emailjs ldapjs express

Adaptateur (inversé) vers SMTP
------------------------------

* Consultez (rapidement) la documentation de CouchDB sur les [notifications de mise à jour](http://guide.couchdb.org/editions/1/fr/notifications.html). Quel est l'intérêt de cette technique vue en cours ?
* À l'aide de la bibliothèque [follow](https://github.com/iriscouch/follow/blob/master/README.md), écrivez avec Node.js un petit client qui scrutera les modifications de votre logiciel de gestion des départs à l'étranger. 
* À l'aide de la bibliothèque [emailjs](https://github.com/eleith/emailjs/blob/master/Readme.md), modifiez votre client de sorte qu'à chaque modification d'une convention d'étude, il envoie un courriel au responsable de filière correspondant. Vous utiliserez le serveur SMTP de l'UTT.

Mandataire d'authentification (LDAP)
------------------------------------

* Étudiez le code Node.js d'un [proxy HTTP](http://www.catonmat.net/c/41023). Pour vous aider à comprendre son fonctionnement, changez le nom des variables en `requestIn`, `requestOut`, `responseIn` et `responseOut`. Expliquez pourquoi et comment le "streaming" est utilisé. 
* Inspirez vous de ce code pour écrire un reverse proxy capable de déléguer toutes les requêtes de `http://localhost:8080/{chemin}` vers ` http://couchdb.test.hypertopic.org/abroad/_design/{votreNom}/_rewrite/{chemin}`.
* Modifiez ce code pour que seuls les étudiants et personnels de l'UTT puissent faire des requêtes. Pour cela votre reverse proxy se connectera au serveur LDAP de l'UTT. Vous générerez une erreur 401, puis [récupérerez le login et le mot de passe dans la requête HTTP](http://stackoverflow.com/questions/5951552/basic-http-authentication-in-node-js/5957629#5957629), et utiliserez les commandes `bind` et `unbind` de la bibliothèque [ldapjs](http://ldapjs.org/).
* Dans quel cas pourrait-on faire en parallèle les requêtes aux deux services ? Comment faire pour ne répondre qu'à la réception des deux ?