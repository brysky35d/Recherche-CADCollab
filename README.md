# Recherche dans un signet (widget 3DDashboard)

Widget 3DEXPERIENCE à ouvrir avec **Run Your App** : il lit un signet du Bookmark Editor et tous ses sous-dossiers, permet de chercher sur n'importe quel texte (nom, titre, révision, description, chemin) et ouvre le signet trouvé dans le Bookmark Editor.

- **Lecture seule :** uniquement des requêtes GET vers 3DSpace, avec la session de l'utilisateur.
- **Aucune sauvegarde :** la liste lue reste en mémoire et disparaît à la fermeture.
- **Aucun serveur :** une seule page HTML statique.

## Utilisation

1. Dans 3DDashboard, ajouter le widget **Run Your App** avec l'adresse de `index.html` (GitHub Pages de ce dépôt).
2. Dans les préférences du widget, renseigner :
   - **ID du signet racine** : l'`objectId` du signet (visible dans le lien « Copier le lien » du Bookmark Editor) ;
   - **Adresse du 3DDashboard** : par exemple `https://serveur/3ddashboard` ;
   - **Contexte de sécurité** : facultatif, `Rôle.Organisation.Collabspace` (sinon récupéré automatiquement).
3. Recharger le widget.

Ouverte hors de 3DDashboard, la page fonctionne en **mode démo** avec une arborescence fictive.

En cas de problème, le lien **Diagnostic** en bas du widget affiche le journal et la réponse brute du signet racine.
