# Recherche dans un signet (widget 3DDashboard)

Widget 3DEXPERIENCE à ouvrir avec **Run Your App** : il lit un signet du Bookmark Editor et tous ses sous-dossiers, permet de chercher sur n'importe quel texte (nom, titre, révision, description, chemin) et ouvre le signet trouvé dans le Bookmark Editor.

- **Lecture seule :** uniquement des requêtes GET vers 3DSpace, avec la session de l'utilisateur.
- **Aucune sauvegarde :** la liste lue reste en mémoire et disparaît à la fermeture.
- **Aucun serveur :** une seule page HTML statique.

## Utilisation

Les réglages passent dans le lien du widget (Run Your App n'affiche que la préférence « URL du widget ») :

```
https://<adresse-de-la-page>/?signet=<objectId>&dashboard=<adresse du 3DDashboard encodée>&env=OnPremise
```

Le plus simple : ouvrir la page, cliquer sur **Réglage**, coller le lien du signet racine (Bookmark Editor : clic droit > Copier le lien). La page génère le lien complet à mettre dans Run Your App.

Paramètres possibles : `signet` (obligatoire), `dashboard` (obligatoire), `env` (défaut `OnPremise`), `ctx` (contexte de sécurité `Rôle.Organisation.Collabspace`, sinon automatique), `space` (adresse 3DSpace, sinon automatique).

Ouverte hors de 3DDashboard, la page fonctionne en **mode démo** avec une arborescence fictive.

En cas de problème, le lien **Diagnostic** en bas du widget affiche le journal et la réponse brute du signet racine.
