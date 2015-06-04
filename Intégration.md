Avant de commencer
------------------

1. Vérifiez que `couchapp` est disponible en ligne de commande.

2. Récupérez le code permettant de gérer les départs à l'étranger :

        couchapp clone http://LOGIN:PASSWORD@couchdb.test.hypertopic.org/abroad/_design/student

3. Examinez le dossier correspondant créé sur votre disque dur : repérez d'abord les vues créées la dernière fois, puis l'endroit où on définit les paramètres avec lesquelles elles seront appelées (une fois que vous avez trouvé le fichier, étudiez le sous une [forme plus lisible](https://gist.github.com/benel/5361996)), enfin repérez la manière dont sont mises en forme les vues.

4. Éditez le fichier `_id` et remplacez `student` par votre nom.

5. Éditez le fichier `.couchapprc` avec le contenu qui suit en remplaçant LOGIN et PASSWORD par ceux qui vous ont été donnés :

    ```javascript
    {
      "env": {
        "default": {
           "db":"http://LOGIN:PASSWORD@couchdb.test.hypertopic.org/abroad"
        }
      }
    }
    ```

6. Publiez votre site :

        couchapp push

7. Visitez le à l'adresse http://couchdb.test.hypertopic.org/abroad/_design/VOTRENOM/_rewrite/?curriculum=MPL

8. Dans la configuration de CouchDB, définissez un serveur virtuel (`vhost`) pour `VOTRENOM.couchdb.test.hypertopic.org` avec redirection vers `/abroad/_design/VOTRENOM/_rewrite/`. Testez votre nouveau serveur virtuel.

Paramétrage à la volée d'une URL
--------------------------------

Pour l'instant, dans la première page, la carte indique l'UTT et l'UTC au lieu d'indiquer les universités d'accueil. 

1. Dans `templates/universities.html`, en vous inspirant de la manière dont est générée la liste des universités, générez une carte qui contienne un marqueur pour chaque université d'accueil.

2. Le code que vous venez de développer est-il exécuté du côté du client ou du côté du serveur ?

Envoi d'une requête Ajax
-------------------------

Pour l'instant, dans la page d'une université, la sélection de cours ne permet que d'afficher la convention d'étude au lieu de la créer dans la base de données.

1. Dans `templates/agreement.html`, remplacez la fenêtre de dialogue par une requête REST permettant de mettre à jour la convention d'étude dans la base de données. Vous utiliserez jQuery pour récupérer les données nécessaires [dans le formulaire](https://api.jquery.com/serializeArray/) et [envoyer la requête](http://api.jquery.com/jQuery.ajax/). 

2. Le code que vous venez de développer est-il exécuté du côté du client ou du côté du serveur ?

Mise à disposition d'une API
----------------------------

Pour faciliter l'intégration de votre service, offrez une représentation en JSON de vos ressources en plus de la représentation en HTML. Vous utiliserez la fonction [`provides`](http://couchdb.readthedocs.org/en/latest/query-server/javascript.html#provides) de CouchDB.