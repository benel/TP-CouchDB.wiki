Le patron de conception Map/Reduce, en décomposant un traitement synthétique en petits traitements faciles à mettre en cache, est particulièrement adapté à la gestion de données modifiées au fil de l'eau par un grand nombre de clients.

Le sujet du TP sera la gestion de l'historique des départs à l'étranger, dans le but d'aider les étudiants à choisir les universités et les modules les plus adaptés à leur parcours pédagogique.

1. Consultez (sans les modifier !) les [choix](http://couchdb.test.hypertopic.org/_utils/fauxton/#/database/abroad/_all_docs) de vos camarades. Consultez la structure en JSON de chaque "learning agreement" et notez sur papier ce qui pourrait être leur modèle générique (leur "schéma" s'ils en avaient un).

2. Que devrait-on compter pour aider les étudiants à choisir une université ? Créez une "vue temporaire" qui corresponde à cela. Dans la fonction *map* chaque appel de `emit`, émet une clef et une valeur associée. Ajoutez les quelques lignes en JavaScript nécessaires pour émettre les bonnes clefs (et éventuellement les bonnes valeurs). Dans le cas où vous avez des tableaux, vous pouvez faire une boucle avec `for each ... in`.

3. Quand la fonction *map* vous convient, utilisez pour la fonction *reduce* la fonction prédéfinie (`_sum`, `_count`, ou `_stats`) qui vous semble convenir. Testez le résultat et enregistrez votre vue (dans un "design document" à votre nom).

4. De même, créez une vue pour le choix des modules dans une université. Attention la vue doit être générique, c'est au moment de l'appel de la vue que vous choisirez l'université.  

5. Testez l'appel de la vue par université avec une adresse du type : `http://couchdb.test.hypertopic.org/abroad/_design/VOTRENOM/_view/VOTREVUE?group=true&startkey=["UNEUNIVERSITÉ"]&endkey=["UNEUNIVERSITÉ",{}]`