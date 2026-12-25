# ANDRO STUDIO — amélioration de l'éditeur (première passe)

Cette passe ajoute deux points d'extension à `IDEEditor` dans le module `editor/impl` :

- `insertTextAtCursor(value)` : insertion de texte au curseur via le tampon Sora existant.
- `insertPairedToken(open, close)` : insertion d'une paire de caractères (parenthèses, accolades, crochets) avec le curseur replacé entre les deux.

Ces fonctions sont prévues pour être reliées à une barre d'outils d'insertion rapide ou à des raccourcis dans une étape suivante. Elles ne modifient pas le logo ni l'identité visuelle.

## Vérifications

- Modification limitée au composant `IDEEditor`.
- Le tampon de texte existant est utilisé pour conserver le pipeline normal des événements d'édition.
- La compilation Android n'a pas été exécutée dans cet environnement : elle doit être vérifiée sur une machine disposant du SDK Android, du JDK et des dépendances Gradle du projet.

## Prochaine étape technique

Relier ces méthodes à une barre d'outils contextuelle ( `{}`, `()`, `[]`, `;`, `"`, `=` ) et ajouter des tests instrumentés pour vérifier le déplacement du curseur et l'insertion dans un document multi-ligne.
