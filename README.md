# Homework: Git teamwork (Sessions 1 to 6)

🇫🇷 Version française : [LISEZMOI.md](LISEZMOI.md)

**Deadline:** before our next class.
**Goal:** work on **one shared project** as a team, the way real DevOps teams do:
clone, branch, commit, push, pull request, review, merge, pull.
You also reuse the Linux and network commands from Sessions 1 to 5.

> Only use the commands we saw in class. If you are stuck for more than 20 minutes,
> write your question in the WhatsApp group, with a screenshot of your terminal.

---

## ⚠️ Rule number 1: never push a secret

No password, no token, no private SSH key (`id_rsa`, `id_ed25519`, `...-cle`) in a repository.
A public repo is read by robots within minutes.
This repo has a `.gitignore` file that blocks the usual key names. Open it and read it.

---

## Part 1: Get the project (10 min)

```bash
git config --global user.name        # shows your name? if not, set it (Session 6)
git config --global user.email
cd ~
git clone https://github.com/Bootcamp-DevSecOps/team-runbook.git
cd team-runbook
git status
git log --oneline
```

✅ Done when: `git log --oneline` shows the first commits of the project.

---

## Part 2: Your own branch and your runbook page (45 min)

A *runbook* is the page a team opens when a server has a problem: "what do I type to check it?"

1. Always start from an up-to-date `main`:
   ```bash
   git checkout main
   git pull
   ```
2. Create your branch (replace `yourname`):
   ```bash
   git checkout -b yourname/runbook
   ```
3. Create the file `runbook/<your-github-user>.md` with `nano` or `vim`.
   Pick **one** topic (write it in the title):
   - A. "Is the server healthy?" (`free -h`, `df -h`, `top`, `ps aux`)
   - B. "Is the web server running?" (`systemctl status nginx`, `journalctl -u nginx`, `curl localhost`)
   - C. "Is the network OK?" (`ip a`, `ping`, `nslookup` or `dig`, `ss -tln`)
   - D. "Who can access this file?" (`ls -l`, `id`, `groups`, `chmod`, `chown`)
   - E. "The disk is full: where?" (`df -h`, `du -sh`, `find`, `tail`)

   For **each command** (at least 4), write:
   - the command,
   - one sentence: what it checks,
   - a short real output from **your** machine (copy-paste),
   - what a "bad" result would look like.

   A model is in [runbook/EXAMPLE.md](runbook/EXAMPLE.md).
4. Save in **at least 2 commits** (not one big commit):
   ```bash
   git status
   git add runbook/<your-github-user>.md
   git commit -m "Add runbook: first commands"
   # ...add the rest of the page...
   git add runbook/<your-github-user>.md
   git commit -m "Add runbook: bad results"
   ```
5. Send your branch to GitHub:
   ```bash
   git push -u origin yourname/runbook
   ```
6. On GitHub: open a **Pull Request** from `yourname/runbook` into `main`.
   - Title: `Runbook: <your topic>`
   - Description: 2 lines: what you added, and how to test it.

✅ Done when: your PR is open and shows your 2+ commits.

---

## Part 3: Review a teammate's Pull Request (20 min)

Teams never merge their own work without a second pair of eyes.

1. Review the PR of the **next person** in this list (the last one reviews the first):
   see [REVIEWERS.md](REVIEWERS.md).
2. On their PR, tab **Files changed**:
   - test **one** of their commands on your machine,
   - leave **at least 2 comments**: one thing that is good, one thing to improve
     (a missing explanation, a typo, a command that did not work for you).
3. Then click **Review changes**:
   - **Request changes** if something must be fixed, or
   - **Approve** if it is good.
4. When **your** PR gets comments: fix on **your** branch, then `add`, `commit`, `push`.
   The PR updates by itself. Answer each comment ("Fixed in the last commit").
5. When your PR is approved, click **Merge pull request**.

✅ Done when: your PR is merged, and you approved (or requested changes on) one PR.

---

## Part 4: Everybody edits the same file (conflict) (30 min)

In a team, two people sometimes change the **same line**. Git cannot choose for you: this is a **conflict**.

1. Update `main`, then make a new branch:
   ```bash
   git checkout main
   git pull
   git checkout -b yourname/team
   ```
2. Open `TEAM.md` and add **your line at the end of the table**:
   ```
   | Your Name | your-github-user | C. Is the network OK? |
   ```
3. `add`, `commit`, `push`, open a PR. Merge it **without waiting** (no review needed for this part).
4. Your teammates did the same thing on the **same last line**, so GitHub will say
   **"This branch has conflicts"** for the people who merge after the first one. If it happens to you:
   ```bash
   git checkout main
   git pull                         # get the lines of the others
   git checkout yourname/team
   git merge main                   # Git says: CONFLICT in TEAM.md
   git status                       # TEAM.md is "both modified"
   nano TEAM.md
   ```
   In the file you see:
   ```
   <<<<<<< HEAD
   | Your Name | ... |
   =======
   | Other Name | ... |
   >>>>>>> main
   ```
   Keep **both lines**, delete the 3 marker lines (`<<<<<<<`, `=======`, `>>>>>>>`), save, then:
   ```bash
   git add TEAM.md
   git commit -m "Resolve conflict in TEAM.md"
   git push
   ```
   The PR is now green: merge it.

✅ Done when: `TEAM.md` on GitHub has **every** member's line.
If you never got a conflict (you were first), help the next person solve theirs.

---

## Part 5: Check you understood (15 min)

Same flow one last time: branch `yourname/answers`, file `answers/<your-github-user>.md`, PR, merge.
Answer in 1 to 3 sentences each, **in your own words**:

1. What is the difference between `git commit` and `git push`?
2. What is the difference between `git clone` and `git pull`? When do you use each?
3. Why do we work on a branch and not directly on `main`?
4. What is a Pull Request for? Give 2 reasons.
5. You come back after the weekend. What are the **first 2 commands** you type before starting work? Why?
6. What is a conflict, and how did you solve it in Part 4?
7. You pushed a password by mistake. Is deleting the file in a new commit enough? Why not?
8. Paste the output of `git log --oneline -5` from your machine (on `main`, after `git pull`).

---

## Checklist (the trainer checks this on GitHub)

- [ ] Part 1: project cloned
- [ ] Part 2: PR "Runbook" with 2+ commits, 4+ commands, real outputs
- [ ] Part 3: 2+ review comments given, review received and answered, PR merged
- [ ] Part 4: your line in `TEAM.md` (conflict solved if you had one)
- [ ] Part 5: answers merged
- [ ] No secret in any commit

**Bonus** (optional): in your **own** repository from class, add a `.gitignore`, and a `README.md`
that explains in 3 lines what the repo is.
