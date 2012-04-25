Avant de commencer
------------------

1. Téléchargez et installez [CouchApp](http://couchapp.org/page/installing) sur votre ordinateur personnel.

2. Récupérez le code permettant de gérer les départs à l'étranger :

        couchapp clone http://lo10.iriscouch.com/students_mobility/_design/student

3. Examinez le dossier correspondant créé sur votre disque dur, repérez les vues créées la dernière fois, l'endroit où on définit les paramètres avec lesquelles elles seront appelées ainsi que les mises en forme de ces vues.

4. Éditez le fichier `_id` et remplacez `student` par votre nom :

4. Éditez le fichier `.couchapprc` avec le contenu qui suit en remplaçant LOGIN et PASSWORD par ceux qui vous ont été donnés :

    ```javascript
    {
      "env": {
        "default": {
           "db":"http://LOGIN:PASSWORD@lo10.iriscouch.com/students_mobility"
        }
      }
    }
    ```

5. Publiez votre site :

        couchapp push

6. Visitez le à l'adresse http://lo10.iriscouch.com/students_mobility_final/_design/VOTRENOM/_rewrite/?curriculum=MPL

Mise à jour dynamique d'une carte
---------------------------------



Modification d'une convention de séjour
---------------------------------------



