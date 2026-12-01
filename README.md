# Recherche dans un signet (widget 3DDashboard)

Widget 3DEXPERIENCE à ouvrir avec **Run Your App**, avec deux modes de recherche :

- **Dans le signet :** lit un signet du Bookmark Editor et tous ses sous-dossiers, cherche sur n'importe quel texte (nom, titre, révision, description, chemin) et ouvre le signet trouvé.
- **Toute la base :** interroge le moteur de recherche 3DEXPERIENCE (3DSearch). Si l'objet trouvé est rangé dans le signet lu, le widget ouvre ce signet ; sinon il ouvre l'objet.

- **Lecture seule :** lecture des signets (GET) et requêtes de recherche, avec la session de l'utilisateur. Rien n'est créé ni modifié.
- **Aucune sauvegarde :** la liste lue reste en mémoire et disparaît à la fermeture.
- **Aucun serveur :** une seule page HTML statique.

## Utilisation

Les réglages passent dans le lien du widget (Run Your App n'affiche que la préférence « URL du widget ») :

```
https://<adresse-de-la-page>/?signet=<objectId>&dashboard=<adresse du 3DDashboard encodée>&env=OnPremise
```

Le plus simple : ouvrir la page, cliquer sur **Réglage**, coller le lien du signet racine (Bookmark Editor : clic droit > Copier le lien). La page génère le lien complet à mettre dans Run Your App.

Paramètres possibles : `dashboard` (obligatoire), `signet` (facultatif : sans lui, seule la recherche dans toute la base est disponible), `base=1` (ouvre directement en mode « Toute la base »), `search` (adresse 3DSearch, sinon automatique), `demo=1` (mode démo), `env` (défaut `OnPremise`), `ctx` (contexte de sécurité `Rôle.Organisation.Collabspace`, sinon automatique), `space` (adresse 3DSpace, sinon automatique).

Ouverte hors de 3DDashboard, la page fonctionne en **mode démo** avec une arborescence fictive.

En cas de problème, le lien **Diagnostic** en bas du widget affiche le journal et la réponse brute du signet racine.
