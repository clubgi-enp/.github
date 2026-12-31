# Guide des membres

<picture>
  <source media="(max-width: 767px)" srcset="membres-telephone.svg">
  <img src="membres-pc.svg" width="100%" alt="Récupérer le travail des autres, avancer sur sa part, déposer son fichier, rendre compte le mardi, le jeudi et le samedi.">
</picture>

Pas besoin de savoir coder ni d'utiliser Git pour commencer.

## 1. Prendre une tâche

Le groupe remplit la table « Qui fait quoi » dans le `README.md` de son dossier. Chaque membre a une tâche et une date.

## 2. Déposer son travail

| Votre situation | Ce que vous faites |
|:--|:--|
| **Vous débutez** ou vous n'avez pas de compte | Envoyez votre travail au chef de projet ou au tuteur. Il le dépose en écrivant votre prénom : « Note sur le hachage, par Awa ». |
| **Vous avez un téléphone** | Joignez la photo ou le document au rapport du groupe. |
| **Vous avez un ordinateur** | Ouvrez le bon dossier, puis **Add file** et **Upload files**. |
| **Vous connaissez Git** | Suivez la partie « Avec Git », plus bas. |
| **Vous n'avez pas de connexion** | Travaillez sur papier, prenez une photo, déposez plus tard. |

Dans tous les cas, votre part compte pareil.

| Dossier | Ce qu'on y met |
|:--|:--|
| `recherche` | Ce que vous avez lu et compris |
| `travail` | Ce que vous fabriquez, même inachevé |
| `livrables` | Ce que le jury regardera |

## 3. Remplir le rapport

Un par groupe, le mardi, le jeudi et le samedi. Dans le dossier du groupe : **Issues**, **New issue**, **Rapport de travail**.

Bloqués ? Au même endroit, choisissez **Blocage ou question au tuteur**.

## Avoir un compte

1. Créez un compte sur GitHub et confirmez votre adresse mail.
2. Acceptez l'invitation du club, reçue par mail. Elle expire au bout de sept jours.
3. Ouvrez votre dossier depuis [la page du club](https://github.com/clubgi-enp).

## Avec Git

La commande pour récupérer votre dossier est écrite dans son `README.md`. Ensuite, à chaque séance :

```bash
git pull
```

Puis, une fois le travail fini :

```bash
git add .
git commit -m "Ajout de dix livres de réseau au catalogue"
git push
```

**Projet libre :** ne prenez que la partie de votre section, ici MSA.

```bash
git clone --filter=blob:none --sparse ADRESSE projet
cd projet
git sparse-checkout set travail/msa
```

Les autres parties : `travail/ia-data`, `travail/cybersecurite`, `travail/robotique`.

## À ne jamais déposer

Le dossier est public. Pas de numéro de téléphone, de vrai mot de passe, de vrai budget, de message non anonymisé ni de livre protégé.
