# Lesson 3: Working with Files, Text, and Editors

**Level:** Beginner\
**Estimated time:** 75--90 minutes

## 1. Learning objectives

By the end of this lesson, students will be able to:

-   Read text files from the terminal.
-   Write simple text into files.
-   Search for text inside files.
-   Count lines and words.
-   Edit a text file using a terminal editor.

## 2. Prepare the exercise folder

``` bash
mkdir -p ~/kali-practice/text-lab
cd ~/kali-practice/text-lab
```

**Explanation:** `mkdir -p` creates the directory and any missing parent
directories without reporting an error if the directory already exists.
`cd` enters it.

## 3. Display file contents

### `cat`

``` bash
cat notes.txt
```

**Explanation:** Prints the complete contents of `notes.txt`. If the
file does not exist, the command reports an error.

### `less`

``` bash
less notes.txt
```

**Explanation:** Opens a file in a scrollable viewer, which is useful
for long files. Press `q` to quit.

### `head`

``` bash
head notes.txt
```

**Explanation:** Displays the first ten lines of a file by default.

### `head -n 5`

``` bash
head -n 5 notes.txt
```

**Explanation:** Displays only the first five lines.

### `tail`

``` bash
tail notes.txt
```

**Explanation:** Displays the last ten lines of a file by default.

### `tail -n 3`

``` bash
tail -n 3 notes.txt
```

**Explanation:** Displays only the last three lines.

## 4. Create and write text

### `echo`

``` bash
echo "Linux is an operating system." 
```

**Explanation:** Prints the text to the terminal.

### Redirect with `>`

``` bash
echo "Linux is an operating system." > notes.txt
```

**Explanation:** Writes the text into `notes.txt`. The `>` operator
creates the file if needed and overwrites its previous contents.

### Append with `>>`

``` bash
echo "Kali Linux is based on Debian." >> notes.txt
```

**Explanation:** Adds the text to the end of the file without replacing
existing contents.

### `printf`

``` bash
printf "First line\nSecond line\n" > sample.txt
```

**Explanation:** Prints formatted text. `\n` creates a new line. Here,
the output is redirected into `sample.txt`.

## 5. Search and count text

### `grep`

``` bash
grep "Kali" notes.txt
```

**Explanation:** Prints lines in `notes.txt` that contain the word
`Kali`. Matching is case-sensitive by default.

### `grep -i`

``` bash
grep -i "kali" notes.txt
```

**Explanation:** Searches without distinguishing uppercase and lowercase
letters.

### `wc`

``` bash
wc notes.txt
```

**Explanation:** Displays the number of lines, words, and bytes in the
file.

### `wc -l`

``` bash
wc -l notes.txt
```

**Explanation:** Displays only the number of lines.

### `sort`

``` bash
sort names.txt
```

**Explanation:** Prints the lines of `names.txt` in sorted order. It
does not change the original file unless output is redirected.

### `uniq`

``` bash
sort names.txt | uniq
```

**Explanation:** The pipe (`|`) sends the output of `sort` to `uniq`.
`uniq` removes adjacent duplicate lines, so sorting first groups
matching lines together.

## 6. Edit with Nano

### Open a file

``` bash
nano notes.txt
```

**Explanation:** Opens `notes.txt` in the Nano text editor. If the file
does not exist, Nano can create it when you save.

Useful Nano shortcuts:

-   `Ctrl + O`: Save (write out) the file.
-   `Enter`: Confirm the filename when saving.
-   `Ctrl + X`: Exit Nano.
-   `Ctrl + W`: Search within the file.
-   `Ctrl + K`: Cut the current line.
-   `Ctrl + U`: Paste the cut text.

## 7. Practical exercise

1.  Create `class-notes.txt`.
2.  Add three lines using `echo` and `>>`.
3.  Display the file using `cat`.
4.  Show the first two lines using `head -n 2`.
5.  Search for a word using `grep`.
6.  Count the lines using `wc -l`.
7.  Open the file in Nano, add a fourth line, save, and exit.
8.  Display the final contents.

## 8. Knowledge check

1.  What is the difference between `>` and `>>`?
2.  When would you use `less` instead of `cat`?
3.  What does `grep -i` do?
4.  Why do we use `sort` before `uniq` in the example?
5.  Which Nano shortcut saves a file?

## 9. Homework

Create `cybersecurity-glossary.txt` with at least five simple terms and
definitions. Use `grep` to find one term and `wc -l` to count the
entries.

**Completion checklist**

-   [ ] I can display a text file.
-   [ ] I can create and append text.
-   [ ] I can search for a word.
-   [ ] I can count lines.
-   [ ] I can edit and save a file with Nano.
