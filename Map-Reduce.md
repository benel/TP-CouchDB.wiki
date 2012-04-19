Le patron de conception Map/Reduce, en décomposant un traitement synthétique en petits traitements faciles à mettre en cache, est particulièrement adapté à la gestion de données modifiées au fil de l'eau par un grand nombre de clients.

Le sujet du TP sera la gestion de l'historique des départs à l'étranger, dans le but d'aider les étudiants à choisir les universités et les modules les plus adaptés à leur parcours pédagogique.

1. Consultez (sans les modifier !) les [choix](http://lo10.iriscouch.com/_utils/database.html?students_mobility/_all_docs) de vos camarades. Consultez le source en JSON et notez sur papier la structure générique d'un "learning agreement".

2. Que devrait-on compter pour aider les étudiants à choisir une université ? Créez une "vue temporaire" qui corresponde à cela. La fonction *map* est en JavaScript, elle doit émettre une clef (ou plusieurs) associée à une valeur. 

3. Quand la fonction *map* vous convient, utilisez pour la fonction *reduce* la fonction prédéfinie (`_sum`, `_count`, ou `_stats`) qui vous semble convenir. Testez le résultat et enregistrez votre vue (dans un "design document" à votre nom).

4. De même, créez une vue pour le choix des modules dans une université. Attention la vue doit être générique, c'est au moment de l'appel de la vue que vous choisirez l'université.  

5. Testez l'appel de la vue par université avec une adresse du type : http://lo10.iriscouch.com/students_mobility/_design/VOTRENOM/VOTREVUE?startkey=["L'UNIVERSITÉ"]&endkey=["L'UNIVERSITÉ",{}]