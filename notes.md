Mes notes

* Premier dépôt créé
* Premier push réussi
* Prochaine étape : les branches

## Semaine 1 - Conflit résolu
## Annuler selon le niveau
- Pas encore commit : git restore fichier
- Deja prepare : git restore --staged fichier
- Commit non pousse : git reset --soft HEAD~1
- Commit deja pousse : git revert HEAD --no-edit

## Branches 
- Une branche est une etiquette mobile qui avance a chaque commit

## Test de l'index


## Le cycle branche et Pull Request
1. Creer une branche : 'git switch -c nom_branche'
2. Modifier, preparer, puis commiter la branche : 'git add' et 'git commit'
3. Publier la branche : 'git push -u origin nom_branche'
4. Ouvrir la Pull Request sur GitHub, relire le diff, merger
5. Supprimer la branche sur GitHub
6. Mettre a jour la photo de main, après positionnement sur main : 'git switch main' et 'git fetch'
7. Mettre a jour le fichier local a partir de GitHub : 'git pull'
8. Supprimer la branche locale (menage local) : 'git branch -d nom_branche'
