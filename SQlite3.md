Quelques notes concernant SQlite3.

## Ajouter une contrainte après création

SQLite ne supporte pas la variante `ADD CONSTRAINT` de la commande `ALTER TABLE` ([sqlite.org: SQL Features That SQLite Does Not Implement](http://www.sqlite.org/omitted.html)). Avec sqlite 3.6.1, pour ajouter une contrainte il faut le faire avec `CREATE TABLE`:

```sqlite
CREATE TABLE child ( 
    id           INTEGER PRIMARY KEY, 
    parent_id    INTEGER, 
    description  TEXT,
    FOREIGN KEY (parent_id) REFERENCES parent(id)
);
```

