Préparation du TP
-----------------

- Sur votre bureau, supprimez le dossier `TP-CouchDB` s'il existe.
- Lancez CouchDB.
- Dans un terminal, tapez : 
```shell
cd Desktop
git clone --branch TP4 https://github.com/benel/TP-CouchDB.git
cd TP-CouchDB/proxy
npm install
```

TODO : 

- proxy 
  - ldap-express-auth-middleware (ou express-cached-ldap)
  - express
  - express-basic-auth (ou express-authentication-basic)
- poller
  - follow
  - emailjs

Mandataire d'authentification (LDAP)
------------------------------------

* Étudiez le code Node.js d'un [proxy HTTP](http://www.catonmat.net/c/41023). Pour vous aider à comprendre son fonctionnement, changez le nom des variables en `requestIn`, `requestOut`, `responseIn` et `responseOut`. Expliquez pourquoi et comment le "streaming" est utilisé. 
* Inspirez vous de ce code pour écrire un reverse proxy capable de déléguer toutes les requêtes de `http://localhost:8080/{chemin}` vers ` http://couchdb.test.hypertopic.org/abroad/_design/{votreNom}/_rewrite/{chemin}`.
* Étudiez le code suivant:

```javascript
var http = require('http');
var ldap = require('ldapjs');
var app = require('express')();

var configuration = {
  port: 8080,
  upstreamHost: 'localhost',
  upstreamPort: 5984,
  upstreamPath: '/abroad/_design/student/_rewrite',
  ldapUrl: 'ldap://ldap.hypertopic.org',
  ldapId: 'cn', 
  ldapBase: 'dc=hypertopic,dc=org' 
};

/**
 * @implement Express middleware.
 */
function parseHttpCredentials(request, response, next) {
  var authorization = request.headers.authorization;
  if (authorization) {
    var token = authorization.split(" ");
    if (token[0]=='Basic' && token.length>1) {
      var credentials = new Buffer(token[1], 'base64').toString().split(':');
      request.auth = {
        login: credentials[0],
        password: credentials.length>1 ? credentials[1] : ""
      };
    }
    next();
  } else {
    response.setHeader('WWW-Authenticate', 'Basic realm=Authorization Required');
    response.sendStatus(401);
  }
}

/**
 * @implement Express middleware.
 */
function checkAuthenticationOnLDAP(request, response, next) {
  var auth = request.auth;
  var directory = ldap.createClient({url: configuration.ldapUrl});
  var ldapDn = configuration.ldapId + '=' + auth.login + ',' + configuration.ldapBase;
  directory.bind(ldapDn, auth.password, function(err) {
    if (err) {
      response.setHeader('WWW-Authenticate', 'Basic realm=Authorization Required');
      response.sendStatus(401);
    } else {
      directory.unbind();
      next();
    }
  });
}

/**
 * @implement Express middleware.
 */
function proxy(requestIn, responseOut, next) {
  responseOut.send('À vous de le faire...');
}

app.all('*', proxy);

app.listen(configuration.port, function() {
  console.log('Server running port ' + configuration.port);
});
```
* Documentez chaque middleware. Implémentez le proxy en vous basant sur ce que vous avez fait plus haut.
* Modifiez ce code pour que seuls les étudiants et personnels de l'UTT puissent faire des requêtes (pour cela votre reverse proxy se connectera au serveur LDAP de l'UTT). 

Adaptateur (inversé) vers SMTP
------------------------------

* Consultez (rapidement) la documentation de CouchDB sur les [notifications de mise à jour](http://guide.couchdb.org/editions/1/fr/notifications.html). Quel est l'intérêt de cette technique vue en cours ?
* À l'aide de la bibliothèque [follow](https://github.com/iriscouch/follow/blob/master/README.md), écrivez avec Node.js un petit client qui scrutera les modifications de votre logiciel de gestion des départs à l'étranger. 
* À l'aide de la bibliothèque [emailjs](https://github.com/eleith/emailjs/blob/master/Readme.md), modifiez votre client de sorte qu'à chaque modification d'une convention d'étude, il envoie un courriel au responsable de filière correspondant. Vous utiliserez le serveur SMTP de l'UTT.