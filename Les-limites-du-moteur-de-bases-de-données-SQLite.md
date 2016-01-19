## À l'attention des développeurs

Suite à l’installation du serveur de base de donnée nous avons étudié SQLite et nous vous expliquons les limites de ce moteur de base de donnée relationnelle. Comme SQLite est entièrement libre il existe plusieurs défauts comme le fait de ne pas pouvoir modifier une table existante. Il faut alors supprimer la table et en créer une nouvelle avec la nouvelle structure. De la même manière,  GRANT et REVOKE ne sont pas disponibles. Il existe quelques autres fonctions absentes de cette base: COUNT ,  DISTINCT,  CHECK,  FOREIGN KEY,  VIEW. SQLite est donc réserver aux sites à faible puissance.
De plus SQLite est disponible qu'en local, alors que nous voulons héberger la base de donnée sur un serveur.

source: http://www.journaldunet.com/developpeur/tutoriel/sql/050127-sqlite-limites.shtml

Auteurs: Valentin & Thomas