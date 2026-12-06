# Runbook: "Who can access this file?"

## 1. `ls -l fichiertest.txt`
- **Checks:** qui est proprietaire de ce fichier, et qui peut y lire , ecrire ou l'executer

- **My output:**
  ```
  -rw-r--r-- 1 landry landry 0 Dec  6 13:30 fichiertest.txt
  ```
  - ici le - signifie qu'il s'agit d'un fichier
  - ensuite: rw- signifie que le proprietaire peut lire et ecrire 
  - ensuite  r-- signifie que le groupe peut lire seulement 
  - et finalement: r-- signifie que les autres(others) ne peuvent que lire
  - landry landry signifie que le proprietaire est landry et groupe est landry 
 
- **Bad result:** `-rwxrwxrwx` (777): tout le monde pourrait lire, ecrire et executer ce qui serait dangereux. car hor mis le proprietaire d'autres auraient y acces a volonté

## 2. `id`
- **Checks:** qui suis je et dans quels groupes ?
- **My output:** 
  ```
  uid=1000(landry) gid=1000(landry) groups=1000(landry),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),100(users),107(netdev)
  ```
- **Bad result:** si UID=0 ce serait dangereux. si je navais pas prevu être superutilisateur(root), j'aurai les plein droit et une erreur pourrait endommager tout le systeme

## 3. `groups`
- **Checks:** la liste de mes groupes.
- **My output:**
  ```
  landry adm dialout cdrom floppy sudo audio dip video plugdev users netdev
  ```
- **Bad result:** le group du fichiertest.txt (donne par la commande ls -l) n'est pas dans ma liste. je serai traité comme les autres (other) et l'acces me serai refusé

## 4. `chmod 600 fichiertest.txt`
- **Checks:** le proprietaire peut lire et ecrire sur ce fichier , tandis que tous les autres rien du tout
- **My output:**
  ```
  -rw-------  1 landry landry     0 Dec  6 13:30 fichiertest.txt
  ```
- **Bad result:** chmod 777 rend le fichier lisible et modifiable par tous. Mais 600 peut aussi poser problème si d'autres utilisateurs doivent lire le fichier.
- **Fix:** chmod 640 si le group doit lire le fichier ; chmod 600 si c'est seulement moi le proprietaire 
