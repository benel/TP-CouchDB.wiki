Le patron de conception Map/Reduce, en décomposant un traitement synthétique en petits traitements faciles à mettre en cache, est particulièrement adapté à la gestion de données modifiées au fil de l'eau par un grand nombre de clients.

Le sujet du TP sera la gestion de l'historique des départs à l'étranger, dans le but d'aider les étudiants à choisir les universités et les modules les plus adaptés à leur parcours pédagogique.

Vues Map/Reduce
---------------

1. À partir de l'[interface utilisateur de CouchDB](http://127.0.0.1:5984/_utils/), synchronisez la base `http://couchdb.test.hypertopic.org/abroad` pour en faire une copie locale de même nom.

2. Dans la base `abroad`, consultez les choix de vos camarades. Analysez la structure en JSON de chaque "learning agreement" et notez sur papier ce qui pourrait être leur modèle générique (leur "schéma" s'ils en avaient un).

3. Que devrait-on compter pour aider les étudiants à choisir une université ? Créez une "vue temporaire" qui corresponde à cela. Dans la fonction *map* chaque appel de `emit`, émet une clef et une valeur associée. Ajoutez les quelques lignes en JavaScript nécessaires pour émettre les bonnes clefs (et éventuellement les bonnes valeurs). Dans le cas où vous avez des tableaux, vous pouvez faire une boucle avec `for each ... in`.

4. Quand la fonction *map* vous convient, utilisez pour la fonction *reduce* la fonction prédéfinie (`_sum`, `_count`, ou `_stats`) qui vous semble convenir. Testez le résultat et enregistrez votre vue en tant que `choose_university`. 

4. Que se passe-t-il quand on choisit un `group_level` de 1. À quoi pourrait servir cette liste ?

5. De même, créez une vue pour le choix des modules dans une université. Attention la vue doit être générique, c'est au moment de l'appel de la vue que vous choisirez l'université. Enregistrez votre vue en tant que `choose_course`. 

6. Dans la [nouvelle interface](http://127.0.0.1:5984/_utils/fauxton/), testez l'appel de la vue (`query options`) en jouant sur les bornes inférieures et supérieures afin de n'obtenir que les résultats concernant une université donnée.

Listes en HTML
--------------

1. Récupérez le code permettant de gérer les départs à l'étranger :

        couchapp clone http://127.0.0.1:5984/abroad/_design/student

2. Éditez le fichier .couchapprc avec le contenu qui suit :

```json
{
  "env": {
    "default": {
       "db":"http://127.0.0.1:5984/abroad"
    }
  }
}
```

2. Vous pouvez désormais modifier le code puis le tester avec : 

        couchapp push --browse 

3. En partant du fichier `rewrites.json`, localisez la liste des universités et analysez le code. Modifiez votre vue en conséquence pour que la liste fonctionne (y compris quand il n'y a aucune sélection).

4. De la même manière, localisez la liste des cours. Modifiez votre vue en conséquence pour que la liste fonctionne (y compris en conservant le premier intitulé lors de la réduction).