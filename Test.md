## Test

Pour tester l'application, 2 possibilités s'offrent à vous :

### Utilisation du fichier *NomsPrenoms.csv* fournit dans le dossier *samples* :  
Dans un terminal, se positionner à la racine du projet, puis lancer ces commandes : 
```
$ cd ./bindist/bin 
$ app -i samples/NomsPrenoms.csv
```
Si la commande réussie, vous devez voir apparaître les lignes suivantes : 
*Hello AUBRY RODOLPHE !*  
*Hello CALLEY NICOLAS !*  
*Hello CANTE BENOIT !*  
*Hello CLADT LAURENE !*  
...

### Création de son propre fichier *.csv* :  
Commencer par créer votre fichier *.csv*, formaté de cette façon :  
```
nom1;prénom1
nom2;prénom2
nom3;prénom3  
```
Puis mettre ce fichier dans le dossier *samples* situé à la racine du projet.  
Enfin, suivre la démarche précédente en remplaçant le nom du fichier *.csv*.

### Les cas d'erreurs, messages retournés : 
* Problème de formatage du fichier *.csv* :  *Erreur de lecture dans le fichier CSV*
* Problème dans la commande lancée *app -i nomDuFichierCSV.csv* : *Erreur dans la ligne de commande*