# Site web d'Élise Filotas (Quarto)

## Voir le site
1. Ouvrir `site-quarto.Rproj` dans RStudio.
2. Onglet **Build** > **Render Website** (ou, dans le Terminal : `quarto preview`).
3. Le site s'ouvre dans le Viewer. Le résultat est écrit dans le dossier `docs/` (ne pas le modifier à la main).

## Où modifier quoi
| Page | Français | Anglais |
|---|---|---|
| Accueil | `index.qmd` | `en/index.qmd` |
| Recherche, thème 1 | `recherche_resilience.qmd` | `en/research_resilience.qmd` |
| Recherche, thème 2 | `recherche_perturbations.qmd` | `en/research_disturbances.qmd` |
| Recherche, thème 3 | `recherche_biodiversite.qmd` | `en/research_biodiversity.qmd` |
| Équipe | `equipe.qmd` | `en/team.qmd` |
| Publications | `publications.qmd` | `en/publications.qmd` |
| Enseignement | `enseignement.qmd` | `en/teaching.qmd` |
| Contact | `coordonnees.qmd` | `en/contact.qmd` |

- **Publications** : les références sont dans `_pubs/` et servent aux deux langues. Un article ajouté dans `_pubs/articles.md` apparaît en français et en anglais.
- **Publications des pages de recherche** : une liste par thème dans `_pubs/` (`recherche_resilience.md`, `recherche_perturbations.md`, `recherche_biodiversite.md`). Pour ajouter un article à un thème, copier sa référence depuis `_pubs/articles.md`.
- **Taille et position des figures de recherche** : `.figure-theme` dans `styles.css` (un seul réglage pour les 3 pages).
- **Images** : dans `images/` (`equipe/` pour les photos, `recherche/` pour les figures).
- **Logos d'affiliation** : dans `images/logos/`.
- **Ancien texte de recherche** : `_ancien-texte-recherche.md` (référence, non publié).
- **Nom d'un thème de recherche** : changer le `text:` du thème dans `_quarto.yml` et le `title:` de sa page.
- **Menu, titre, couleurs** : `_quarto.yml` et `styles.css`.

## Ajouter une page
Créer la page française et son équivalent anglais, les ajouter au menu dans `_quarto.yml`, puis ajouter la paire de noms de fichiers dans `_langue.html` (pour le bouton English/Français).
