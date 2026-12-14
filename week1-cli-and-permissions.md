# Week 1: Core CLI Fluency, Users & Permissions

## Day 1: Shell Basics & Documentation Tools (Dec 7, 2026)

### Key Concepts
* **Execution Flow:** User -> Shell (CLI) -> Linux Kernel -> Hardware.
* **Shell Prompts:** `$` indicates a normal user; `#` indicates the `root` superuser.
* **Command Syntax:** `command [options] [arguments]` (e.g., `ls -l /home/student`).

### Essential Commands Practiced
* **`cat /etc/shells`:** Lists all valid login shells installed on the system.
* **`chsh -s /bin/bash`:** Changes a user's default login shell (always verify the shell exists in `/etc/shells` first).
* **`which <cmd>`:** Shows the full path to an executable found in `$PATH`.
* **`type <cmd>`:** Identifies whether a command is a shell builtin, alias, function, or external binary.
* **`man <cmd>` / `man -k <keyword>`:** Opens full manual pages or searches man page descriptions by keyword.
* **`<cmd> --help` / `info <cmd>`:** Displays quick option summaries or structured Indo documentation.
* **Pipes (`|`):** Sends the standard output of one command into the standard input of the next (e.g., `ls -l /etc | grep "\.conf$"`).


## Day 2 & 3: Links, Shell Expansions, Users, Groups & sudo (Dec 8-9, 2026)

### Hard Links vs. Symbolic Links
* **Hard Link (`ln target link`):** Shares the same inode (`ls -il`) and increments the link count; data survives if the original filename is deleted.
* **Hard Link Limits:** Cannot span filesystems and cannot point to directories.
* **Symbolic Link (`ln -s target link`):** Points to a path, not an inode; works on directories, breaks if the target dissapears, and recovers if that path is recreated.

### Shell Expansions & Quoting
* **Globbing:** `*` (any string), `?` (one character), `[ab]*` (character set), `[!a]*` (negated set), `[[:alpha:]]*` (POSIX class).
* **Brace Expansion:** Expands before commands run (e.g., `touch file{1..3}.txt`).
* **Quoting:** Single quotes (`'$NAME'`) keeps everything literal; double quotes (`"$NAME"`, `"$(PWD)"`) allows variable and command expansion while preserving spaces.

### Users, Groups & Membership Lookups
* **`usermod -aG` vs. `usermod -G`:** Always use `-aG` to append supplementary groups; `-G` alone replaces existing supplementary groups.
* **`usermod -g` / `-m -d`:** `-g` changes primary GID; `-m -d` moves home directory contents to a new path.
* **`userdel -r`:** Removes the home directory and mail spool too, though it leaves a user's private group behind if you changed their primary group (`groupdel` cleans it up).
* **Where memberships live:** Primary GID is field 4 of `/etc/passwd`; `getent group <name>` only lists supplementary members from `/etc/group`. `id <user>` combines both.
* **`su` vs. `su -`:** Always prefer `su - <user>` so `$HOME`, `$PATH`, and the working directory reset to a login shell.

### Privilege Escalation (`sudo`)
* **`wheel` vs `/etc/sudoers.d/`:** `%wheel ALL=(ALL) ALL` grants full admin access. For limited commands, keep the user out of `wheel` and add a drop-in file instead (e.g., `/etc/sudoers.d/<name>`).
* **Edit safely:** Use `visudo -f /etc/sudoers.d/<name>` (never `vim` directly) and check full binary paths with `which` (the paths to the commands you're allowing a user to run via thier drop-in sudoers file).
* **Cleanup:** `userdel` does not remove `/etc/sudoers.d/<name>`; delete orphaned drop-in files manually.

```bash
# Hard vs. symbolic link check
ln files/linux.txt backup/linux_backup.txt
ln -s files/network.txt network_link.txt
ls -il files backup

# Groups, users, and non-destructive supplementary group updates
sudo groupadd -g 5000 webops
sudo groupadd -g 5001 auditors
sudo useradd anil
sudo useradd -u 4601 priya
sudo usermod -aG webops anil
sudo usermod -aG webops priya
sudo usermod -aG auditors priya
id anil priya
awk -F: '\$4 == 100 {print \$1}' /etc/passwd    # two existing users have a primary group of gid=100(users)

# Granular sudo rule (host=(run-as) full-command-paths)
sudo visudo -f /etc/sudoers.d/anil
# anil  ALL=(ALL)   /usr/bin/id, /usr/bin/systemctl status sshd.service
```

## Day 4: Groups, Password Aging, Locking & Basic Permissions (December 12, 2026)

### Groups
* `groupadd -g <gid>` sets a GID; `groupadd -r` creates a system group.
* `groupmod -n <new> <old>` renames a group; `groupmod -g <gid>` changes its GID.
* `groupmod -aU <user> <group>` appends a member without wiping existing ones.
* `newgrp <group>` opens a subshell with that active primary group (`exit` leaves it).
* `groupdel` fails while any user still has that group as their primary GID.

### Password Aging & Account State
* `chage -l <user>` shows aging; `passwd -S <user>` gives a one-line status (`P` set, `L` locked).
* `chage` flags: `-m` min days, `-M` max days `-W` warn, `-I` inactive grace, `-E` account expiry (`YYYY-MM-DD`).
* `chage -d 0 <user>` forces a password change at next login.
* `usermod -L` only locks the password (SSH keys still work); add `-s /sbin/nologin` and/or `-e <date>` to disable login.

### Permissions & Ownership
* Symbolic `chmod`: `[ugoa][+-=][rwxX]`. Capital `X` sets `x` on directories and already-executable files only.
* `chown user:group <path>` sets both; `chown :group <path>` or `chgrp group <path>` changes group only.

```bash
sudo groupadd -g 6000 qa
sudo groupmod -n qa_team qa
sudo useradd meera
sudo useradd dev1
sudo chage -m 1 -M 60 -W 7 -I 10 -E 2027-03-31 meera
sudo chage -d 0 dev1
sudo usermod -L -s /sbin/nologin meera
sudo chown -R :qa_team /srv/perm_drill
sudo chmod -R g+rwX /srv/perm_drill
```
