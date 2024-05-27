Adminer permet de travailler avec sqlite3. C'est un simple fichier php facile a installer.

Avantage de sqlite: contenu dans un seul fichier, donc pratique pour collaborer sur GitHub. A noter que les bases de données sqlite3 ne peuvent pas être encryptées (pas facilement en tout cas), donc se sert ici de sqlite dans un premier temps uniquement, pour faciliter le dev.

Une fois que vous avez sync tout les fichiers du repo sur votre machine, suivez les étapes pour pouvoir utiliser adminer:


## 1. Ajouter l'extension SQLite3 au serveur PHP de Laragon

![image](https://github.com/thinkerers/Ebisu/assets/34781168/4b42a3f9-386d-48cf-8344-54a3e6d2f2ed)

![image](https://github.com/thinkerers/Ebisu/assets/34781168/1eba97ee-f552-4cb5-9021-0f9be64ffa6c)

## 2. Accéder à adminer

Avec le serveur PHP lancé, aller sur http://localhost/ebisu/adminer/sqlite.php?sqlite=&username=&db=ebisu.sqlite

Le mot de passe est "root", il n'y a pas de username.

![image](https://github.com/thinkerers/Ebisu/assets/34781168/e0d35ad4-2d99-4d25-ba68-25232da1f3af)

## 3. Se connecter à la base de données de ebisu

Dans l'input DB, écrire "ebisu.sqlite" (le fichier qui contient la bd de ebisu), puis cliquer sur le bouton Use.


![image](https://github.com/thinkerers/Ebisu/assets/34781168/5381e5e1-33ea-44da-bac1-f340bda41868)

On arrive sur cette page:

![image](https://github.com/thinkerers/Ebisu/assets/34781168/0538223c-497e-4889-bec8-22e9f86ad62a)
