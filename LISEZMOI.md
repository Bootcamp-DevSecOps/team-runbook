# Devoir : travailler en équipe avec Git (Sessions 1 à 6)

🇬🇧 English version: [README.md](README.md)

**À rendre :** avant le prochain cours.
**Objectif :** travailler à plusieurs sur **un seul projet partagé**, comme une vraie équipe DevOps :
clone, branche, commit, push, pull request, relecture, merge, pull.
Vous réutilisez aussi les commandes Linux et réseau des Sessions 1 à 5.

> N'utilisez que les commandes vues en cours. Bloqué plus de 20 minutes ?
> Posez la question dans le groupe WhatsApp, avec une capture de votre terminal.

---

## ⚠️ Règle n° 1 : jamais de secret dans un dépôt

Aucun mot de passe, jeton ou clé SSH privée (`id_rsa`, `id_ed25519`, `...-cle`) dans un dépôt.
Un dépôt public est lu par des robots en quelques minutes.
Ce dépôt contient un fichier `.gitignore` qui bloque les noms de clés habituels. Ouvrez-le et lisez-le.

---

## Partie 1 : récupérer le projet (10 min)

```bash
git config --global user.name        # affiche votre nom ? sinon configurez-le (Session 6)
git config --global user.email
cd ~
git clone https://github.com/Bootcamp-DevSecOps/team-runbook.git
cd team-runbook
git status
git log --oneline
```

✅ Terminé quand : `git log --oneline` affiche les premiers commits du projet.

---

## Partie 2 : votre branche et votre fiche (45 min)

Un *runbook* est la fiche qu'une équipe ouvre quand un serveur a un problème : « je tape quoi pour vérifier ? »

1. Partez toujours d'un `main` à jour :
   ```bash
   git checkout main
   git pull
   ```
2. Créez votre branche (remplacez `votrenom`) :
   ```bash
   git checkout -b votrenom/runbook
   ```
3. Créez le fichier `runbook/<votre-utilisateur-github>.md` avec `nano` ou `vim`.
   Choisissez **un** sujet (écrivez-le dans le titre) :
   - A. « Le serveur va-t-il bien ? » (`free -h`, `df -h`, `top`, `ps aux`)
   - B. « Le serveur web tourne-t-il ? » (`systemctl status nginx`, `journalctl -u nginx`, `curl localhost`)
   - C. « Le réseau marche-t-il ? » (`ip a`, `ping`, `nslookup` ou `dig`, `ss -tln`)
   - D. « Qui a accès à ce fichier ? » (`ls -l`, `id`, `groups`, `chmod`, `chown`)
   - E. « Le disque est plein : où ? » (`df -h`, `du -sh`, `find`, `tail`)

   Pour **chaque commande** (au moins 4), écrivez :
   - la commande ;
   - une phrase : ce qu'elle vérifie ;
   - un court résultat réel de **votre** machine (copier-coller) ;
   - à quoi ressemblerait un « mauvais » résultat.

   Un modèle se trouve dans [runbook/EXAMPLE.md](runbook/EXAMPLE.md) (en anglais ; vous pouvez écrire en français).
4. Enregistrez en **au moins 2 commits** (pas un seul gros commit) :
   ```bash
   git status
   git add runbook/<votre-utilisateur-github>.md
   git commit -m "Ajout runbook : premières commandes"
   # ...complétez la fiche...
   git add runbook/<votre-utilisateur-github>.md
   git commit -m "Ajout runbook : mauvais résultats"
   ```
5. Envoyez votre branche sur GitHub :
   ```bash
   git push -u origin votrenom/runbook
   ```
6. Sur GitHub : ouvrez une **Pull Request** de `votrenom/runbook` vers `main`.
   - Titre : `Runbook : <votre sujet>`
   - Description : 2 lignes : ce que vous avez ajouté, et comment le tester.

✅ Terminé quand : votre PR est ouverte et montre vos 2 commits ou plus.

---

## Partie 3 : relire la Pull Request d'un collègue (20 min)

Une équipe ne fusionne jamais son travail sans un second regard.

1. Relisez la PR de la **personne suivante** dans la liste (le dernier relit le premier) :
   voir [REVIEWERS.md](REVIEWERS.md).
2. Dans sa PR, onglet **Files changed** :
   - testez **une** de ses commandes sur votre machine ;
   - laissez **au moins 2 commentaires** : un point positif, un point à améliorer
     (explication manquante, faute, commande qui n'a pas marché chez vous).
3. Cliquez ensuite sur **Review changes** :
   - **Request changes** s'il faut corriger quelque chose, ou
   - **Approve** si c'est bon.
4. Quand **votre** PR reçoit des commentaires : corrigez sur **votre** branche, puis `add`, `commit`, `push`.
   La PR se met à jour toute seule. Répondez à chaque commentaire (« Corrigé dans le dernier commit »).
5. Quand votre PR est approuvée, cliquez sur **Merge pull request**.

✅ Terminé quand : votre PR est fusionnée, et vous avez approuvé (ou demandé des corrections sur) une PR.

---

## Partie 4 : tout le monde modifie le même fichier (conflit) (30 min)

Dans une équipe, deux personnes changent parfois **la même ligne**. Git ne peut pas choisir à votre place : c'est un **conflit**.

1. Mettez `main` à jour, puis créez une nouvelle branche :
   ```bash
   git checkout main
   git pull
   git checkout -b votrenom/team
   ```
2. Ouvrez `TEAM.md` et ajoutez **votre ligne à la fin du tableau** :
   ```
   | Votre Nom | votre-utilisateur-github | C. Le réseau marche-t-il ? |
   ```
3. `add`, `commit`, `push`, ouvrez une PR. Fusionnez-la **sans attendre** (pas de relecture pour cette partie).
4. Vos collègues ont fait pareil sur **la même dernière ligne**. Pour ceux qui fusionnent après le premier,
   GitHub affiche **« This branch has conflicts »**. Si cela vous arrive :
   ```bash
   git checkout main
   git pull                         # récupère les lignes des autres
   git checkout votrenom/team
   git merge main                   # Git dit : CONFLICT in TEAM.md
   git status                       # TEAM.md est « both modified »
   nano TEAM.md
   ```
   Dans le fichier, vous voyez :
   ```
   <<<<<<< HEAD
   | Votre Nom | ... |
   =======
   | Autre Nom | ... |
   >>>>>>> main
   ```
   Gardez **les deux lignes**, supprimez les 3 lignes de marqueurs (`<<<<<<<`, `=======`, `>>>>>>>`), enregistrez, puis :
   ```bash
   git add TEAM.md
   git commit -m "Résolution du conflit dans TEAM.md"
   git push
   ```
   La PR redevient verte : fusionnez-la.

✅ Terminé quand : `TEAM.md` sur GitHub contient la ligne de **chaque** membre.
Pas eu de conflit (vous étiez le premier) ? Aidez la personne suivante à résoudre le sien.

---

## Partie 5 : vérifier que vous avez compris (15 min)

Même chemin une dernière fois : branche `votrenom/answers`, fichier `answers/<votre-utilisateur-github>.md`, PR, merge.
Répondez en 1 à 3 phrases, **avec vos propres mots** :

1. Quelle est la différence entre `git commit` et `git push` ?
2. Quelle est la différence entre `git clone` et `git pull` ? Quand utilise-t-on chacun ?
3. Pourquoi travaille-t-on sur une branche et pas directement sur `main` ?
4. À quoi sert une Pull Request ? Donnez 2 raisons.
5. Vous revenez après le week-end. Quelles sont les **2 premières commandes** avant de travailler ? Pourquoi ?
6. Qu'est-ce qu'un conflit, et comment l'avez-vous résolu dans la Partie 4 ?
7. Vous avez poussé un mot de passe par erreur. Supprimer le fichier dans un nouveau commit suffit-il ? Pourquoi ?
8. Collez le résultat de `git log --oneline -5` sur votre machine (sur `main`, après `git pull`).

---

## Liste de contrôle (le formateur vérifie sur GitHub)

- [ ] Partie 1 : projet cloné
- [ ] Partie 2 : PR « Runbook » avec 2 commits ou plus, 4 commandes ou plus, vrais résultats
- [ ] Partie 3 : 2 commentaires de relecture donnés, relecture reçue et traitée, PR fusionnée
- [ ] Partie 4 : votre ligne dans `TEAM.md` (conflit résolu si vous en avez eu un)
- [ ] Partie 5 : réponses fusionnées
- [ ] Aucun secret dans aucun commit

**Bonus** (facultatif) : dans **votre propre** dépôt fait en cours, ajoutez un `.gitignore` et un `README.md`
qui explique en 3 lignes à quoi sert le dépôt.
