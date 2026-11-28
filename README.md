# Pixel Art — déploiement Render

## Déploiement
1. Place le contenu de ce dossier dans un dépôt GitHub.
2. Dans Render, choisis **New + → Blueprint** et sélectionne le dépôt (ou crée un Web Service Node).
3. Render détecte `render.yaml`. Le service démarre avec `npm start`.
4. Ouvre l'URL Render fournie : la page `index.html` est servie à la racine.

## Sauvegardes
- Le coloriage actif est sauvegardé automatiquement dans IndexedDB, avec un aperçu.
- L'onglet **Mes sauvegardes** permet de reprendre la sauvegarde automatique et de gérer des copies (renommer/supprimer).
- Les sauvegardes sont stockées dans le navigateur et sur l'appareil utilisé. Elles ne sont pas synchronisées entre appareils et ne sont pas partagées entre navigateurs.
- Pour une sauvegarde cloud entre plusieurs appareils, il faudra ajouter une authentification et une base de données distante. Le stockage local du navigateur évite de dépendre d'un disque Render persistant payant.

Les exports JSON/PNG restent disponibles.
