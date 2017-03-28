# HTTP : Un protocole générique

L'architecture REST (transfert d'états de représentations) avec ses opérations de création, lecture, mise à jour et suppression est particulièrement adaptée à la gestion de données. Aussi, certaines bases de données dites "NoSQL" (on devrait plutôt dire "post-relationnelles"), l'ont adoptée pour la conception de leur API. C'est le cas de CouchDB, projet de la Fondation Apache. 

1. Cherchez dans le catalogue des extensions de Firefox celle qui s'appelle "RESTClient". Installez la.
Elle vous permettra de simuler ce que ferait une application consommatrice d'un service REST.
Faites une requête de lecture sur le point d'entrée (*endpoint*) de l'API de CouchDB : `http://127.0.0.1:5984/`.
Repérez les différentes parties de la réponse et leur présentation dans RESTClient.

2. Nous voulons créer la base de données "MI6". Quelle doit être la forme de l'URI donnée en paramètre de `PUT` ? Faites le.

3. Dans cette base de données, nous voulons créer la fiche de l'agent "007". Sa fiche doit être en [JSON](http://en.wikipedia.org/wiki/JSON#Data_types.2C_syntax_and_example). Son nom est "Bond". Observez la réponse. Qu'est-ce qu'un `Etag` ? Notez le dans une coin.

4. Demandez deux fois de suite la fiche de cet agent. L'Etag est-il modifié ? Quel indice vous montre que la requête est sûre ? Cherchez dans le cours comment utiliser le cache et faites en l'expérience. 

4. Une source bien informée nous indique que son nom est "James Bond". Mettez à jour la donnée. Que se passe-t-il ? De quoi cela vous protège ? 

5. Cherchez dans le cours comment indiquer dans la requête la révision sur laquelle vous vous êtes basé. Recommencez la mise à jour.

6. Vous voulez maintenant créer la fiche de "Eve Moneypenny" mais cette fois-ci avec `POST`. Vérifiez dans le cours en quoi la forme de l'URI avec `POST` est différente de celle avec `PUT`. Créez la. Quelle information manque-t-il au système ? Recommencez en conséquence. Observez la réponse. Comment a été déterminée son URI ? Notez dans un coin son URI et son `Etag`.

7. Envoyez une seconde fois la même requête. Quelle est l'URI ? Qu'en déduisez-vous sur les propriétés par défaut de POST et de PUT respectivement ? Comment vous l'expliquez-vous ?

8. Sans changer l'URI, que peut-on modifier pour que `POST` gagne cette propriété ? Testez le. Notez bien qu'ici cette propriété résulte d'un choix : elle n'est pas garantie par la spécification du protocole HTTP.

9. En vous basant sur l'URI et l'Etag notés plus haut, supprimez la fiche de la première "Eve Moneypenny".

10. Envoyez une seconde fois la même requête. A-t-on supprimé une autre fiche ? Qu'en déduisez-vous sur les propriétés de `DELETE` ?

# Un protocole générique pour faire du sur-mesure

4. Selon les métadonnées, de quel type est le résultat obtenu à la suite d'une requête de lecture ? Quelles en sont les conséquences bonnes ou mauvaises dans le RESTClient et dans un navigateur ? Demandez expressément du JSON. Quelle est la différence ? Demandez du XML. Qu'obtenez-vous ? Demandez maintenant "du XML ou à défaut du JSON". Qu'obtenez-vous ? Comment s'appelle ce mécanisme de HTTP géré par CouchDB ? Ce mécanisme prend tout son sens quand on ajoute quelques lignes de code : testez les représentations en HTML, en JSON et en Freemind de `http://argos2.hypertopic.org/viewpoint/a76306e4f17ed4f79e7e481eb9a1bd06`. En quoi la notion de ressource remet-elle en question l'architecture trois-tiers ?

5. Supprimez votre carte de visite de la base. Que se passe-t-il et à quoi cela sert-il ? 
Comment faire sachant que DELETE ne peut pas avoir de contenu ? 
Une fois que vous avez réussi à supprimer la carte, envoyez à nouveau la même requête. Peut-on dire que le DELETE est "idempotent" ?