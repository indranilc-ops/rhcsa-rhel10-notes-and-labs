# SELinux: Security Enhanced Linux

- Developed by the National Security Agency (NSA) and other security research organizations like the Secure Computing Corporation (SCC).
- It is a security enhancement module deployed on top of linux.
- It provides additional security on top of the standard file permissions and ACLs.
    - The standard file permissions and ACLs are called Descretionary Access Control (DAC).
    - SELinux uses an access control model called Role Based Access Control (RBAC).
- In the context of SELinux and its RBAC implementation, we have subjects and objects:
    - Subjects = Processes and Users
    - Objects = Resources (files, directories, sockets, etc.)
- SELinux implements RBAC using SELinux policies.
    - A policy is a collection of rules.
    - The policies are assined to processes.
    - A process is allowed to access a resource only if a policy rule allows it.

- SELinux is not a replacement for DAC, but an additional layer of security that runs in conjunction with DAC.
    - DAC rules are checked first.
        - If DAC rules allows access, then SELinux policies are checked.
        - If DAC rules don't allow access, the SELinux policies are not reviewed.
    - So, in order for a process or user to be able to access a resource, like read or edit a file, both DAC rules and a SELinux policy must allow access to that resource, otherwise it's denied.


## BENEFITS OF SELINUX:
- Uses RBAC, which is considered one of the strongest access control models.
- Uses least privilege access for subjects (like users and processes).
    - The concept of least privilege works by allowing a user or process the least amount of access they need to the relevant resources in order for them to perform their task properly.
- Allows process sandboxing.
    - Process sandboxing means that a process runs in its own "area". It does not have access to other processes and their resources (files and directories) unless special permissions are granted. The "area" where a process runs is called its "domain".
- Allows a test of its functionality before implementation.
    - By default, SELinux is in `Enforcing` mode. But we can put it in `Permissive` mode, which allows us to see the effect of enforcing SELinux on our system. In `Permissive` mode, SELinux still logs what it considers security breaches (called AVC denials), but doesn't prevent them. 

Example:
- One of the classic examples is that of an insecure Apache web server. In this scenario, we're considering that SELinux is `disabled`.
    - The Apache web server daemon (`httpd`) by default listens on TCP port 80, and serves web content from the web root, `/var/www/html`.
    - Now, if for example, the web server administrator was lax in their security measures, and the `httpd` process was able to access files and directories outside of the web root, then a malicious actor who is able to gain control of Apache will be able to access these other resources and potentially cause significant damage to the system and/or network (for example, if they were able to perform vertical and/or lateral privilege escalation).

- Now, if SELinux was implemented (enabled and in `Enforcing` mode), we'd be able to place much more stricter controls on what resources `httpd` is allowed to access. We could make it so that `httpd` only has access to the web root directory, and nothing else.
    - This would greatly restrict the amount of harm a malicious actor can do to the system and/or the network if they gained access to the server.


## HOW SELINUX WORKS:
- Think of a user/process as someone with an ID card.
- When they want to access a resource (say they want to enter a particular room), they must be screened by a security guard (SELinux).
- The security guard reads the ID card of the user/process, and then references a rule book which contains rules about who is allowed to access this resource.
    - If there is a rule allowing access, then the user/process is allowed into the room.
    - If there is no rule, then they are denied from entering the room.

### TYPE ENFORCEMENT (TE):
- Type enforcement is a way to secure a system using RBAC.
- Type enforcement assigns labels to both subjects and objects.
    - SELinux policy rules then check the type field in the labels of both subjects and objects to determine whether access is allowed. 

- For example:
    - Let's consider a file called "my_file.txt", whose owner and group owner is "student".
    - Below I've run the commands `ls -l my_file.txt` and `ls -lZ my_file.txt`. The `-Z` flag shows the SELinux security context for a resource, as can be seen in the output of the second command.
```console
ls -l my_file.txt
-rw-r--r--. 1 student student 0 Dec 17 17:05 my_file.txt

ls -lZ my_file.txt
-rw-r--r--. 1 student student unconfined_u:object_r:user_home_t:s0 0 Dec 17 17:05 my_file.txt
```
- There are four items that are specific to SELinux:
    - user (unconfined_u)
    - role (object_r)
    - type (user_home_t)
    - level (s0)
- These four RBAC items are what SELinux uses to determine access control, and they are called the "SELinux security context".
    - This is the "ID card" referred to earlier, and it's also sometimes called security label.

- Now, let's return to our previous example of the Apache web server to see how Type Enforcement works:
    - Once the Apache web server (`httpd`) has been installed and started:
        1. SELinux labels the process. The type label for `httpd` is `httpd_t`.
        2. Because SELinux is running, every file and directory also gets labels (type `ls -Z` to see the SELinux security context for a file). We are specifically concerned with the type field (ending in `_t`) in the labels.
            - Web pages inside `/var/www/html` are labeled `httpd_sys_content_t`.
            - User home directories inside `/home/<username>` are labeled `user_home_t`.
            - Password hashes in `/etc/shadow` are labeled `shadow_t`.
        3. The kernel checks the rules. When a visitor requests a page, or if an attacker gains access to a compromised Apache server and tries to make it read sensitive files, the Linux Kernel checks the Type Enforcement rules before allowing access.
            - Allowed when there is a rule:
                - Action requested by `httpd_t`: Serve `/var/www/html/index.html`
                - Target file and label: `httpd_sys_content_t`
                - Type Enforcement Rule: Yes(`allow httpd_t httpd_sys_content_t:file read;`)
                - Kernel Decision: Allowed
            - Denied when there is no rule:
                - Action requested by `httpd_t`: Read `/etc/shadow`
                - Target file and label: `shadow_t`
                - Type Enforcement Rule: No(Default deny)
                - Kernel Decision: Blocked (even if `httpd` runs as `root`)
            - Denied unless a boolean enables it:
                - Action requested by `httpd_t`: Read `/home/<username>/file.txt`
                - Target file and label: `user_home_t`
                - Type Enforcement Rule: No(Unless a boolean enables it)
                - Kernel Decision: Blocked

### MULTI-LEVEL SECURITY (MLS):
- Multi-Level Security (MLS) adds a hierarchical classification layer on top of Type Enforcement (TE) to strictly control how information flows between different clearance levels.
- MLS enforces the Bell-LaPadula Mandatory Access Control (MAC) security model, which was developed by the US government to impose information confidentiality (prevent data leaks rather than just unauthorized modifications). 
    - MLS is particularly used by government, military, and defence/intelligence agencies. 
        - Just like such organizations have classification levels like "Confidential" or "Top Secret", MLS assigns "Sensitivity" levels from `s0` to `s15` (these can be seen in the last column of the SELinux security context output from `ls -Z`). These levels are assigned to processes (subjects), and are hierarchical: `s0` is the lowest, and `s15` is the higest.
        - Additionally, MLS also assigns "Clearance" levels to files, directories, and ports (objects). "Clearance" levels range from `c0` to `c1023` and are non-hierarchical. "Clearance" levels create compartments within the same "Sensitivity" level to separate information on a "need-to-know" basis (think of them like separate departments within an organization. Two employees from two unrelated departments don't need to know about each others work details, even if they have the same clearance level/designation).
            - A simplified version of MLS, called MCS (Multi-Category Security) uses just the "Clearance" levels (without the "Sensitivity" levels). For example, it keeps everything at `s0` and uses "Clearance" levels (`c0` - `c1023`) to isolate containers (Podman/Docker) and virtual machines (KVM/libvert) from one another.
        - Processes (subjects) can have range,
            - `s0-s2:c1.c5`: cleared from `s0` up to `s2` across categories `c0` through `c5`
        while files (objects) usually have a single assigned level.
            - `s2:c0`
        
- If MLS is enforced, then TE and MLS work together like a "first lock" and "second lock", respectively, on a resource. The subject requesting access must clear both locks in order to be able to access the object.

### SELinux Operational Modes:
- Disabled: SELinux is turned off, and only Discretionary Access Control (DAC) is in use.
- Permissive: SELinux is turned on, but security policy rules are not enforced. Access is allowed even if there is a rule blocking that access, and a log of the event is created.
- Enforced: SELinux is turned on, and all security policy rules are enforced.

### SELinux security contexts:
- This is the four part label that is attached to every file, directory, process, and port on a Linux system that SELinux uses to make access decisions.
- Use `ls -Z` or `ps -eZ` to see the context associated with a file or process, respectively. 
- For example, the SELinux security context for this particular file (`selinux.md`) is
```console
ls -Z selinux.md
unconfined_u:object_r:user_home_t:s0 selinux.md
```    
- Similarly, the security context for the `bash` process is
```console
ps -eZ | grep "bash"
unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 2911 pts/0 00:00:00 bash
unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 3640 pts/1 00:00:00 bash
```
- What each part of the label means:
    - User (_u): Maps a Linux user account to an SELinux user identity to define what roles and levels they can enter.
    - Role (_r): Acts as a bridge between SELinux users and domains (Role-Based Access Control).
    - Type (_t): This is the most important field (SELinux policy rules to determine which subjects can access which objects are done using this field). Defines the domain for processes or the type for files/ports used in Type Enforcement rules.
    - Level (s0/c0): Defines the MLS sensitivity (s0) and MCS categories (c0) used for clearance and container/VM isolation.

### SELinux Policy Types:
- An SELinux Policy Type is the specific pre-built rulebook that determines which processes and users are restricted by SELinux Policy Rules.
    - SELinux operational modes (`enforcing`, `permissive`, and `disabled`) control *whether* rules are enforced. SELinux policy types defines which rules are loaded into the kernel.
- There are 3 main SELinux Policy Types:
    1. Targeted:
        - Package Name: `selinux-policy-targeted`
        - This policy type confines specific system daemons and network services (e.g., `httpd`, `sshd`, `chronyd`), while normal logged-in users run in `unconfined_t`.
        - This is the policy type commonly used in standard production servers.
    2. Minimum:
        - Package Name: `selinux-policy-minimum`
        - This is similar to the Targeted policy type, but a more stripped-down version that loads only the base policy and confines a tiny subset of selected processes.
        - Commonly used in resource-constrained devices and custom minimal setups.
    3. Multi-Level Security (MLS):
        - Package Name: `selinux-policy-mls`
        - This policy type enforces the Bell-LaPadula MAC security model which uses clearance levels (`s0` - `s15`) on top of Type Enforcement, and confines everything, including human users and `root`.
        - Specifically used in systems in classified military, defence, government, or intelligence agencies.

- NOTE: Older linux systems have the `strict` policy. In modern RHEL systems, this has been merged into `targeted`. In order to achieve "strict" behaviour in modern systems, we can map standard Linux users to confined SELinux users like `user_u` or `staff_u` instead of `unconfined_u`.

- Why `targeted` is the default?
    - The `targeted` policy strikes a practical balance between security and usability. 

- How `targeted` works:
    - **Targeted Daemons**: Services exposed to the network or running at boot (like `httpd`, `sshd`, and `NetworkManager`) are placed inside strict domains (like `httpd_t`, `sshd_t`). If a malicious actor compromises Apache, Type Enforcement traps them inside `httpd_t`.
    - **Unconfined Users**: For logged in regular users and `root`, the shell (`bash` or `tcsh`) runs in the `unconfined_t` domain. Processes in the `unconfined_t` domain are not blocked by SELinux rules and fall back to standard Linux permissions (DAC), so SELinux doesn't get in the way of normal system use or administration.

### SELinux Policy rule packages:
- *Policy rules*, also called *allow rules*, are the rules used by SELinux to determine if a subject has access to an object. Policy rules are installed with SELinux and are grouped into packages, also called *modules*.
    - You can find user documentation on your RHEL system in the form of HTML files. To view this documentation, open a browser and type in the following URL: `file:///usr/share/doc/selinux-policy/html/index.html`.
- SELinux Policy rule packages exist at two levels: RPM packages installed via `dnf` that deliver the operating system's baseline rules, and compiled `.pp` (Policy Package) modules loaded into the kernel via `semodule`.
    - Using these levels, SELinux organizes tens of thousands of rules into clean, modular pieces.

    1. OS-Level RPM Packages (installed via `dnf`):
        - On RHEL and distributions like AlmaLinux, the vendor splits SELinux policies and management tools across several RPM packages:
            - `selinux-policy`: Provides shared configuration files, directory structures, and base policy definitions required by any policy type.
            - `selinux-policy-targeted`: The core RPM package containing the pre-compiled rules for the default `targeted` policy (covering services like `httpd`, `sshd`, and `chronyd`, etc.).
            - `selinux-policy-mls`/`selinux-policy-minimum`: Alternative RPM packages installed only if you switch `SELINUXTYPE=` to `mls` or `minimum`.
            - `selinux-policy-devel`: An optional package containing development headers, interfaces, and Makefiles needed if you want to write and compile custom policy rules from scratch.
            - Application-specific policy RPMs: Some third-party or specialized software (such as `container-selinux` for Podman/Docker) ships its own RPM package that drops pre-built SELinux rules onto your system when installed.

    2. Modular `.pp` Policy Packages (Loaded via `semodule`):
        - Inside those RPMs, the policy isn't stored as one monolithic file, it is broken down into hundreds of **Policy Packages** (`.pp` files). Each service or subsystem gets its own module (for example, `apache.pp`, `ssh.pp`, `postfix.pp`).
        - When you install or update `selinux-policy-targeted`, the system takes all active `.pp` modules, combines them with your local customizations (like booleans and custom port labels), and compiles them into a single binary policy file (located at `/etc/selinux/targeted/policy/policy.<version>`) that gets loaded directly into the Linux kernel.
        - **Why Modular** `.pp` Packages Matter:
            - Clean Updates: When Red Hat or AlmaLinux updates the rules for, say Apache, `dnf` replaces `apache.pp` without wiping out your custom local rules.
            - Selective Control: You can list, enable, disable, or remove individual policy modules without touching the rest of the system:
                - **List all loaded modules**: `semodule -l`
                - **Disable a module temporarily**: `semodule -d <module_name>`
                - **Re-enable a module**: `semodule -e <module_name>`
                - **Install a custom `.pp` module**: `semodule -i my_custom_rule.pp`
                - **Remove a custom module**: `semodule -r my_custom_rule`
        
    3. How a Custom `.pp` Package is Built:
        - When an application needs access to the default `selinux-policy-targeted` package blocks, administrators follow a three-file pipeline to build their own `.pp` package:
            1. `.te` (Type Enforcement source): A plain-text file containing the human redeable `allow` rules (often generated using `audit2allow`).
            2. `.mod` (Compiled module): An intermediate binary object created from the `.te` file using `checkmodule`.
            3. `.pp` (Policy Package): The final packaged module created via `semodule_package` (or automatically via `audit2allow -M`), ready to be loaded into the kernel with `semodule -i`.


## Configuring SELinux
- The SELinux configuration file is located at `/etc/selinux/config`. Below is an example of the contents of this file.
```console
cat /etc/selinux/config

# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
# See also:
# https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-selinux/#getting-started-with-selinux-selinux-states-and-modes
#
# NOTE: In earlier Fedora kernel builds, SELINUX=disabled would also
# fully disable SELinux during boot. If you need a system with SELinux
# fully disabled instead of SELinux running with no policy loaded, you
# need to pass selinux=0 to the kernel command line. You can use grubby
# to persistently set the bootloader to boot with selinux=0:
#
#    grubby --update-kernel ALL --args selinux=0
#
# To revert back to SELinux enabled:
#
#    grubby --update-kernel ALL --remove-args selinux
#
SELINUX=enforcing
# SELINUXTYPE= can take one of these three values:
#     targeted - Targeted processes are protected,
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```

### Setting the SELinux mode
- SELinux has the following operational modes: `enforcing`, `permissive`, and `disabled`.
- In modern distributions like RHEL 10 or AlmaLinux 10, the mode is `enforcing` by default.
- Use the `getenforce` and `setenforce` commands to see and change the SELinux operational mode.
    - `setenforce` run without any options will only display the usage menu. Use options `enforcing` or `1` to set the mode to `Enforcing`, or `permissive` or `0` to set it to `Permissive`.
    - NOTE: the `setenforce` command only changes the mode temporarily. This method doesn't persist across reboots. In order to make the change persistent, edit the `SELINUX=` value in the `/etc/selinux/config` file.
    - NOTE: `setenforce` can't be used to change the mode to `disabled`. This has to be done in the `/etc/selinux/config` file.
```console
# See the current operational mode
getenforce
Enforcing

# setenforce usage
setenforce
usage:  setenforce [ Enforcing | Permissive | 1 | 0 ]

# Change the operational mode to Permissive
sudo setenforce permissive
[sudo] password for student: 
getenforce
Permissive

# Change it back to Enforcing
sudo setenforce 1
getenforce
Enforcing
```

- The `sestatus` command shows both the current mode and the mode set in the configuration file.
```console
sestatus
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing   # <---
Mode from config file:          enforcing   # <---
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      33
```

- NOTE: If the operation mode on your system is `disabled`, then it's best to make the change in the configuration file and then reboot the system. When SELinux is turned on (from `disabled` to either `enforcing` or `permissive`) SELinux must assign security contexts across the entire filesystem. So doing this using `setenforce` can cause your system to hang.
- NOTE: Rebooting after changing from `disabled` to either `enforcing` or `permissive` can take a long time for the filesystem to be relabeled. 

### Setting the SELinux policy type
- SELinux has the following policy types: `targeted`, `mls`, and `minimum`.
- This setting determines whether SELinux enforces TE, MLS, or a base package.
- To see and/or change the policy type, edit the `/etc/selinux/config` file (the `SELINUXTYPE=` field at the end of the file).
```console
cat /etc/selinux/config

###
SELINUX=enforcing
# SELINUXTYPE= can take one of these three values:
#     targeted - Targeted processes are protected,
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted    # <--- policy type in effect
```

- To see the installed and available SELinux policy packages for your distribution, run `dnf list "selinux-policy*"`.
```console
dnf list "selinux-policy*"
AlmaLinux 10 - AppStream                                                                                                                                                                                              2.2 MB/s | 3.1 MB     00:01    
AlmaLinux 10 - BaseOS                                                                                                                                                                                                 9.6 MB/s |  18 MB     00:01    
AlmaLinux 10 - CRB                                                                                                                                                                                                    247 kB/s | 818 kB     00:03    
AlmaLinux 10 - Extras                                                                                                                                                                                                  12 kB/s |  16 kB     00:01    
Installed Packages
selinux-policy.noarch                                                                                                          42.1.27-2.el10_3.2                                                                                            @anaconda
selinux-policy-targeted.noarch                                                                                                 42.1.27-2.el10_3.2                                                                                            @anaconda
Available Packages
selinux-policy-devel.noarch                                                                                                    42.1.27-2.el10_3.2                                                                                            appstream
selinux-policy-doc.noarch                                                                                                      42.1.27-2.el10_3.2                                                                                            baseos   
selinux-policy-extra.noarch                                                                                                    42.1.27-2.el10_3.2                                                                                            crb      
selinux-policy-mls.noarch                                                                                                      42.1.27-2.el10_3.2                                                                                            baseos   
selinux-policy-mls-extra.noarch                                                                                                42.1.27-2.el10_3.2                                                                                            crb      
selinux-policy-sandbox.noarch                                                                                                  42.1.27-2.el10_3.2                                                                                            baseos   
selinux-policy-targeted-extra.noarch                                                                                           42.1.27-2.el10_3.2                                                                                            crb      
```

- NOTE: Since RHEL 9 (and AlmaLinux 9), Red Hat and AlmaLinux dropped `selinux-policy-minimum` from the default `BaseOS` and `AppStream` repositories and removed `minimum` from the `/etc/selinux/config` comments.

### Managing SELinux security contexts
- SELinux security contexts (security labels) are what allows SELinux to determine which subjects are allowed to access which objects.
- Use the `secon` command to see the security context for processes and files.
    - The following flags can be used with this command:
        - `-u`: user of the security context
        - `-r`: role of the security context
        - `-t`: type of the security context
        - `-s`: sensitivity level of the security context
        - `-c`: clearance level of the security context
        - `-m`: security and clearance level of the security context as an MLS range

- If you run `secon` without any arguments, it shows the current running process' security context. To see another process, use the `-p` option along with the process ID.
```console
secon
user: unconfined_u
role: unconfined_r
type: unconfined_t
sensitivity: s0
clearance: s0:c0.c1023
mls-range: s0-s0:c0.c1023

# with flags
secon -urt
user: unconfined_u
role: unconfined_r
type: unconfined_t

# for a different process (systemd in this case)
secon -urt -p 1
user: system_u
role: system_r
type: init_t
```

- To see a file's security context, use the `-f` option and the file name.
```console
secon -urt -f /etc/passwd
user: system_u
role: object_r
type: passwd_file_t
```

#### Managing the user security context
- To see a mapping of every system login user ID to SELinux user ID, use the `semanage login -l` command.
    - If a user login ID is not listed, then it uses the "default" login mapping (`__default__`).
```console
sudo semanage login -l
[sudo] password for student: 

Login Name           SELinux User         MLS/MCS Range        Service

__default__          unconfined_u         s0-s0:c0.c1023       *
root                 unconfined_u         s0-s0:c0.c1023       *
```

- To see SELinux users and their associated roles, use the `semanage user -l` command. Below is a display of a partial output of this command.
```console
sudo semanage user -l

                Labeling   MLS/       MLS/                          
SELinux User    Prefix     MCS Level  MCS Range                      SELinux Roles

guest_u         user       s0         s0                             guest_r
...
user_u          user       s0         s0                             user_r
xguest_u        user       s0         s0                             xguest_r
```

#### Managing the file security context
- Labeling files is critical to maintaining proper access control to each file's data.
- SELinux sets file security labels upon installation, and upon reboot when switching from `disabled` to either `enforcing` or `permissive`.
- To see the security context (label) of a file, use the `ls -Z` command.
```console
ls -Z /etc/passwd
system_u:object_r:passwd_file_t:s0 /etc/passwd
```

- The following commands can be used to manage file security context labels:
    - `chcat`: change a file's security context label's category
    - `chcon`: change a file's security context label
    - `fixfiles`: calls the `setfiles`/`restorecon` utility
    - `setfiles`: verify and/or correct security context labels. It can be run for file label verification and/or relabeling files when adding a new policy module to the system.
    - `restorecon`: does the same thing as `setfiles` utility, but has a different interface. 

In the following example, `chcon` is used to change the SELinux user associated with `my_file.txt` from `unconfined_u` to `system_u`.
```console
# Original security label
ls -Z my_file.txt
unconfined_u:object_r:user_home_t:s0 my_file.txt

# Changing the security context
chcon -u system_u my_file.txt

# New security context
ls -Z my_file.txt
system_u:object_r:user_home_t:s0 my_file.txt
```

- NOTE: `fixfiles`, `setfiles`, and `restorecon` are essentially the same utility. However, `restorecon` is the popular choice to use when fixing files' labels.

- To restore the original label, use `restorecon`.
    - NOTE: The `restorecon` utility is primarily used to fix the type field of the label. Running `restorecon` without any options to fix the user field sometimes doesn't work. In such a case, use the `-F` flag to force this change. See the examples below.
```console
# Label is unchanged
restorecon my_file.txt
ls -Z my_file.txt
system_u:object_r:user_home_t:s0 my_file.txt

# Force restore with "-F"
restorecon -F my_file.txt
ls -Z my_file.txt
unconfined_u:object_r:user_home_t:s0 my_file.txt    # <--- original security context restored
```

- NOTE: If using even `restorecon -F <file_name>` doesn't work, use `chcon -u <SELinux_user> <file_name>` to restore the file's security context.

#### Managing the process security context
- A process' security context depends on two thing:
    1. If the process was started at boot by `systemd`.
    2. Which user or parent process started this process.
- For example, `systemd` is the mother of all processes on modern Linux systems (previously is was `init`). 
    - When the system boots, `systemd` starts a number of daemons and processes, like `httpd` for example.
    - If there is a SELinux policy written specifically for that daemon, then the security context is assigned accordingly.
        - As such, the `httpd` daemon gets the security context type label of `httpd_t`.
    - If no policy exists for a process, then it is assigned a default type, `unconfined_t`.
- For processes started by users or other processes at any other time while the system is running, that process inherits the security context of the user or the parent process that started it.

- There are a couple of commands we can use to change the security contexts under which a program is run:
    - **`runcon`**: Run the program using options to determine the user, role, and type (aka domain).
    - **`sandbox`**: Run the program within a tightly controlled domain (aka sandbox).
- NOTE: Using `runcon` can cause several problems, so use it with caution. However, `sandbox` offers a great deal of protection. It allows flexibility in testing out new programs on your Linux system. 

### Managing SELinux policy rule packages
- Policy rules are the rules used by SELinux to determine whether a subject has access to an object.
- They are grouped into packages, also called modules, and are installed with SELinux.
- To view all the modules on your system, use the `semodule -l` command. It lists all of the policy modules along with their current version number.
```console
# Example output "semodule -l". The output has been cropped for brevity.
sudo semodule -l
[sudo] password for student: 
abrt
accountsd
acct
...
xserver
zarafa
zoneminder
zosremote
```

- Several tools can help you manage and even create your own policy modules.
#### SELinux Policy Package Tools
- **`audit2allow`**: Generates policy `allow`/`dontaudit` rules from logs of denied operations
- **`audit2why`**: Generates a description of why the access was denied from logs of denied operations
- **`checkmodule`**: Compiles policy modules
- **`checkpolicy`**: Compiles SELinux policies
- **`load_policy`**: Loads new policies into the kernel
- **`semodule_expand`**: Expands a policy module package
- **`semodule_link`**: Links policy module packages together
- **`semodule_package`**: Creates a policy module package
- Managing SELinux policy packages is beyong the scope of this lesson, and as such, further details have been omitted. You can learn more by performing your own research online.

### Managing SELinux via Booleans
- SELinux policy rule writing and module creation is a complicated process, which if not done correctly can leave a Linux system's security in a compromised state.
- So, instead of dealing with such an arduous process, we use SELinux `booleans` to modify parts of existing rules.
    - A SELinux `boolean` is like a toggle switch that toggles a setting on or off.
    - `booleans` allow us to change parts of SELinux policy rules without any knowledge of policy writing.
    - Changes made by using `booleans` can be done without a system reboot.
- To see a list of all the current Booleans used in SELinux, use the `getsebool -a` command. See the example below.
```console
# For the sake of brevity, this is just a portion of the whole output
getsebool -a
abrt_anon_write --> off
abrt_handle_event --> on
...
xserver_object_manager --> off
zoneminder_run_sudo --> off
```

- To see a specific policy that can be modified by a Boolean, use the policy name with `getsebool`.
```console
getsebool httpd_can_connect_ftp
httpd_can_connect_ftp --> off
```

- To toggle a policy, use the `setsebool` command.
    - Changes made this way are temporary, and the system goes back to the original setting after a reboot.
    - To make the change permanent, use the `-P` option with `setsebool`.
- The `setsebool` command has six settings:
    - Three for turning a policy on: `on`, `1`, or `true`
    - Three for turning a policy off: `off`, `0`, or `false`
- Example:
    - In some situations, it's not a good security practice to allow users to execute programs from their home directories.
    - This particular setting is handled by the `user_exec_content` boolean.
    - By default, it's turned on, and here we'll use `setsebool` with the `-P` option to turn it off permanently (the new setting will persist across reboots).
```console
# On by default
getsebool user_exec_content
user_exec_content --> on

# Turn it off and make the setting permanent
sudo setsebool -P user_exec_content off
[sudo] password for student: 

# New setting
getsebool user_exec_content
user_exec_content --> off
```

- NOTE: There is also a GUI configuration tool for SELinux. Install it using `dnf install policycoreutils-gui`, and launch it using `system-config-selinux`.


## Monitoring and Troubleshooting SELinux
- SELinux is another tool for monitoring your system.
- It logs all access denials, which can be used to determine if an attack is being attempted.
- These same SELinux log files are also useful in troubleshooting SELinux problems.

### Understanding SELinux logging
- SELinux uses a cache called *Access Vector Cache (AVC)* when reviewing policy rules for particular security contexts.
- When access is denied, called an AVC denial, a denial message is put into a log file.
    - Where these denial messages are logged depends upon the status of the `auditd` and `rsyslogd` daemons:
        - If the `auditd` daemon is running, the denial messages are logged to `/var/log/audit/audit.log`.
        - If `auditd` is not running, but the `rsyslogd` daemon is running, the denial messages are logged to `/var/log/messages`.
        - If both `auditd` and `rsyslogd` are running, and you have the `setroubleshootd` daemon on your system, denial messages are sent to both `audit.log` and `messages` log files.
    - NOTE: denial information in the `messages` log file is put into a more understandable format by the `setroubleshootd` daemon.

#### Reviewing SELinux messages in the audit log
- To quickly see if any AVC denials have been logged to `/var/log/audit/audit.log`, use the `aureport`, and use `grep` to search for AVCs.
```console
sudo aureport | grep AVC
[sudo] password for student: 
Number of AVC's: 0
```

- Currently, there are no AVC denials on this system, so let's generate one on purpose to see how SELinux logging works.
    - To do so, we're going to trigger a classic `httpd_t` context mismatch. See the commands executed below.
```console
# Create a .html file in the student user's home directory and view its security context
echo "SELinux denial test" > ~/denial_test.html
ls -Z denial_test.html
unconfined_u:object_r:user_home_t:s0 denial_test.html   # <--- type is user_home_t

# Use "mv" to move this file into /var/www/html (mv preserves the original security context)
sudo mv ~/denial_test.html /var/www/html/
[sudo] password for student: 
ls -Z /var/www/html/denial_test.html
unconfined_u:object_r:user_home_t:s0 /var/www/html/denial_test.html     # <--- type is unchanged

# Request the page with "curl" to trigger the denial
# Because there is no rule to allow httpd_t to read user_home_t, we'll get a "403 Forbidden" error
curl http://localhost/denial_test.html
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>403 Forbidden</title>    # <---
</head><body>
<h1>Forbidden</h1>  # <---
<p>You don't have permission to access this resource.</p>   # <---
</body></html>
```

- Now we can see that an AVC denial message has been logged.
- See the commands below for how to review the denial message.
```console
sudo aureport | grep AVC
Number of AVC's: 1

# grep the log entry from audit.log
sudo grep "denied" /var/log/audit/audit.log
type=AVC msg=audit(1798452267.155:332): avc:  denied  { read } for  pid=2959 comm="httpd" name="denial_test.html" dev="dm-0" ino=2845447 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0

# We can also filter the search with ausearch
sudo ausearch -m AVC -ts recent
----
time->Mon Dec 28 15:34:27 2026
type=PROCTITLE msg=audit(1798452267.155:332): proctitle=2F7573722F7362696E2F6874747064002D44464F524547524F554E44
type=SYSCALL msg=audit(1798452267.155:332): arch=c000003e syscall=257 success=no exit=-13 a0=ffffff9c a1=7fc0f0004bf8 a2=80000 a3=0 items=0 ppid=1198 pid=2959 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm="httpd" exe="/usr/sbin/httpd" subj=system_u:system_r:httpd_t:s0 key=(null)
type=AVC msg=audit(1798452267.155:332): avc:  denied  { read } for  pid=2959 comm="httpd" name="denial_test.html" dev="dm-0" ino=2845447 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0
```

- We can see information like who was attempting access, along with their security context when attempting it. Look for these key words in an AVC denial message:
    - `type=AVC`
    - `avc: denied`
    - `comm="httpd"`
    - `name="denial_test.html"`
- NOTE: If the file we were trying to access was in a different location (outside `/var/www/html`), we'd see `path=/path/to/file` instead of `name=`.

#### Reviewing SELinux messages in the messages log
- You can run the `journalctl` command to check for AVC denial log messages as well.
    - Within each log message is an AVC message that you can view to get information about that AVC denial.
```console
sudo journalctl | grep AVC
[sudo] password for student: 
Dec 28 15:40:39 almalinux-rh-server-a.example.com sudo[5046]:  student : TTY=pts/1 ; PWD=/home/student ; USER=root ; COMMAND=/sbin/ausearch -m AVC -ts recent
```

- Since we know that there are AVC denials, we can pass the entire `/var/log/audit/audit.log` file to `sealert` to step through the issues.
```console
# Using sealert -a /var/log/audit/audit.log
sudo sealert -a /var/log/audit/audit.log
[sudo] password for student: 
100% done
found 1 alerts in /var/log/audit/audit.log
--------------------------------------------------------------------------------

SELinux is preventing /usr/sbin/httpd from read access on the file denial_test.html.

*****  Plugin catchall_boolean (89.3 confidence) suggests   ******************

If you want to allow httpd to read user content
Then you must tell SELinux about this by enabling the 'httpd_read_user_content' boolean.

Do
setsebool -P httpd_read_user_content 1

*****  Plugin catchall (11.6 confidence) suggests   **************************

If you believe that httpd should be allowed read access on the denial_test.html file by default.
Then 
    You should report this as a bug.

    If you are certain this access is legitimate and not an intrusion attempt, you
    can generate a local policy module to allow it.
    Custom policy modules are not supported as they may weaken the system policy and expose the system to security vulnerabilities.
    
Do
# ausearch -c 'httpd' --raw | audit2allow -M my-httpd
# semodule -X 300 -i my-httpd.pp


Additional Information:
Source Context                system_u:system_r:httpd_t:s0
Target Context                unconfined_u:object_r:user_home_t:s0
Target Objects                denial_test.html [ file ]
Source                        httpd
Source Path                   /usr/sbin/httpd
Port                          <Unknown>
Host                          <Unknown>
Source RPM Packages           httpd-core-2.4.63-20.el10_3.1.x86_64
Target RPM Packages           
SELinux Policy RPM            selinux-policy-targeted-42.1.27-2.el10_3.2.noarch
Local Policy RPM              selinux-policy-targeted-42.1.27-2.el10_3.2.noarch
Selinux Enabled               True
Policy Type                   targeted
Enforcing Mode                Enforcing
Host Name                     almalinux-rh-server-a.example.com
Platform                      Linux almalinux-rh-server-a.example.com
                              6.12.0-264.28.1.el10_3.x86_64 #1 SMP
                              PREEMPT_DYNAMIC Fri Dec 18 04:43:33 EST 2026
                              x86_64
Alert Count                   1
First Seen                    2026-12-28 15:34:27 IST
Last Seen                     2026-12-28 15:34:27 IST
Local ID                      f1257362-2473-405e-b1d6-8e4777ba81b0

Raw Audit Messages
type=AVC msg=audit(1798452267.155:332): avc:  denied  { read } for  pid=2959 comm="httpd" name="denial_test.html" dev="dm-0" ino=2845447 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0


type=SYSCALL msg=audit(1798452267.155:332): arch=x86_64 syscall=openat success=no exit=EACCES a0=ffffff9c a1=7fc0f0004bf8 a2=80000 a3=0 items=0 ppid=1198 pid=2959 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm=httpd exe=/usr/sbin/httpd subj=system_u:system_r:httpd_t:s0 key=(null)ARCH=x86_64 SYSCALL=openat AUID=unset UID=apache GID=apache EUID=apache SUID=apache FSUID=apache EGID=apache SGID=apache FSGID=apache

Hash: httpd,httpd_t,user_home_t,file,read
```

- We can also read the `/var/log/messages` file, find the summary line pointing us to the exact `sealert -l <UUID>` command, and then run that to see the issue.
```console
# Finding the summary line in /var/log/messages and running sealert -l with the specific UUID
sudo cat /var/log/messages | grep "sealert -l"
Dec 28 15:34:28 almalinux-rh-server-a setroubleshoot[4718]: SELinux is preventing /usr/sbin/httpd from read access on the file denial_test.html. For complete SELinux messages run: sealert -l d236a5af-2ce9-466c-a31a-69e6828096dd

sudo sealert -l d236a5af-2ce9-466c-a31a-69e6828096dd
SELinux is preventing /usr/sbin/httpd from read access on the file denial_test.html.

*****  Plugin catchall_boolean (89.3 confidence) suggests   ******************

If you want to allow httpd to read user content
Then you must tell SELinux about this by enabling the 'httpd_read_user_content' boolean.

Do
setsebool -P httpd_read_user_content 1

*****  Plugin catchall (11.6 confidence) suggests   **************************

If you believe that httpd should be allowed read access on the denial_test.html file by default.
Then 
    You should report this as a bug.

    If you are certain this access is legitimate and not an intrusion attempt, you
    can generate a local policy module to allow it.
    Custom policy modules are not supported as they may weaken the system policy and expose the system to security vulnerabilities.
    
Do
# ausearch -c 'httpd' --raw | audit2allow -M my-httpd
# semodule -X 300 -i my-httpd.pp


Additional Information:
Source Context                system_u:system_r:httpd_t:s0
Target Context                unconfined_u:object_r:user_home_t:s0
Target Objects                denial_test.html [ file ]
Source                        httpd
Source Path                   /usr/sbin/httpd
Port                          <Unknown>
Host                          almalinux-rh-server-a.example.com
Source RPM Packages           httpd-core-2.4.63-20.el10_3.1.x86_64
Target RPM Packages           
SELinux Policy RPM            selinux-policy-targeted-42.1.27-2.el10_3.2.noarch
Local Policy RPM              selinux-policy-targeted-42.1.27-2.el10_3.2.noarch
Selinux Enabled               True
Policy Type                   targeted
Enforcing Mode                Enforcing
Host Name                     almalinux-rh-server-a.example.com
Platform                      Linux almalinux-rh-server-a.example.com
                              6.12.0-264.28.1.el10_3.x86_64 #1 SMP
                              PREEMPT_DYNAMIC Fri Dec 18 04:43:33 EST 2026
                              x86_64
Alert Count                   1
First Seen                    2026-12-28 15:34:27 IST
Last Seen                     2026-12-28 15:34:27 IST
Local ID                      d236a5af-2ce9-466c-a31a-69e6828096dd

Raw Audit Messages
type=AVC msg=audit(1798452267.155:332): avc:  denied  { read } for  pid=2959 comm="httpd" name="denial_test.html" dev="dm-0" ino=2845447 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0


type=SYSCALL msg=audit(1798452267.155:332): arch=x86_64 syscall=openat success=no exit=EACCES a0=ffffff9c a1=7fc0f0004bf8 a2=80000 a3=0 items=0 ppid=1198 pid=2959 auid=4294967295 uid=48 gid=48 euid=48 suid=48 fsuid=48 egid=48 sgid=48 fsgid=48 tty=(none) ses=4294967295 comm=httpd exe=/usr/sbin/httpd subj=system_u:system_r:httpd_t:s0 key=(null)

Hash: httpd,httpd_t,user_home_t,file,read
```

- If you want to allow access by the `httpd` service to the content in the `denial_test.html` file, run the `ausearch` and `semodule` commands shown in the output. This creates and applies a new SELinux policy to allow access to the content, provided there are no other permission problems.


### Troubleshooting SELinux logging
- If you don't find any AVC denial logs when access is being denied by SELinux, it could be that the specific daemons needed for logging to happen are not running.
- Check to see if `auditd`, `rsyslogd`, and `setroubleshootd` are running.
    - For example, use `systemctl status auditd.service` to check that `auditd` is running.
```console
sudo systemctl status auditd.service
[sudo] password for student: 
● auditd.service - Security Audit Logging Service
     Loaded: loaded (/usr/lib/systemd/system/auditd.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-28 15:15:26 IST; 1h 12min ago
 Invocation: 8ebb6aa42b194313a95b58f5b65cdb88
       Docs: man:auditd(8)
             https://github.com/linux-audit/audit-documentation
    Process: 4321 ExecStart=/usr/sbin/auditd (code=exited, status=0/SUCCESS)
   Main PID: 4322 (auditd)
      Tasks: 4 (limit: 22758)
     Memory: 1.9M (peak: 2.2M)
        CPU: 25ms
     CGroup: /system.slice/auditd.service
             ├─4322 /usr/sbin/auditd
             └─4324 /usr/sbin/sedispatch

Dec 28 15:15:26 almalinux-rh-server-a.example.com systemd[1]: Starting auditd.service - Security Audit Logging Service...
Dec 28 15:15:26 almalinux-rh-server-a.example.com auditd[4322]: audit dispatcher initialized with q_depth=2000 and 1 active plugins
Dec 28 15:15:26 almalinux-rh-server-a.example.com auditd[4322]: Init complete, auditd 4.2.1 listening for events (startup state enable)
Dec 28 15:15:26 almalinux-rh-server-a.example.com systemd[1]: Started auditd.service - Security Audit Logging Service.
```

### Troubleshooting commong SELinux problems
- It's often easy to overlook the obvious. Before diving into troubleshooting SELinux whenever access is denied, always make sure the DAC permissions are correctly set.
- The following are regular items that can cause problems with SELinux, and how to fix them:
#### Using a nonstandard directory for a service
- The standard location for files served by `httpd` is `/var/www/html`.
- Let's say for example, that you want to use a nonstandard location, like `/new_web_dir/www/html`
- You must let SELinux know that you want the `http` service to be able to access the files within `/new_web_dir/www/html`, otherwise this legitimate access will be denied.
- Use the `semanage` and `restorecon` commands to do this.
```console
# Create a new web root location
sudo mkdir -p /new_web_dir/www/html

# Set the proper security context for the new web root
sudo semanage fcontext -a -t httpd_sys_content_t "/new_web_dir/www/html(/.*)?"
File context for /new_web_dir/www/html(/.*)? already defined, modifying instead
sudo restorecon -R -v /new_web_dir/www/html/
Relabeled /new_web_dir/www/html from unconfined_u:object_r:default_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0

# See the newly assigned security context for the new web root
ls -ldZ /new_web_dir/www/html/
drwxr-xr-x. 2 root root unconfined_u:object_r:httpd_sys_content_t:s0 6 Dec 28 16:52 /new_web_dir/www/html/
```

#### Using a non standard port for a service.
- Similar to the previous example, we may want to run a well known service on a nonstandard port.
    - For example, we may decide to run `sshd` on TCP port 47347 for security reasons.
- We need to tell SELinux of this change, or else the service will fail to start.
- See the below commands for how this is accomplished.
```console
# find the security context type for sshd
sudo semanage port -l | grep ssh
[sudo] password for student: 
ssh_port_t                     tcp      22

# Add the correct security context type to port 47347 and confirm this
sudo semanage port -a -t ssh_port_t -p tcp 47347
sudo semanage port -l | grep ssh
ssh_port_t                     tcp      47347, 22   # <--- the new port has been assigned the correct security context type
```

- Now we need to add the new port to `firewalld` and edit `/etc/ssh/sshd_config` with the same information.
```console
# Add the port to firewalld
sudo firewall-cmd --add-port=47347/tcp --permanent
success
sudo firewall-cmd --reload
success
sudo firewall-cmd --list-ports
47347/tcp   # <--- new port added to firewalld

# Drop a clean override file into /etc/ssh/sshd_config.d/ for the new port
echo "Port 47347" | sudo tee /etc/ssh/sshd_config.d/99-custom-port.conf
[sudo] password for student: 
Port 47347

# Test the ssh configuration syntax and restart the sshd service
sudo sshd -t
sudo systemctl restart sshd.service

# Confirm that sshd is actively listening on port 47347
sudo ss -tlnp | grep sshd
LISTEN 0      128          0.0.0.0:47347      0.0.0.0:*    users:(("sshd",pid=7176,fd=7))
LISTEN 0      128             [::]:47347         [::]:*    users:(("sshd",pid=7176,fd=8))
```

#### Moving files and losing security context labels
- Let's say we create a file inside our home directory that we want to be accessible via `httpd`. We would need to put this file inside the `/var/www/html` directory (provided we don't want to set a boolean to have it be accessible from our home directory).
- How we move this file to `/var/www/html` determines its security context.
    - If we use `cp`, Linux essentially creates a new file and copies the contents of the original, and this new file inherits the security context of the parent directory where it was created, which would be that of `/var/www/html` in this case (`httpd_sys_content_t`).
    - If we use `mv` however, the file will retain it's original security context even after the move (`user_home_t` in this case).
- The mismatched labels would then result in AVC denials.
- Thankfully, this can be easily fixed using `restorecon`.
    - Run `restorecon -R <filename>` to fix the file's security context.

#### Booleans set incorrectly
- Incorrectly set booleans can result in AVC denials in our logs.
- Let's say, for example, that you're system's scripts are no longer able to connect out to the network.
    - The reason behind this could be an incorrectly set boolean, which in this case would be `httpd_can_network_connect`, which is turned off.
```console
sudo getsebool -a | grep "httpd_can_network_connect"
httpd_can_network_connect --> off   # <--- turned off
httpd_can_network_connect_cobbler --> off
httpd_can_network_connect_db --> off
```

- We can fix this by turning this boolean on.
```console
# Turn the boolean on
sudo setsebool -P httpd_can_network_connect on

# Confirm the change
sudo getsebool -a | grep "httpd_can_network_connect"
httpd_can_network_connect --> on    # <--- now it's turned on
httpd_can_network_connect_cobbler --> off
httpd_can_network_connect_db --> off
```
- Now our scripts should be able to connect out to the network.


## Obtaining More Information on SELinux
- The following additional sources of information are useful for managing SELinux on your Linux system:
    - **Your system's man pages**: Run `man -k selinux` to find all the various man pages for all the SELinux utilities currently installed on your system.
    - **The Red Hat Enterprise Linux Manuals**: Visit `http://docs.redhat.com`.
    - **The Fedora Project SELinux Guide**: Visit `http://docs.fedoraproject.org`. NOTE: the guide may not be fully up to date.
    - **SELinux Project Wiki**: Visit `http://selinuxproject.org`.

