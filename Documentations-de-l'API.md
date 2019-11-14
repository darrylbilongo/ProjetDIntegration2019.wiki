# Outils utilisés
Une API a été mise en place, fonctionnant autant pour l'application mobile que pour l'application web. Ici vous trouverez un brève description de chacune des fonctionnalités offertes par cet API.
Vue que nos applications fonctionnent en React et React-Native, il nous parut avantageux d'utiliser _NodeJs_, _Express_ avec _MongoDb_ pour notre base de données. La possibilité de faire de l'Orienté-Objet dans la base de données, grâce à des services tels que _Mongoose_ est l'une des raisons qui nous a poussé à faire ce choix.
Pour l'instant, notre api renvoit des données sous forme JSON. 

#  Fonctionnement de l'api
Notre api est actuellement en cours de developpement. Il ecoute sur le port 5000 à l'url du site de [easygame](http://easygame.funndeh.com).


**Avis aux disclaimers:**
Il est vrai qu'il n'est pas conseillé de laisser écouter l'api sur un port spécifique. Pour l'instant nous n'avons pas de solutions alternatives. Comme dit précédemment, notre api est en cours de développement. Donc vous allez devoir vous contenter de ceci.

Si on revient sur ce qui a été dit avant, pour appeler notre api il faudra utiliser la syntaxe suivante: 
```bash
http:easygame.funndeh.com:5000/api/ + REQUEST 
```
avec REQUEST la requête qu'on désire.

## Requête possibles
### login
il est possible de se logger à l'application avec une requête de type POST avec un comme une donnée en paramètre ayant pour pour format:
```javascript
{
   email: mailUtilisateur,
   motDePasse: passwordUtilisateur
}
```
Evidemment, l'url de notre api dans ce cas sera:
```bash
http:easygame.funndeh.com:5000/api/users/login
```