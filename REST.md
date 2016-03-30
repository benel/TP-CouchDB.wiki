L'architecture REST (transfert d'états de représentations) avec ses opérations de création, lecture, mise à jour et suppression est particulièrement adaptée à la gestion de données. Aussi, certaines bases de données dites "NoSQL" (on devrait plutôt dire "post-relationnelles"), l'ont adoptée pour la conception de leur API. C'est le cas de CouchDB, projet de la Fondation Apache. 

1. Cherchez dans le catalogue des extensions de Firefox celle qui s'appelle "RESTClient". Installez la.
Elle vous permettra de simuler ce que ferait une application consommatrice d'un service REST.

2. Concevez et saisissez dans un éditeur *votre* carte de visite en [JSON](http://en.wikipedia.org/wiki/JSON#Data_types.2C_syntax_and_example). 

3. Avec le client REST, déposez votre carte de visite dans la base située à l'adresse `http://couchdb.test.hypertopic.org/address_book/`. 
Quelle est la réponse ?
Aurait-on pu le faire avec une autre méthode ? Quelle est la différence.

3. Faites une requête de lecture deux fois de suite. Quel indice vous montre que la requête est sûre ?
Expérimentez l'utilisation du cache. 

3. Modifiez le contenu et faites une mise à jour dans la base. Que se passe-t-il et à quoi cela sert-il ? 
Faites une lecture avant la mise à jour. Pourquoi cela règle-t-il le problème ?
Envoyez la même requête à nouveau. Peut-on quand même dire que le PUT est "idempotent" ?

4. Selon les métadonnées, de quel type est le résultat obtenu à la suite d'une requête de lecture ? Quelles en sont les conséquences bonnes ou mauvaises dans le RESTClient et dans un navigateur ? Demandez expressément du JSON. Quelle est la différence ? Demandez du XML. Qu'obtenez-vous ? Demandez maintenant "du XML ou à défaut du JSON". Qu'obtenez-vous ? Comment s'appelle ce mécanisme de HTTP géré par CouchDB ? Ce mécanisme prend tout son sens quand on ajoute quelques lignes de code : testez les représentations en HTML, en JSON et en Freemind de `http://argos2.hypertopic.org/viewpoint/a76306e4f17ed4f79e7e481eb9a1bd06`. En quoi la notion de ressource remet-elle en question l'architecture trois-tiers ?

5. Supprimez votre carte de visite de la base. Que se passe-t-il et à quoi cela sert-il ? 
Comment faire sachant que DELETE ne peut pas avoir de contenu ? 
Une fois que vous avez réussi à supprimer la carte, envoyez à nouveau la même requête. Peut-on dire que le DELETE est "idempotent" ?