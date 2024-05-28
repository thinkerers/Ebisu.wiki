## Problèmes de validation et d'assainissement des entrées

* Injection SQL : empêcher l'exécution de code SQL malveillant dans la base de données.
* Cross-Site Scripting (XSS) : arrêter l'injection de scripts malveillants dans les pages Web vues par d'autres utilisateurs.
* Falsification de requête intersites (CSRF) : protection contre les actions non autorisées effectuées au nom d'un utilisateur authentifié.
* Injection de commandes : empêche l'exécution de commandes du système d'exploitation en injectant du code malveillant.
* Injection de code : Bloquer l'exécution de code arbitraire dans l'application.
* Inclusion de fichiers : empêcher l'inclusion de fichiers distants contenant du code malveillant.
* Traversal de répertoire/Traversal de chemin : empêcher les attaquants d'accéder à des fichiers et répertoires non autorisés en dehors de la racine Web.
* Inclusion de fichier distant (RFI) : protection contre l'inclusion de fichiers distants contenant du code malveillant.
* Inclusion de fichier local (LFI) : empêche l'inclusion de fichiers locaux pouvant entraîner un accès non autorisé.

## Problèmes de session et d'authentification :

* Détournement de session : empêcher les attaquants de prendre le contrôle de la session d'un utilisateur.
* Fixation de session : protection contre l'attaquant définissant l'ID de session d'un utilisateur sur une valeur que l'attaquant connaît.
* Authentification non sécurisée : assurer un stockage correct des mots de passe, éviter les politiques de mots de passe faibles et mettre en œuvre des mécanismes d'authentification sécurisés.
* Authentification brisée : empêcher les contournements des mécanismes d'authentification.
* Attaques par force brute : Empêcher les tentatives de connexion répétées pour deviner les mots de passe.

## Autres problèmes de sécurité :

* Références d'objet direct non sécurisées (IDOR) : empêcher l'accès non autorisé à des données ou des fonctionnalités sensibles en manipulant des références d'objet.
* Erreurs de configuration de sécurité : évitez les paramètres de serveur mal configurés, les services inutiles, les comptes/mots de passe par défaut et les logiciels obsolètes.
* Exposition de données sensibles : protection des données sensibles telles que les mots de passe, les numéros de carte de crédit et les informations personnelles.
* Journalisation et surveillance insuffisantes : Assurer une journalisation appropriée des événements et une surveillance des activités suspectes.
* Désérialisation non sécurisée : empêcher l'exécution de code arbitraire lors de la désérialisation de données non fiables.
* Clickjacking : empêcher les attaquants d'inciter les utilisateurs à cliquer sur des éléments masqués d'un site Web.
* Falsification de cookies : protection contre la modification des valeurs des cookies pour obtenir un accès ou des informations non autorisés.
* Redirections et transferts non validés : empêcher les attaquants de rediriger les utilisateurs vers des sites Web malveillants.
* Falsification de requête côté serveur (SSRF) : empêcher les attaques qui abusent des fonctionnalités du serveur pour accéder à des ressources internes ou à des systèmes externes.
* Points de terminaison d'API non sécurisés : assurer une authentification, une autorisation, une validation des entrées et une limitation de débit appropriées pour les points de terminaison d'API.
* Fonctions AJAX : assurer une validation correcte des entrées, un codage de sortie et des contrôles de sécurité pour les fonctions AJAX.
* Vulnérabilités Zero-Day : se tenir au courant des correctifs de sécurité et des meilleures pratiques pour se protéger contre les vulnérabilités nouvellement découvertes.
* Vulnérabilités d'attribution de masse : empêcher l'attribution de valeurs non autorisées aux propriétés de l'objet.