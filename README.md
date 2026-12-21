# Site public Eza (URL pour Google Play Console)

Trois pages statiques, sans dépendance ni script : elles s'ouvrent telles quelles et peuvent être
hébergées n'importe où (GitHub Pages, Render, un hébergeur classique).

| Fichier                   | Sert à                                                                 |
| ------------------------- | ---------------------------------------------------------------------- |
| `index.html`              | **URL de votre site web** (champ « Indiquez l'URL de votre site Web »)  |
| `confidentialite.html`    | **URL de la politique de confidentialité** (obligatoire sur Play)      |
| `suppression-compte.html` | **URL de suppression du compte et des données** (obligatoire sur Play) |

## 1. À remplir AVANT publication

Adresses e-mail utilisées dans les pages :

- `contacts@eza-cg.com` : contact général, confidentialité et demandes de suppression de compte ;
- `site@eza-cg.com` : questions sur le site web lui-même (page d'accueil).

Vérifiez que ces deux boîtes reçoivent bien les messages avant la publication.

Vérifiez aussi, dans `index.html` et `confidentialite.html` :

- la raison sociale et l'adresse postale (aujourd'hui « Eza — Brazzaville, République du Congo ») ;
- l'encadré **« Version de démonstration »** de `index.html` : retirez-le le jour où l'application
  manipule de l'argent réel — le laisser serait faux, l'enlever trop tôt le serait aussi ;
- la date de dernière mise à jour de la politique de confidentialité.

## 2. Mise en ligne sur GitHub Pages

Le projet n'a aucun dépôt distant aujourd'hui. Une fois le dépôt poussé sur GitHub :

1. **Settings → Pages** ;
2. _Source_ : `Deploy from a branch` ;
3. _Branch_ : `main`, dossier `/docs` **ou** `/ (root)`.
   GitHub Pages ne publie que la racine ou `docs/` : le plus simple est de copier ce dossier :
   ```bash
   cp -R site/ docs-site/ && git add docs-site && git commit -m "Site public Eza"
   ```
   puis de servir la racine et d'ouvrir `https://<compte>.github.io/<dépôt>/docs-site/`.
   Plus propre : créer un dépôt dédié `eza-site` dont la **racine** contient ces trois pages —
   l'URL devient alors `https://<compte>.github.io/eza-site/`.

Une fois en ligne, vérifiez les trois adresses dans un navigateur **en navigation privée** (Google
vérifie l'URL au moment de l'examen, puis de nouveau plus tard).

## 3. Ce que vous collez dans Play Console

| Champ de Play Console                  | Valeur                                                    |
| -------------------------------------- | --------------------------------------------------------- |
| URL de votre site Web                  | `https://<compte>.github.io/eza-site/`                    |
| Politique de confidentialité           | `https://<compte>.github.io/eza-site/confidentialite.html` |
| Suppression du compte (Sécurité des données) | `https://<compte>.github.io/eza-site/suppression-compte.html` |

## 4. Points à traiter avant une vraie soumission

- **La suppression de compte n'existe pas côté serveur.** L'écran « Supprimer mon compte » de
  l'application est un prototype désactivé (`apps/web/src/config/features.js`) qui n'efface que les
  données locales. La page `suppression-compte.html` décrit donc une demande **par e-mail**, ce que
  Google accepte — mais quelqu'un doit réellement traiter ces demandes.
- **Argent réel.** Tant que `APP_MODE=demo`, aucun dépôt ni retrait réel n'a lieu. Une fiche Play qui
  laisserait croire le contraire serait trompeuse.
