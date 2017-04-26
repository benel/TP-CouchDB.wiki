Quelque chose a changé sur le Web en 2004 quand Google a lancé Gmail : le délai entre les actions de l'utilisateur et la réaction de l'interface, inhérent aux applications Web, semblait avoir disparu. La raison en est que les actions de l'utilisateur ne déclenchent plus le chargement d'une nouvelle page mais le chargement asynchrone de données structurées (en XML ou dans un autre format), et, une fois les données récupérées, la mise à jour ciblée des parties affectées de l'interface en HTML. 
Bien que les composants technologiques utilisés n'étaient pas nouveaux, leur combinaison l'était, rendue possible grâce à la fin de la "guerre des navigateurs".
C'est cette [nouvelle approche pour les applications Web](http://adaptivepath.org/ideas/ajax-new-approach-web-applications/) qui a été baptisée "Ajax" en 2005.

Dans ce TP, on utilisera "React" un framework conçu par Facebook pour simplifier le développement de ce type d'applications.
Les requêtes à notre API seront lancées à l'aide de la méthode [`ajax`](http://api.jquery.com/jQuery.ajax/) de la bibliothèque de programmation "jQuery".

# Préparation du TP

- Sur votre bureau, supprimez le dossier `TP-CouchDB` s'il existe.
- Lancez CouchDB.
- Dans un terminal, tapez : 
```shell
cd Desktop
git clone --branch TP3 https://github.com/benel/TP-CouchDB.git
cd TP-CouchDB/api
couchapp push
```

Pour simplifier l'accès à l'API que vous avez développée la dernière fois, des règles de réécriture ont été définies. Repérez les URI [concernant un hashtag](https://github.com/benel/TP-CouchDB/commit/04c19460b8d64ee032b37e14a7e887cc098e44b5), [un utilisateur](https://github.com/benel/TP-CouchDB/commit/2a85842473d545257b89eec42d4d24bae4a225ad), [tous les tweets](https://github.com/benel/TP-CouchDB/commit/4e230c9eed18fb4137ff8a93ea608261520635b2). Testez sur votre poste les URI de tous les tweets, du hashtag `#matin` et de l'utilisateur `@tartempion`. 

- Dans le terminal de tout à l'heure, tapez : 
```shell
cd ../app
npm install
npm start
```

- Observez dans votre navigateur les requêtes Ajax (`XHR` pour `XmlHttpRequest`). Dans la console Web de CouchDB, changez le paramètre d'activation de CORS. Qu'est-ce qui change dans votre application ? Pourquoi ? Rétablissez les paramètres permettant à votre application de fonctionner.

# Récupération de données avec Ajax

- Que se passe-il lorsque vous cliquez sur un utilisateur, une mention ou un hashtag ?
- Observez dans votre navigateur les requêtes Ajax (`XHR` pour `XmlHttpRequest`). En quoi est-ce cohérent avec le problème découvert plus haut ?
- Consultez [les "routes" de votre application](https://github.com/benel/TP-CouchDB/blob/TP3/app/src/index.js). Quel rapport y a-t-il entre les routes de votre application et celles de votre API ?
- À quel endroit du code, la requête Ajax est-elle lancée ?
- Corrigez en conséquence une à deux lignes de `App.js` afin d'avoir à la fois les trois types d'affichage qui fonctionnent (tous les tweets, tweets concernant un hashtag, tweets concernant un utilisateur). Indice : repérez dans les autres parties du code comment, dans React.js, on récupère les paramètres de création d'un composant.

# Modification de données avec Ajax

- Essayez de créer un tweet. Plusieurs fois? Que se passe-t-il ?
- Ou se trouve la méthode censée gérant cette création. Que manque-t-il ?
- Corrigez le code en conséquence. Indices : retrouvez la forme des requêtes, URI, entêtes et corps utilisés lors du premier TP, consultez la documentation de la méthode [`jQuery.ajax()`](http://api.jquery.com/jquery.ajax/) pour trouver le nom des paramètres correspondant.

# Récupération de données avec Ajax sur un service tiers

Nous voudrions incorporer à la page correspondant à un hashtag, les tweets issus de Twitter comportant ce même hashtag.

- Consultez l'[introduction de la documentation de l'API REST de Twitter](https://dev.twitter.com/rest/public). Quelles sont les deux contraintes qui vont rendre plus difficile l'intégration de ce service par rapport à notre propre service ? Quelles solutions proposez-vous ?
- Créez vous un compte (si vous n'en avez pas) ainsi qu'une application de test pour obtenir une clef et un secret.
- Cherchez dans [le catalogue des packages Node.js](https://www.npmjs.com), un proxy vers Twitter (`twitter-proxy`). Installez-le.
- Configurez le avec votre clef et votre secret et lancez le proxy.
- Consultez la [documentation de l'API de recherche](https://dev.twitter.com/rest/public/search) pour trouver l'URI correspondant au hashtag `#Presidentielle2017`. Et interrogez en conséquence votre proxy (avec RESTClient pour avoir la coloration syntaxique). Analysez le format et repérez l'emplacement des informations correspondant à votre propre API.
- Modifiez votre application pour qu'elle interroge non seulement votre propre API mais aussi le proxy. Attention à ne pas dépasser la fréquence des requêtes autorisée.