Préparation du TP
-----------------

- S'il y a un dossier sur le bureau nommé "TP-CouchDB", supprimez le.
- Lancez CouchDB.
-  Dans un terminal, tapez :
```shell
cd ~/Desktop
git clone https://github.com/benel/TP-CouchDB.git
cd TP-CouchDB/api
couchapp push
```

Mandataire d'authentification (par LDAP)
----------------------------------------

1. Dans un terminal, tapez les commandes suivantes : 
```shell
cd ~/Desktop/TP-CouchDB
mkdir proxy
cd proxy
touch server.js
npm init
```
2. Répondez aux questions. Puis tapez la commande suivante : 
```shell
npm install express
```
3. Éditez le fichier `server.js` : 
```javascript
const app = require('express')();

const port = 8080;

app.listen(port, function() {
  console.log(`Test it on http://cuicui.local:${port}`);
});
```
4. D'après sa documentation, à quoi sert le framework `ExpressJS`. Testez le code ci-dessus. Pourquoi le message d'erreur obtenu est-il une bonne nouvelle ? Quelle partie du proxy venez-vous de créer ?
5. Tapez la commande suivante : 
```shell
npm install express-http-proxy
```
6. Ajoutez au fichier précédent les commandes suivantes : 
```javascript
const proxy = require('express-http-proxy');

app.use(proxy('cuicui.local:5984'));
```
7. Comment appelle-t-on les objets qui sont en paramètres de la fonction `use` d'ExpressJS ?
8. D'après la documentation d'`express-http-proxy` à quoi sert celui-ci ? Quelle autre partie du proxy venez-vous de créer ? 
9. Quel est la différence entre entre un "reverse proxy" et un proxy classique ? D'après les paramètres utilisés dans le constructeur dans quel cas est-on ici ?
10. Retrouvez le code du [middleware](https://www.npmjs.com/package/express-http-proxy) et cherchez y les appels à la fonction `pipe`. Qu'est-ce que cela vous apprend sur son fonctionnement ?
11. Testez le code saisi.
12. Tapez la commande suivante : 
```shell
npm install express-basic-auth
```
13. Ajoutez au fichier précédent les commandes suivantes : 
```javascript
const basicAuth = require('express-basic-auth');

app.use(basicAuth({
  challenge: true,
  users:{'alice':'lapinblanc'}
}));
```
14. À quoi sert d'après vous ce code ? À quel endroit précis doit avoir lieu l'appel de ce "middleware" ?
15. Testez le code ci-dessus avec une authentification fausse, puis avec une authentification correcte. Dans ce dernier cas, à votre avis, qui envoie cette erreur 401 ? Que devrait-on ajouter à votre chaîne de traitement ?
16. Ajoutez à votre fichier (au bon endroit) : 
```javascript
app.use(function(request, response, next) {
  delete request.headers.authorization;
  next();
});
```
17. Que venez-vous de créer ? Que fait-il ? À quel endroit faut-il le placer ?
18. Tapez la commande suivante : 
```shell
npm install ldapauth-fork
```
19. Dans le fichier, ajoutez : 
```shell
const Ldap = require('ldapauth-fork');

let directory = new Ldap({
  url: 'ldap://ldap.utt.fr',
  searchBase: 'ou=People,dc=utt,dc=fr',
  searchFilter: '(uid={{username}})'
});
```
20. Dans le fichier, en vous basant sur la documentation d'`express-basic-auth` trouvez à la place de quoi il faut mettre : 
```javascript
  authorizeAsync: true,  
  authorizer: function(username, password, callback) {
    directory.authenticate(username, password, function(err, user) {
      return callback(null, !!user);
    });
  }
```
21. Si on s'intéresse maintenant à votre programme dans son ensemble, que fait-il ? Testez-le.

Adaptateur (inversé) vers SMTP
------------------------------

1. Dans un terminal, tapez les commandes suivantes et répondez aux questions qu'il vous pose :

```shell
cd ~/Desktop/TP-CouchDB
mkdir poller
cd poller
touch poller.js
npm init
```

2. Consultez (rapidement) la documentation de CouchDB sur les [notifications de mise à jour](http://guide.couchdb.org/editions/1/fr/notifications.html). Quel est l'intérêt de cette technique vue en cours ?
3. À l'aide de la bibliothèque [follow](https://www.npmjs.com/package/follow), écrivez avec Node.js un petit client (appelé `poller`) qui scrutera les modifications de votre API de gestion de tweets. Il ne doit le faire que pour les *nouveaux* tweets. Testez le (en ajoutant des tweets avec la console Web de CouchDB).
4. Modifiez votre "poller" pour qu'il réagisse uniquement lorsque le tweet *mentionne* un utilisateur.
5. À l'aide de la bibliothèque [emailjs](https://www.npmjs.com/package/emailjs), modifiez votre "poller" de sorte qu'une notification soit envoyée à la personne mentionnée.