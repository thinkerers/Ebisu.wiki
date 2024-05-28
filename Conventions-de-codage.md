## [Mots clés RFC 2119](https://www.ietf.org/rfc/rfc2119.txt)

* “DOIT” / “NE DOIT PAS” / “REQUIS” / “DOIT” / “NE DOIT PAS” : Pas d'exception.
* “DEVRAIT” / “NE DEVRAIT PAS” / “RECOMMANDÉ” : Il peut y'avoir des exceptions dans certains cas.
* “PEUT” / “OPTIONNEL” : Purement laissé à l'appréciation du codeur.

## [PSR-1](https://www.php-fig.org/psr/psr-1/)

* Les fichiers **DOIVENT** utiliser uniquement les balises `<?php` et `<?=`
* Les fichiers PHP **DOIVENT** uniquement utiliser le format `UTF-8` sans `BOM`
* Les fichiers **DEVRAIENT** _soit_ déclarer les symbols (classes, fonctions, constantes, etc.) _ou_ causer des effets secondaires (p.e. générer une output, changer les paramètres .ini, etc.) mais ne DEVRAIT PAS faire les deux. Par effets secondaire on entend l'exécution de logique pas directement liée a la déclaration de classes, fonctions, constantes, simplement par le fait d'inclure le fichier.
* Les namespaces et classes **DOIVENT** suivre les normes pour l'autoloading PSR-0,PSR-4 : chaque class doit être dans un fichier séparé, et dans un namespace d'au moins un niveau (nom vendeur de premier niveau). Exemple: 

```php
<?php
// PHP 5.3 and later:
namespace Vendor\Model;

class Foo
{
}
```

* Les noms de classes **DOIVENT** être déclarées en `StudlyCaps` (aussi appelé `PascalCase`)
* Les constantes de classe **DOIVENT** être déclarées en majuscule avec un séparateur underscore (`_`)

Exemple:

```php
<?php
namespace Vendor\Model;

class Foo
{
    const VERSION = '1.0';
    const DATE_APPROVED = '2012-06-01';
}
```

* Les noms de méthode **DOIVENT** être déclarées en `camelCase()`

## [PSR-12](https://www.php-fig.org/psr/psr-12/)

* Tout les fichiers PHP **DOIVENT** utiliser le caractère UNIX LF (linefeed) en fin de fichier
* 

## Généralités

* Chaque fichier a un rôle et un seul à la fois.
* Les fichiers sont conçus pour fonctionner indépendamment les uns des autres.
* Utiliser des commentaires [PHPdoc](https://www.phpdoc.org/) au-dessus des méthodes et classes publiques.
* Les variables et les noms des fonctions sont en anglais et peuvent être compris par tous.
* Respecter les normes de formatage [PSR-12](https://www.php-fig.org/psr/psr-12/) pour le PHP
* Utiliser les conventions de google pour l'HTML/CSS: https://google.github.io/styleguide/htmlcssguide.html
* .. et le JS: https://google.github.io/styleguide/jsguide.html

* [Utiliser le terme statement](https://openclassrooms.com/fr/courses/4670706-adoptez-une-architecture-mvc-en-php/7847735-isolez-laffichage-du-traitement-php#/id/video_Player_1) pour récupérer le résultat d'une requête SQL
* Utiliser [require au lieu de include](https://openclassrooms.com/fr/courses/4670706-adoptez-une-architecture-mvc-en-php/7847735-isolez-laffichage-du-traitement-php#/id/r-7847704) pour les fichiers absolument nécessaires au bon fonctionnement de la page
* [Omettre la balise fermante php](https://openclassrooms.com/fr/courses/4670706-adoptez-une-architecture-mvc-en-php/7847877-soignez-la-cosmetique-du-code#/id/r-7847817) dans les pages qui ne contiennent que du PHP ([psr-12](https://www.php-fig.org/psr/psr-12/#22-files))

## Sources

* https://www.php-fig.org/psr/psr-1/
* https://openclassrooms.com/fr/courses/4670706-adoptez-une-architecture-mvc-en-php