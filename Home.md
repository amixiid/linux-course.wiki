# Lesson 1: Introduction to Kali Linux

**Level:** Beginner\
**Estimated time:** 60--90 minutes\
**Prerequisites:** A computer and curiosity. No previous Linux
experience is required.

## 1. Learning objectives

By the end of this lesson, students will be able to:

-   Explain what Linux and Kali Linux are.
-   Identify common uses of Kali Linux.
-   Understand the desktop, terminal, and shell.
-   Open a terminal and run their first commands.
-   Explain the importance of permission and legal boundaries in
    cybersecurity.

## 2. What is Linux?

Linux is an open-source operating-system kernel. Distributions (often
called *distros*) combine the Linux kernel with software and tools to
create a complete operating system. Examples include Ubuntu, Debian,
Fedora, and Kali Linux.

## 3. What is Kali Linux?

Kali Linux is a Debian-based Linux distribution maintained by Offensive
Security. It is designed for penetration testing, security auditing,
digital forensics, and related security work. It includes many security
tools, but it is also a general Linux environment in which students can
learn Linux fundamentals.

**Important:** Kali is not a magic hacking system. Knowing Linux,
networking, security principles, and how to use tools responsibly is
more important than simply installing tools.

## 4. Ethical and legal rules

Only test systems when you own them or have clear, written permission
from the owner. Do not scan, access, disrupt, or attempt to exploit
public systems, school networks, company systems, or other people's
devices without authorization.

For this course, use your own computer, a local virtual machine, or a
deliberately vulnerable training lab that you control.

## 5. Main parts of the desktop

-   **Desktop:** The main graphical workspace.
-   **Panel / dock:** Provides access to applications and system
    controls.
-   **File manager:** Used to browse folders and files.
-   **Terminal:** A text-based interface for entering commands.
-   **Shell:** The program that reads commands and runs them. Bash is a
    common shell.

## 6. Open the terminal

In Kali's desktop, open the application menu and search for
**Terminal**. You can also use the keyboard shortcut configured by your
desktop environment.

## 7. First commands

Run each command and observe the output.

### `whoami`

``` bash
whoami
```

**Explanation:** Displays the username of the account currently running
the shell.

### `pwd`

``` bash
pwd
```

**Explanation:** Prints the current working directory (the folder your
terminal is currently working in).

### `date`

``` bash
date
```

**Explanation:** Displays the system's current date and time.

### `uname -a`

``` bash
uname -a
```

**Explanation:** Displays kernel and system information, including the
kernel name and machine architecture.

### `clear`

``` bash
clear
```

**Explanation:** Clears the visible terminal screen. It does not delete
files or erase command history.

### `man pwd`

``` bash
man pwd
```

**Explanation:** Opens the manual page for the `pwd` command. Press `q`
to exit the manual viewer.

## 8. Basic terminal habits

-   Linux commands are case-sensitive: `Pwd` and `pwd` are different.
-   Read a command before pressing Enter.
-   Use `Tab` to complete file and folder names.
-   Use the Up Arrow to recall a previous command.
-   Use `Ctrl + C` to interrupt a running foreground command when
    appropriate.
-   Do not copy commands from unknown sources without understanding
    them.

## 9. Practical exercise

1.  Open the terminal.
2.  Run `whoami`.
3.  Run `pwd`.
4.  Run `date`.
5.  Run `uname -a`.
6.  Open `man pwd`, read the first few lines, then press `q`.
7.  Run `clear`.

Write down what each command displayed.

## 10. Knowledge check

1.  What is Linux?
2.  What is Kali Linux mainly designed for?
3.  What is the difference between a terminal and a shell?
4.  Which command displays your current directory?
5.  When is it legal and ethical to test another person's system?

## 11. Homework

Write a short paragraph explaining why learning Linux fundamentals is
important before using penetration-testing tools. Include the output of
`whoami`, `pwd`, and `uname -a` (hide any personal information before
sharing screenshots).

**Completion checklist**

-   [ ] I can open the terminal.
-   [ ] I can explain what Kali Linux is.
-   [ ] I can run the six commands in this lesson.
-   [ ] I understand that security testing requires authorization.
