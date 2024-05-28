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

* Tout les fichiers PHP **DOIVENT** finir avec le caractère UNIX LF (linefeed) en dernière ligne de code
* Le tag `?>` DOIT être omis des fichiers contenant uniquement du PHP
* Les lignes de codes **DEVRAIENT** être de 80 à 120 caractères max
* Il ne **DOIT PAS** y avoir d'espaces blancs en fin de ligne
* Des lignes vides **PEUVENT** être ajoutées pour améliorer la lisibilité et pour rassembler les blocs de codes liés
* Le code **DOIT** utiliser 4 espaces par niveau d'indentation, et **NE DOIT PAS** utiliser de tabs
* Tout les mots clés et types PHP **DOIVENT** être en minuscule, et sous la forme raccourcie (par exemple `bool` au lieu de `boolean`, `int` au lieu de `integer`, etc.)


Les blocs de code dans l'entête d'un fichier PHP, si présent, DOIVENT être séparés par une ligne vide, et ne DOIVENT PAS contenir de lignes vide. Chaque bloc DOIVENT être dans l'ordre suivant (en omettant les blocs non requis):

* Premier tag d'ouverture `<?php` sur sa propre ligne ([sauf si le fichier est mixé](https://www.php-fig.org/psr/psr-12/#:~:text=the%20declaration%20MUST%20be%20on%20the%20first%20line%20of%20the%20file%20and%20include%20an%20opening%20PHP%20tag), alors on peut aussi ajouter une déclaration de type strict le cas échéant sur cette ligne)
* dockblock pour le fichier lui-même
* un ou plusieurs declare statement
* namespace du fichier
* un ou plusieurs `use` import statement pour les classes, fonctions, constantes. Ne DOIT JAMAIS commencer avec un `\` car l'import doit toujours être qualifié.
* reste du code

* Si un fichier mélange de l'HTML et du PHP, l'entête de PHP DOIT être en premier.

* Il ne FAUT PAS utiliser de namespaces composés avec une profondeur de plus de deux niveaux, exemple:

Autorisé :

```php
<?php

use Vendor\Package\SomeNamespace\{
    SubnamespaceOne\ClassA,
    SubnamespaceOne\ClassB,
    SubnamespaceTwo\ClassY,
    ClassZ,
};
```

Pas autorisé :

```php
<?php

use Vendor\Package\SomeNamespace\{
    SubnamespaceOne\AnotherNamespace\ClassA,
    SubnamespaceOne\ClassB,
    ClassZ,
};
```

* Les statements declare ne DOIVENT PAS contenir d'espaces et DOIVENT être exactement `declare(strict_types=1)` (avec un `;` de fin optionnel). On PEUT aussi l'écrire en bloc, de cette façon:

```php
declare(ticks=1) {
    // some code
}
```

Voir https://www.php-fig.org/psr/psr-12/#4-classes-properties-and-methods pour la suite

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