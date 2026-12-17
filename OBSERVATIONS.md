## Exercice 1 - Suivre une modification jusqu'au commit
- Manipulation : git switch -c feature/horaires, modification README.md, git add, git commit
- Attendu : commit créé avec message "Préciser l'heure de réunion"
- Observé : à compléter.
- Explication : à compléter.
- Preuve : identifiant du commit (git log -1 --oneline)

## Exercice 2 - Faire relire et fusionner une branche
- Manipulation : git push, ouverture PR, fusion sur GitHub, git pull --ff-only
- Attendu : phrase ajoutée présente sur main
- Observé : à compléter.
- Explication : à compléter.
- Preuve : URL de la pull request, branche source et cible

## Exercice 3 - Produire et résoudre un conflit
- Manipulation : deux branches modifiant salle.txt différemment, git merge --no-ff
- Attendu : CONFLICT, marqueurs <<<<<<< ======= >>>>>>>, résolution en "Salle C"
- Observé : message du conflit, arbitrage retenu
- Explication : à compléter.
- Preuve : extrait de l'historique (git log --oneline --graph --all)

## Exercice 4 - Tester un contrôle local et marquer une version
- Manipulation : hook pre-commit, commit refusé, correction, tag v1.0.0
- Attendu : hook refuse le commit invalide, tag publié sur GitHub
- Observé : trace du commit refusé, présence du tag
- Explication : pourquoi le hook doit être installé sur chaque poste, quel contrôle distant choisir
- Preuve : script du hook recopié, trace du commit refusé, lien vers le tag sur GitHub