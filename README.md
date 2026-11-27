# Cahier des charges — App de révision gamifiée

## Utilisation avec Claude Code

1. Crée un dossier vide pour le projet et copie-y tout le contenu de ce dossier (`CLAUDE.md` à la racine, et le dossier `docs/`).
2. Ouvre Claude Code dans ce dossier. Il lit automatiquement `CLAUDE.md`.
3. Premier message conseillé :
   > Lis CLAUDE.md et tous les fichiers de docs/ dans l'ordre. Résume-moi ta compréhension et pose-moi tes questions, puis commence la phase 1 de docs/06-roadmap-mvp.md.
4. À la fin de chaque phase, teste l'app toi-même avant de dire « passe à la phase suivante ».
5. Quand tu prends une nouvelle décision, demande à Claude Code de l'ajouter à `docs/00-historique-decisions.md`.

## Contenu

```
CLAUDE.md                          Consignes de travail pour Claude Code
docs/
  00-historique-decisions.md       Idée d'origine, analyse, décisions datées
  01-vision-produit.md             Concept, vocabulaire, boucle de jeu
  02-fonctionnalites.md            Fonctionnalités détaillées et écrans
  03-generation-questions-ia.md    Pipeline IA : import, découpage, génération, vérification
  04-regles-scoring.md             Formules de classement et de points + exemples de tests
  05-architecture-technique.md     Stack, modèle de données, API, jobs
  06-roadmap-mvp.md                Phases de construction
  07-questions-ouvertes.md         Valeurs par défaut en attente de décision
```
