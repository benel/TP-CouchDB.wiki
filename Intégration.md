Quelque chose a changé sur le Web en 2004 quand Google a lancé Gmail : le délai entre les actions de l'utilisateur et la réaction de l'interface, inhérent aux applications Web, semblait avoir disparu. La raison en est que les actions de l'utilisateur ne déclenchent plus le chargement d'une nouvelle page mais le chargement asynchrone de données structurées (en XML ou dans un autre format), et, une fois les données récupérées, la mise à jour ciblée des parties affectées de l'interface en HTML. 
Bien que les composants technologiques utilisés n'étaient pas nouveaux, leur combinaison l'était, rendue possible grâce à la fin de la "guerre des navigateurs".
C'est cette [nouvelle approche pour les applications Web](http://adaptivepath.org/ideas/ajax-new-approach-web-applications/) qui a été baptisée "Ajax" en 2005.

Dans ce TP, on utilisera "React" un framework conçu par Facebook pour simplifier le développement de ce type d'applications.
Les requêtes à notre API seront lancées à l'aide de la méthode [`ajax`](http://api.jquery.com/jQuery.ajax/) de la bibliothèque de programmation "jQuery".

# Préparation du TP

- Sur votre bureau, supprimez le dossier `TP-CouchDB` s'il existe. 
- Dans un terminal, tapez : 
```shell
cd Desktop
git clone --branch TP3 https://github.com/benel/TP-CouchDB.git
cd TP-CouchDB/api
couchapp push
cd ../app
npm install
npm start
```