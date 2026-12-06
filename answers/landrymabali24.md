1-Quelle est la différence entre git commit et git push ?
`commit` enregistre une fichier de mon travai sur ma machine, `push` envoie mes commits, tous mes dosier et fichier sur GitHub

2-Quelle est la différence entre git clone et git pull ? Quand utilise-t-on chacun ?
`clone` copie tout un projet existant (avec son historique) la première fois, `pull` met à jour une copie que j'ai déjà

3-Pourquoi travaille-t-on sur une branche et pas directement sur main ?
on travaille toujours sur un branche dans le but d'isoler son travail, car il doit toujours et verifié et validé avant validation avant d'etre envoyé sur main. main est toujours stable et recoit les modifications venant d'une branche uniquement apres verification

4-À quoi sert une Pull Request ? Donnez 2 raisons.
Faire relire son travail par un collègue qui peut trouver des erreurs avant la fusion
possibilité pour les membre de l'equipe d'apporter des commentaires ou demande de modification avant fusion

5-Vous revenez après le week-end. Quelles sont les 2 premières commandes avant de travailler ? Pourquoi ?
recuperer le travail que les autres ont fait durant mon absence. et cela peut se faire avec `git checkout main` ensuite `git pull` pour mettre a jour 

6-Qu'est-ce qu'un conflit, et comment l'avez-vous résolu dans la Partie 4 ?
un conflit intervient lorsque deux personne modifient le même endroit d'une fichier. et pour le resoudre on va sur la branch main et on recupere avec toutes les mise a jour avec git checkout main et git pull. ensuit on change sur notre branche avec git checkout <notre branche> , git merge apporte ensuite les nouveauté de main et la on voit ce qu'il ya corriger de notre côté. et lorsque c'est fait on enregistre avec git add et  git commit -m "xxxxx" et git push pour finalement renvoyer ver github. 

7-Vous avez poussé un mot de passe par erreur. Supprimer le fichier dans un nouveau commit suffit-il ? Pourquoi ?
non parcequ'il reste dans l'historique de git. il faut juste changer le mot de passe ou le revoquer via le token sur mon compte git

8-Collez le résultat de git log --oneline -5 sur votre machine (sur main, après git pull).
landry@DESKTOP-U5OFASP:~/team-runbook$ git log --oneline -5
2227bba (HEAD -> landrycyrille/answers, origin/main, origin/HEAD, main) Merge pull request #3 from Bootcamp-DevSecOps/landrycyrille/team
458a1d0 (origin/landrycyrille/team, landrycyrille/team) Separateur de tableau (markdown) corrigé dans TEAM.md
00ada75 Landry ajouté à TEAM.md
f25d128 Homework: Git teamwork (Sessions 1-6), EN + FR
