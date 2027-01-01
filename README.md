# Site public Eza (URL pour Google Play Console)

Trois pages statiques, sans dépendance ni script : elles s'ouvrent telles quelles et peuvent être
hébergées n'importe où (GitHub Pages, Render, un hébergeur classique).

| Fichier                   | Sert à                                                                 |
| ------------------------- | ---------------------------------------------------------------------- |
| `index.html`              | **URL de votre site web** (champ « Indiquez l'URL de votre site Web »)  |
| `confidentialite.html`    | **URL de la politique de confidentialité** (obligatoire sur Play)      |
| `suppression-compte.html` | **URL de suppression du compte et des données** (obligatoire sur Play) |

## 1. À vérifier avant publication

Adresses e-mail utilisées :

- `serviceclients@eza-cg.com` et `business@eza-cg.com` : page d'accueil (`index.html`) ;
- `contacts@eza-cg.com` : confidentialité et demandes de suppression de compte de l'application.

Vérifiez que ces boîtes reçoivent bien les messages, et complétez les mentions « à compléter » des
CGU dans `index.html` (raison sociale, siège, RCCM, NIU…).

## 2. Mise en ligne sur GitHub Pages

GitHub Pages publie la racine de la branche `main` : tout ce qui y est fusionné est mis en ligne.

Une fois en ligne, vérifiez les trois adresses dans un navigateur **en navigation privée** (Google
vérifie l'URL au moment de l'examen, puis de nouveau plus tard).

## 3. Ce que vous collez dans Play Console

| Champ de Play Console                  | Valeur                                                    |
| -------------------------------------- | --------------------------------------------------------- |
| URL de votre site Web                  | `https://rhodesmassala21-star.github.io/eza-site/`                    |
| Politique de confidentialité           | `https://rhodesmassala21-star.github.io/eza-site/confidentialite.html` |
| Suppression du compte (Sécurité des données) | `https://rhodesmassala21-star.github.io/eza-site/suppression-compte.html` |

## 4. Points à traiter avant une vraie soumission

- **La suppression de compte n'existe pas côté serveur.** L'écran « Supprimer mon compte » de
  l'application est un prototype désactivé (`apps/web/src/config/features.js`) qui n'efface que les
  données locales. La page `suppression-compte.html` décrit donc une demande **par e-mail**, ce que
  Google accepte — mais quelqu'un doit réellement traiter ces demandes.
- **Argent réel.** Tant que `APP_MODE=demo`, aucun dépôt ni retrait réel n'a lieu. Une fiche Play qui
  laisserait croire le contraire serait trompeuse.
