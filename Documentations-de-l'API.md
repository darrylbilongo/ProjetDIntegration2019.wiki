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
avec **_REQUEST_** la requête qu'on désire.

## Requête possibles
### users
Il est possible de lister tous les utilisateurs existants dans la base de données grâce à l'url avec une requête de type GET
```bash
http:easygame.funndeh.com:5000/api/users
```

### login
il est possible de se logger à l'application avec une requête de type POST avec un comme une donnée en paramètre ayant pour pour format:
```javascript
{
   email: userMail,
   motDePasse: userPassword
}
```
Evidemment, l'url de notre api dans ce cas sera:
```bash
http:easygame.funndeh.com:5000/api/users/login
```

### register
Pour enregister un utilisateur dans la base de données, nous avons besoin d'une requête de type POST avec comme paramètre des données de cette forme:
```javascript
{
   nomUtilisateur : userNomUtilisateur,
   nom : userNom,
   prenom : userPrenom,
   email : userEmail,
   motDePasse : userMotDePasse,
   dateNaissance : userDateNaissance,
   estSupprime : false,
   totem : usertotem,
   fonction : 'animateur'
}
```
Comme vous pouvez constater, dans nos applications uniquement les animateurs ont droit à la création du compte par eux-même par l'application.

### :id
Chaque utilisateur est caractérisé par un id qui lui est propre et qui est générée de manière automatique. Une api a été mise an place pour les requêtes consistant à avoir les données de l'utilisateur ne connaissant que son id.
Ainsi une requête de type POST avec pour données, l'id de l'utilisateur est possible par la syntaxe:
```bash
http:easygame.funndeh.com:5000/api/users/userId
```

