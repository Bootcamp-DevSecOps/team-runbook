# Runbook (example): "Am I logged in on the right machine?"

Author: trainer. Use the same structure for your page.

## 1. `whoami`
- **Checks:** which user I am right now.
- **My output:**
  ```
  student
  ```
- **Bad result:** `root` when I did not plan to be root: I can break the system by mistake.

## 2. `pwd`
- **Checks:** which folder I am in.
- **My output:**
  ```
  /home/student/team-runbook
  ```
- **Bad result:** I am in `/` or `/etc` and I am about to delete files.

## 3. `ls -l`
- **Checks:** the files here, their owner and their rights.
- **My output:**
  ```
  -rw-r--r-- 1 student student 120 Dec  2 20:10 README.md
  ```
- **Bad result:** the owner is `root`: I cannot edit the file without `sudo`.

## 4. `ip a`
- **Checks:** the IP address of the machine.
- **My output:**
  ```
  2: eth0: ... inet 192.168.1.20/24 ...
  ```
- **Bad result:** no `inet` line on `eth0`: the machine has no network.
