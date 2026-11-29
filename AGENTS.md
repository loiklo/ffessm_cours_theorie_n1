# AGENTS.md

Instructions pour les agents IA qui travaillent sur ce dépôt.

## Projet

Supports des cours théoriques **Plongeur Niveau 1 (PE20) FFESSM** (Règlementation et Désaturation), rédigés en français et publiés sous licence CC BY-NC-SA.

- Plan du cours Règlementation : Alexandre Pierret et Stéphane Marques
- Textes et prompts d'images : Alexandre Pierret
- Relecture et correction : Nourrani Lignier
- Dépôt : https://github.com/loiklo/ffessm_cours_theorie_n1

## Arborescence

| Chemin | Rôle |
|---|---|
| `PN1_Règlementation.md`, `PN1_Désaturation.md` | Présentations Marp, une par cours, sources des versions publiées (HTML, PDF, PPTX) |
| `site/index.html` | Page d'accueil publiée, pour choisir un cours |
| `Théorie PN1_-_*.docx`, `Théorie PN1 - *.docx` | Notes de préparation des cours, un fichier par thème |
| `media/` | Images utilisées par les présentations |
| `AI/prompt_*.txt` | Prompts de génération d'images |
| `.github/workflows/marp.yml` | Génération et publication sur GitHub Pages |
| `README.md` | Liens vers la présentation en ligne, le PDF et le PowerPoint |

## Génération et publication

Aperçu local (nécessite Node.js, la CI utilise la version 22) :

```bash
npx @marp-team/marp-cli "PN1_Règlementation.md" --html --allow-local-files --output "<dossier-temporaire>/PN1_Règlementation.html"
```

- Ne pas versionner les fichiers générés. L'aperçu HTML référence les images en chemin relatif : copier `media/` à côté du fichier généré pour les voir.
- Un export PDF ou PPTX nécessite aussi un navigateur compatible (Chrome, Edge ou Firefox).
- Tout push sur `main` déclenche la publication sur GitHub Pages.
- Chaque cours `<nom>.md` est publié sous `<nom>.html`, `<nom>.pdf` et `<nom>.pptx`. `index.html` est la copie de `site/index.html`.
- Un renommage ou l'ajout d'un cours impose de mettre à jour la boucle du workflow, `site/index.html` et `README.md`.

## Conventions des diapositives

- Thème `gaia`, styles définis dans l'en-tête YAML du fichier. Fond par défaut : `media/fond.png`, texte blanc.
- Les diapositives sont séparées par `---`. Les directives propres à une diapositive (`_footer`, `_backgroundColor`) sont placées dans un commentaire HTML en début de diapositive.
- Les deux cours ont le même en-tête YAML : répercuter tout changement de style dans les deux.
- Le pied de page est un fil d'Ariane propre à chaque cours, avec la section courante en gras. Dans `PN1_Désaturation.md`, encore à l'état de squelette, les noms de sections sont provisoires. Fil du cours Règlementation :
  `FFESSM > Documents > En France > Dans le monde > Formation > Prérogatives > Quiz > Responsabilités > Mémo`
  - La diapositive « Sommaire » met tout le fil en gras.
  - Ajouter, renommer ou déplacer une section impose de mettre à jour tous les pieds de page.
  - La page de titre affiche la version, la date et la licence. « MERCI » et « Crédits » n'ont pas de fil d'Ariane.
- Chaque section s'ouvre sur une diapositive à fond noir, avec un titre `#` et une accroche humoristique en italique.
- Les images utilisent la syntaxe Marp (`![bg right fit](media/...)`, `![height:300px](media/...)`) et des chemins relatifs.

## Rédaction

- Écrire en français. Le public est constitué de futurs plongeurs N1, dès 12 ans.
- Ton accessible et humoristique, sans sacrifier l'exactitude.
- Phrases courtes et listes à puces. Les sigles sont développés avec leurs initiales en gras, par exemple `**P**longeur **E**ncadré`.
- Conserver la graphie « Règlementation » dans les titres et les noms de fichiers.
- La diapositive « Crédits » indique que le plan et les textes sont écrits sans IA. Par défaut, ne pas rédiger ni reformuler le contenu pédagogique : proposer les remarques à l'auteur. Si une modification de texte est demandée, la limiter à la demande.
- Les corrections d'orthographe demandées ne doivent pas changer le sens ni le style. Les accroches et le registre familier sont volontaires.

## Exactitude réglementaire

Ce cours traite de la sécurité des plongeurs.

- Les références sont le Code du Sport, le Manuel de Formation Technique (MFT, https://mft.ffessm.fr) et, selon le lieu, la législation locale et les règlements intérieurs.
- Ne jamais inventer ni déduire une règle, une profondeur, un effectif, un âge, un délai ou une prérogative.
- Vérifier toute affirmation réglementaire sur une source officielle à jour. À défaut, la signaler comme non vérifiée.
- Signaler les contradictions entre les notes `.docx`, les diapositives et les sources officielles, sans les trancher soi-même.
- Quand une règle change, vérifier aussi le quiz, le mémo et les images qui la reprennent.

## Images

- Les images humoristiques sont générées avec OpenAI à partir des prompts de `AI/`. D'autres fichiers de `media/` sont des logos, des documents ou des captures.
- Un prompt par fichier, nommé `AI/prompt_<sujet>.txt`. Reprendre la structure existante : « Génère une image avec les caractéristiques suivantes : » suivie d'une liste.
- Préciser le style (en général bande dessinée, légèrement sarcastique), le format, le fond et les textes exacts à afficher.
- Vérifier les détails de plongée sur le résultat : matériel, signes, profondeurs et composition de la palanquée.
- Ne pas supprimer ni écraser une image ou un document `.docx` sans demande explicite.
- `media/` est publié en entier sur GitHub Pages : n'y placer aucun fichier privé.

## Git

- Branche principale : `main`. Un push sur cette branche met le site en ligne.
- Ne faire un commit ou un push que sur demande.
- Messages de commit courts, en anglais, comme dans l'historique.
- Les noms de fichiers contiennent des accents et des espaces : les mettre entre guillemets dans les commandes.
