# 1. CouchDB

Apache CouchDB est une base de données NoSQL orientée documents, conçue pour stocker et manipuler de grandes quantités de données de manière distribuée.

Contrairement aux bases relationnelles (MySQL, PostgreSQL) :

- il n’y a pas de tables ni de jointures,
- les données sont stockées sous forme de documents JSON,
- le schéma est flexible (schema-less)

Le stockage se fait en JSON avec un accès via HTTP/REST par des requêtes basées sur MapReduce

### Lancement via Docker

Pour lancer CouchDB via Docker, il suffit de lancer la commande suivante : 
```bash
docker run -d --name couchdbdemo \
  -e COUCHDB_USER=gomez \
  -e COUCHDB_PASSWORD=remi \
  -p 5984:5984 \
  couchdb

```

## Initialisation d'une base
```bash
curl -X PUT http://gomez:remi@localhost:5984/films
```


### Ajouter un document
```bash
curl -X POST http://gomez:remi@localhost:5984/films \
-H "Content-Type: application/json" \
-d '{
  "title": "La Guerre des etoiles",
  "year": 1977,
  "genre": "Aventure"
}'
```

### ou plusieurs 
```bash
curl -X POST http://gomez:remi@localhost:5984/films/_bulk_docs \
  -H "Content-Type: application/json" \
  -d @catalogue_film.json
```

## Lecture

curl -X GET http://gomez:remi@localhost:5984/films/doc_id

# 2. MapReduce 

MapReduce est un modèle de programmation pour traiter de très grandes quantités de données en découpant le travail en petites tâches indépendantes.

On applique une opération à beaucoup de données puis on regroupe les résultats.

#### Map(k, v) renvoie (k', v')
- prend une donnée en entrée,
- produit des couples clé–valeur.

#### Reduce(k', [v']) revoie le résultat
- reçoit toutes les valeurs associées à une même clé,
- les agrège en un seul résultat.

### Utilités : 
- Parallélisme
- Scalabilité
- Tolérance aux pannes
- Simplicité

# 3. Quelques requetes MapReduce MongoDB 



### 1. Nombre total de film 
```js
var mapTotalFilms = function () {
  emit("total", 1);
};
var reduceTotalFilms = function (key, values) {
  return Array.sum(values);
};
```

### 2. Nombre de film par genre 
```js
var mapFilmsParGenre = function () {
  emit(this.genre, 1);
};
var reduceFilmsParGenre = function (key, values) {
  return Array.sum(values);
};
```

### 3. Nombre de films par réalisateur 
```js
var mapFilmsParRealisateur = function () {
  var nomRealisateur =
    this.director.first_name + " " + this.director.last_name;
  emit(nomRealisateur, 1);
};
var reduceFilmsParRealisateur = function (key, values) {
  return Array.sum(values);
};

```

### 9. Film ayant la note maximale la plus élevée
```js
var mapMaxNoteFilm = function () {
  if (this.grades && this.grades.length > 0) {
    emit(this.title, Math.max.apply(null, this.grades));
  }
};
var reduceMaxNoteFilm = function (key, values) {
  return Math.max.apply(null, values);
};
```
