Quelques notes concernant SQlite3.

## Ajouter une contrainte après création

SQLite ne supporte pas la variante `ADD CONSTRAINT` de la commande `ALTER TABLE` ([sqlite.org: SQL Features That SQLite Does Not Implement](http://www.sqlite.org/omitted.html)). Avec sqlite 3.6.1, pour ajouter une contrainte il faut le faire avec `CREATE TABLE`:

```sql
CREATE TABLE child ( 
    id           INTEGER PRIMARY KEY, 
    parent_id    INTEGER, 
    description  TEXT,
    FOREIGN KEY (parent_id) REFERENCES parent(id)
);
```
La [FAQ officielle](https://www.sqlite.org/faq.html#q11) de SQLite conseil de recréer une table et d'y copier les informations de l'ancienne s'il est nécessaire d'ajouter des contraintes. Il est possible de modifier le schema de la base de données pour accomplir le même résultat sans devoir créer de table, mais il faut prendre des précautions pour ne pas corrompre la base de donnée : https://stackoverflow.com/a/48016934
