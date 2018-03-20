## Pré-requis

- git
- CouchDB
- couchapp
- Configuration d'un alias à localhost dans le fichier `/etc/hosts`

## HTTP : Un protocole générique

L'architecture REST (transfert d'états de représentations) avec ses opérations de création, lecture, mise à jour et suppression est particulièrement adaptée à la gestion de données. Aussi, certaines bases de données dites "NoSQL" (on devrait plutôt dire "post-relationnelles"), l'ont adoptée pour la conception de leur API. C'est le cas de CouchDB, projet de la Fondation Apache. 

1. Cherchez dans le catalogue des extensions de Firefox celle qui s'appelle "RESTClient". Installez la.
Elle vous permettra de simuler ce que ferait une application consommatrice d'un service REST.
Faites une requête de lecture sur le point d'entrée (*endpoint*) de l'API de CouchDB : `http://127.0.0.1:5984/`.
Repérez les différentes parties de la réponse et leur présentation dans RESTClient.

2. Nous voulons créer la base de données "MI6". Quelle doit être la forme de l'URI donnée en paramètre de `PUT` ? Faites le.

3. Dans cette base de données, nous voulons créer la fiche de l'agent "007". Sa fiche doit être en [JSON](http://en.wikipedia.org/wiki/JSON#Data_types.2C_syntax_and_example). Son nom est "Bond". Observez la réponse. Qu'est-ce qu'un `Etag` ? Notez le dans une coin.

4. Demandez deux fois de suite la fiche de cet agent. L'`Etag` est-il modifié ? Quel indice vous montre que la requête est sûre ? Cherchez dans le cours comment utiliser le cache et faites en l'expérience. 

4. Une source bien informée nous indique que son nom est "James Bond". Mettez à jour la donnée. Que se passe-t-il ? De quoi cela vous protège ? 

5. Cherchez dans le cours comment indiquer dans la requête la révision sur laquelle vous vous êtes basé. Recommencez la mise à jour.

6. Vous voulez maintenant créer la fiche de "Eve Moneypenny" mais cette fois-ci avec `POST`. Vérifiez dans le cours en quoi la forme de l'URI avec `POST` est différente de celle avec `PUT`. Créez la. Quelle information manque-t-il au système ? Recommencez en conséquence. Observez la réponse. Comment a été déterminée son URI ? Notez dans un coin son URI et son `Etag`.

7. Envoyez une seconde fois la même requête. Quelle est l'URI ? Qu'en déduisez-vous sur les propriétés par défaut de `POST` et de `PUT` respectivement ? Comment vous l'expliquez-vous ?

8. Sans changer l'URI, que peut-on modifier pour que `POST` gagne cette propriété ? Testez le. Notez bien qu'ici cette propriété résulte d'un choix : elle n'est pas garantie par la spécification du protocole HTTP.

9. En vous basant sur l'URI et l'`Etag` notés plus haut, supprimez la fiche de la première "Eve Moneypenny".

10. Envoyez une seconde fois la même requête. A-t-on supprimé une autre fiche ? Qu'en déduisez-vous sur les propriétés de `DELETE` ?

## Un protocole générique... pour faire du sur-mesure !

Au fur et à mesure des séances, vous développerez "Cuicui", un Twitter français pour les intranets.
Pour cette première séance, c'est nous qui avons développé deux fonctionnalités de l'API pour vous.

Installez les en tapant dans un terminal : 
```shell
cd Desktop
git clone --branch TP1 https://github.com/benel/TP-CouchDB.git
cd TP-CouchDB
couchapp push
```

Cette dernière commande a créé la base de données "cuicui" et à l'intérieur l'application "app".
Par conséquent le point d'entrée (*endpoint*) de votre API sur mesure est : `http://127.0.0.1:5984/cuicui/_design/app/_rewrite/`. Vous trouvez ça long, inesthétique et compliqué ? Nous aussi.
C'est pourquoi nous vous avons configuré un serveur virtuel dont le point d'entrée est `http://cuicui.local:5984/`.

1. Créez un gazouillis (*tweet*). L'objet doit avoir un attribut `text` et un attribut `user`.

2. Faites une requête de lecture sur cet objet. Quelles sont les deux différences par rapport au fonctionnement normal ?

3. Comment appelle-t-on ce mécanisme du protocole HTTP permettant de choisir entre différentes représentations pour la même URI ? En vous basant sur le cours précisez que vous voulez avoir du JSON.

4. Demandez un format que vous connaissez et observez le résultat.

5. En une seule requête, demandez du `text/html` ou à défaut de l'`application/atom+xml`.