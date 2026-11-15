# Lesson 4: Users, Permissions, and Software Packages

**Level:** Beginner\
**Estimated time:** 90 minutes

## 1. Learning objectives

By the end of this lesson, students will be able to:

-   Identify the current user and groups.
-   Understand basic Linux file permissions.
-   Read permission information.
-   Change permissions on practice files.
-   Explain what `sudo` does.
-   Update package information and install software safely.

## 2. Users and groups

Linux uses user accounts and groups to control access to files and
system resources.

### `whoami`

``` bash
whoami
```

**Explanation:** Displays the username of the current account.

### `id`

``` bash
id
```

**Explanation:** Displays the current user's numeric user ID, primary
group ID, and supplementary groups.

### `groups`

``` bash
groups
```

**Explanation:** Lists the groups to which the current user belongs.

## 3. Understanding permissions

Run:

``` bash
ls -l
```

**Explanation:** Displays file details, including a permission string
such as `-rw-r--r--`.

The permission characters are grouped into:

-   **Owner:** The user who owns the file.
-   **Group:** Users who belong to the file's group.
-   **Others:** Everyone else.

The three basic permission types are:

  Permission   Meaning     Numeric value
  ------------ --------- ---------------
  `r`          Read                    4
  `w`          Write                   2
  `x`          Execute                 1

For example, `rwxr-xr--` means the owner can read, write, and execute;
the group can read and execute; others can only read.

## 4. Change permissions safely

First create a practice file:

``` bash
mkdir -p ~/kali-practice/permission-lab
cd ~/kali-practice/permission-lab
touch example.txt
```

**Explanation:** Creates a practice directory, enters it, and creates an
empty file.

### `chmod 644`

``` bash
chmod 644 example.txt
```

**Explanation:** Sets permissions to read/write for the owner, read-only
for the group, and read-only for others.

### `chmod 600`

``` bash
chmod 600 example.txt
```

**Explanation:** Gives the owner read and write access while removing
permissions for the group and others.

### `chmod u+x`

``` bash
chmod u+x example.txt
```

**Explanation:** Adds execute permission for the file owner. This is a
permissions demonstration; a text file does not become a useful program
just because it has execute permission.

Check the result:

``` bash
ls -l example.txt
```

**Explanation:** Displays the file's updated permission string.

## 5. Administrator privileges and `sudo`

### `sudo`

``` bash
sudo command
```

**Explanation:** Runs the specified command with elevated privileges if
the account is authorized. Replace `command` with a real command only
after understanding what it does.

Do not run unknown commands with `sudo`. Administrator privileges can
modify or damage the entire system.

To view the manual:

``` bash
man sudo
```

**Explanation:** Opens the manual page for `sudo`. Press `q` to exit.

## 6. Package management with APT

Kali uses APT to manage software packages.

### Update package lists

``` bash
sudo apt update
```

**Explanation:** Downloads current package metadata from configured
repositories. It does not upgrade installed applications by itself.

### Upgrade installed packages

``` bash
sudo apt upgrade
```

**Explanation:** Installs available upgrades for installed packages.
Review the proposed changes before confirming.

### Search for a package

``` bash
apt search nano
```

**Explanation:** Searches package metadata for packages matching `nano`.

### View package information

``` bash
apt show nano
```

**Explanation:** Displays information about the `nano` package, such as
its description, version, and dependencies.

### Install a package

``` bash
sudo apt install nano
```

**Explanation:** Installs Nano if it is available in the configured
repositories. Review the package list before accepting.

### Remove a package

``` bash
sudo apt remove nano
```

**Explanation:** Removes the Nano package but may leave its
configuration files. Do not run this in the exercise unless you intend
to uninstall Nano.

## 7. Practical exercise

1.  Run `whoami`, `id`, and `groups`.
2.  Create `~/kali-practice/permission-lab/report.txt`.
3.  Set its permissions to `640` using `chmod`.
4.  Check the result with `ls -l`.
5.  Run `apt show nano`.
6.  Explain the difference between `apt update` and `apt upgrade`.

## 8. Knowledge check

1.  What do read, write, and execute permissions mean?
2.  What does the number `6` represent in a permission such as `640`?
3.  Why should `sudo` be used carefully?
4.  Does `apt update` upgrade installed software?
5.  What is the purpose of Linux groups?

## 9. Homework

Create a file named `private-notes.txt` in your practice folder. Set its
permissions to `600`. Run `ls -l` and explain why those permissions may
be useful for a private file.

**Completion checklist**

-   [ ] I can identify my user and groups.
-   [ ] I can read a permission string.
-   [ ] I can change permissions on a practice file.
-   [ ] I understand the risks of administrator privileges.
-   [ ] I understand basic APT commands.