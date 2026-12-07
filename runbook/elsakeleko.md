# Who can access this file?

**Author: elsakeleko**

## 1. `ls -l`

**Checks:** This command shows the files, their owners and their permissions.

**My output:**
```
-rw-r--r-- 1 elsa elsa 18 Dec 6 00:21 elsakeleko.md
```

**Bad result:** If I need to modify a file but I do not have write permission.

## 2. `id`

**Checks:** This command shows my user ID and the groups I belong to.

**My output:**
```
uid=1000(elsa) gid=1000(elsa)
```

**Bad result:** If I am using the wrong user account or I am not in the group needed to access a file.

## 3. `groups`

**Checks:** This command shows the groups of my current user.

**My output:**
```
elsa adm dialout cdrom sudo audio dip video plugdev users netdev docker
```

**Bad result:** If the group I need is missing, I may not have permission to access some files.

## 4. `chmod 600 elsakeleko.txt`

**Checks:** This command changes the file permissions so only the owner can read and write it.

**My output after checking with `ls -l`:**
```
-rw------- 1 elsa elsa 0 Dec 6 00:16 elsakeleko.txt
```

**Bad result:** If other users have access to a private file that should only be accessible to its owner.

## 5. `sudo chown elsa:ops2 elsakeleko.txt`

**Checks:** This command changes the file owner and group.

**My output after checking with `ls -l`:**
```
-rw------- 1 elsa ops2 0 Dec 6 00:16 elsakeleko.txt
```

**Bad result:** If the file belongs to the wrong user or group, the intended users may not be able to access it.
