Le patron de conception Map/Reduce, en décomposant un traitement synthétique en petits traitements faciles à mettre en cache, est particulièrement adapté à la gestion de données modifiées au fil de l'eau par un grand nombre de clients.

## Pré-requis (si vous utilisez vos propres machines)

- CouchDB (doit tourner sur le port 5984).

## Préparation du TP

1. Ouvrez l'interface Web d'administration de CouchDB :
- http://192.168.99.100:5984/_utils (si vous êtes sous Windows Famille),
- http://127.0.0.1:5984/_utils (dans tous les autres cas).

2. Faites une réplication de la base de données distante `https://ca644497-bc40-4f8d-8125-bec7f71d8875-bluemix.cloudant.com/cuicui`, la nouvelle base de données s'appellera `cuicui`.

3. Listez les documents (en mode `table`). À quoi correspond le premier document ? Par la suite, ne vous intéressez qu'aux autres documents (les "gazouillis" de notre application). Repérez dans les résultats les noms et la structure des différents attributs, vous en aurez besoin pour la suite.

## Trier pour sélectionner

### par utilisateur

- Dans un nouveau design document nommé `app2`, créez une vue nommée `by_user` triant les tweets par auteur. Attention : inutile d'émettre une valeur. Vérifiez le résultat (en mode `metadata`).
- En utilisant les options de requête, faites une sélection sur un des utilisateurs. Observez également le résultat brut (et l'URI correspondante) de l'API. Comment s'appellent ces paramètres ?

[[TEST](http://127.0.0.1:5984/cuicui/_design/app2/_view/by_user?include_docs=true&start_key="tartempion"&end_key="tartempion") | [CORRECTION](https://github.com/benel/TP-CouchDB/commit/057f7dcf9595a4e39408e61b4cd698ecf24f8ce7)]

### par hashtag

- Dans votre design document, créez une vue nommée `by_hashtag` triant les tweets par hashtag. Attention : il peut y avoir plusieurs hashtags (il faut donc plusieurs émissions de clefs), et par ailleurs ils sont incorporés au texte du message.

[[TEST](http://127.0.0.1:5984/cuicui/_design/app2/_view/by_hashtag?include_docs=true&start_key="%23matin"&end_key="%23matin") | [CORRECTION](https://github.com/benel/TP-CouchDB/commit/d9715fb8f3dbc2bebcafba713ba9a5fb39b75668)]

## Trier pour collationner

- Modifiez la première vue (par utilisateur) pour prendre en compte les tweets *mentionnant* l'utilisateur.

[[TEST](http://127.0.0.1:5984/cuicui/_design/app2/_view/by_user?include_docs=true&start_key="@tartempion"&end_key="@tartempion") | [CORRECTION](https://github.com/benel/TP-CouchDB/commit/538922208f0f7901cb11ff60200d0deda54cf0d1)]

## Trier pour... trier

- Modifiez la première et la seconde vue pour trier les tweets par ordre chronologique. Quelle forme doit prendre la clef ? Vérifiez que le format utilisé pour la date est compatible avec un tri.

[[TEST](http://127.0.0.1:5984/cuicui/_design/app2/_view/by_user?include_docs=true&start_key=["@tartempion"]&end_key=["@tartempion",{}]) | [CORRECTION](https://github.com/benel/TP-CouchDB/commit/89f3903c0f0325eb4fe5c653f19f76296a43da9f)]

- Modifiez les options de la requête pour que l'ordre soit *antichronologique*.

[[TEST](http://127.0.0.1:5984/cuicui/_design/app2/_view/by_user?include_docs=true&start_key=["@tartempion",{}]&end_key=["@tartempion"]&descending=true)]