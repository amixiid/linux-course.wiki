# Lesson 2: Terminal and Linux Filesystem

**Level:** Beginner\
**Estimated time:** 75--90 minutes

## 1. Learning objectives

By the end of this lesson, students will be able to:

-   Navigate between directories.
-   List files and folders.
-   Create, copy, move, and remove practice files.
-   Understand absolute and relative paths.
-   Recognize important Linux directories.

## 2. How the Linux filesystem works

Linux organizes files and directories in a single tree that begins at
`/`, called the root directory. A user's home directory is commonly
located at `/home/username`.

Important directories include:

  Directory   Purpose
  ----------- ---------------------------------------------
  `/`         Root of the filesystem
  `/home`     Home directories for regular users
  `/etc`      System-wide configuration files
  `/var`      Variable data such as logs and caches
  `/tmp`      Temporary files
  `/usr`      Many user applications and shared resources
  `/root`     Home directory of the root administrator

Do not modify system directories during beginner exercises.

## 3. Navigation commands

### `pwd`

``` bash
pwd
```

**Explanation:** Shows the full path of the current working directory.

### `ls`

``` bash
ls
```

**Explanation:** Lists files and directories in the current directory.

### `ls -l`

``` bash
ls -l
```

**Explanation:** Displays a detailed listing, including permissions,
owner, size, and modification time.

### `ls -la`

``` bash
ls -la
```

**Explanation:** Displays detailed information and includes hidden
entries. In Linux, names beginning with a dot are hidden by default.

### `cd`

``` bash
cd
```

**Explanation:** Changes to the current user's home directory when used
without a path.

### `cd Documents`

``` bash
cd Documents
```

**Explanation:** Moves into the `Documents` directory if it exists in
the current directory.

### `cd ..`

``` bash
cd ..
```

**Explanation:** Moves one directory level up to the parent directory.

### `cd /`

``` bash
cd /
```

**Explanation:** Moves to the filesystem root directory.

### `cd -`

``` bash
cd -
```

**Explanation:** Returns to the previous working directory.

## 4. Create a safe practice workspace

Run these commands one at a time.

### `mkdir`

``` bash
mkdir kali-practice
```

**Explanation:** Creates a new directory named `kali-practice` in the
current directory.

### `cd`

``` bash
cd kali-practice
```

**Explanation:** Enters the practice directory you just created.

### `mkdir`

``` bash
mkdir notes projects
```

**Explanation:** Creates two directories, `notes` and `projects`, inside
the current directory.

### `touch`

``` bash
touch notes/lesson.txt
```

**Explanation:** Creates an empty file named `lesson.txt` inside
`notes`. If the file already exists, `touch` updates its modification
timestamp.

### `ls -R`

``` bash
ls -R
```

**Explanation:** Lists the current directory and its subdirectories
recursively.

## 5. Copy, move, and remove practice files

### `cp`

``` bash
cp notes/lesson.txt notes/lesson-copy.txt
```

**Explanation:** Copies `lesson.txt` to a new file named
`lesson-copy.txt`.

### `mv`

``` bash
mv notes/lesson-copy.txt projects/
```

**Explanation:** Moves the copied file into the `projects` directory.
`mv` can also be used to rename files.

### `mv` for renaming

``` bash
mv projects/lesson-copy.txt projects/first-task.txt
```

**Explanation:** Renames the file to `first-task.txt` while keeping it
in the same directory.

### `rm`

``` bash
rm projects/first-task.txt
```

**Explanation:** Deletes the specified file. It normally does not move
the file to a recycle bin, so check the path before running it.

### `rmdir`

``` bash
rmdir projects
```

**Explanation:** Removes an empty directory. It fails if the directory
still contains files.

**Safety note:** Avoid `rm -rf` while learning. It can delete
directories and their contents recursively without asking for
confirmation.

## 6. Paths: absolute and relative

-   **Absolute path:** Starts from `/`, for example
    `/home/student/kali-practice`.
-   **Relative path:** Starts from the current directory, for example
    `notes/lesson.txt`.
-   `.` means the current directory.
-   `..` means the parent directory.

## 7. Practical exercise

Starting from your home directory:

1.  Create `linux-class`.
2.  Enter it.
3.  Create folders named `week1` and `week2`.
4.  Create `week1/commands.txt`.
5.  Copy it to `week2/commands-copy.txt`.
6.  List all files using `ls -R`.
7.  Remove only the copied file.
8.  Return to your home directory using `cd`.

## 8. Knowledge check

1.  What does `/` represent?
2.  What is the difference between `cd ..` and `cd /`?
3.  What does `ls -la` show that plain `ls` may not show?
4.  What is the difference between `cp` and `mv`?
5.  Why should you be careful with `rm`?

## 9. Homework

Create a folder named `student-work`. Inside it, create `documents`,
`labs`, and `notes`. Create one empty `.txt` file in each folder and
submit a screenshot of `ls -R student-work`.

**Completion checklist**

-   [ ] I can move between directories.
-   [ ] I can list hidden files.
-   [ ] I can create files and folders.
-   [ ] I can copy and move files.
-   [ ] I understand the difference between absolute and relative paths.