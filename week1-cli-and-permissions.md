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
