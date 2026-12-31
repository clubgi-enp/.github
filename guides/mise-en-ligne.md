# Guide de mise en ligne

Un projet mis en ligne doit rester accessible après le départ de ceux qui l'ont construit. Il se publie donc toujours au nom du club, jamais depuis un compte personnel.

| Le projet est... | Où il vit |
|:--|:--|
| un site en HTML, CSS et JavaScript | GitHub Pages |
| une application Python | Streamlit Community Cloud |
| un tableur ou un programme à lancer chez soi | le dossier `livrables` |

## Un site

1. Rangez le site dans un dossier `docs`, avec une page `index.html`.
2. Prévenez votre tuteur, qui demande au bureau d'activer la publication : **Settings**, **Pages**, branche `main`, dossier `/docs`.
3. Ouvrez l'adresse sur un téléphone : `clubgi-enp.github.io`, suivi du nom du dépôt.

Chaque modification déposée dans `docs` met ensuite le site à jour toute seule.

## Une application Python

1. Déposez le programme et un fichier `requirements.txt` avec les bibliothèques utilisées.
2. Le bureau crée l'application sur Streamlit Community Cloud avec le compte du club, à partir du dépôt.
3. Essayez l'application, puis notez son adresse dans le `README.md`.

Une application que personne n'ouvre se met en veille. Ouvrez-la quelques minutes avant une présentation.

## Pour que l'adresse ne change pas

- Le nom du dépôt ne change plus une fois le projet en ligne.
- L'adresse est écrite en haut du `README.md`.
- Les mots de passe et les clés d'accès ne sont jamais déposés : ils se rangent dans les réglages du service, et `context.md` dit qui les garde.
