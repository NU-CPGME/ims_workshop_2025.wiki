**June 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)* 

---

# Section 1 - Using the terminal to log into Quest

Open the Terminal program. 

To log in to Quest, enter the following command into the Terminal:

> [!NOTE]
> Replace "\<netid\>" in the command below with your own NetID

```Shell
ssh <netid>@login.quest.northwestern.edu
```

If FastX is available, you can follow these instructions to also have access to GUI programs on Quest: [Connecting to Quest with FastX](https://services.northwestern.edu/TDClient/30/Portal/KB/ArticleDet?ID=1511)

# Section 2 - Basic command line functions

This section will introduce you to basic operations in the command line. 

## Section 2.1 `ls`

The `ls` command is used to list the contents of a directory. If you use the `ls -l` command, you'll get more information about the contents such as whether an item is a file or directory and how big the file is, etc.


## Section 2.2 `cd`

The `cd` command is used to change directories. 

* If you type `cd <directory name>` you'll move into that directory
* You can use `cd ..` (two periods) to move back up one directory
* You can move down multiple directories by listing the path you'd like to take. For example:`cd directory1/directory2/directory3` 
* Most terminal programs will allow you to drag a file or folder into the terminal. So if you'd like to cd into a folder in your Finder window, for example, you can type `cd ` (followed by a space) in your terminal, then use your mouse to drag the folder into the Terminal window and hit Enter. 

## Section 2.3 `pwd`

The `pwd` command will tell you your **p**resent **w**orking **d**irectory. Helps keep you from getting lost sometimes.  

## Section 2.4 `mkdir`

The `mkdir` command will create a new directory. For example, if you want to create a directory called "output" in your current directory, just type `mkdir output`

## Section 2.5 `cat`

The `cat` command is short for "concatenate" and can be used to join files together, but it can also be used to display a text-based file to your terminal window. Careful, this command dumps the entire contents of the file to your Terminal so if it's a large file (like a genome sequence file, for example), it could take a while to print everything. Unless the file you are looking at is very short, you may be better off using `less` (described below).

## Section 2.6 `cp`

This is the copy function. It allows you to make a copy of a file with a new name and/or in a new locataion. The usage is: 

```
cp <original file name> <new file name>
```

## Section 2.7 `mv`

The `mv` function can be used either for moving a file or directory to a new location or to rename a file or directory. The usage for moving the file is:

```
mv <current file location> <new file location>
```
Usage for renaming the file is:

```
mv <file> <new_file_name>
```

## Section 2.8 `ln`

The `ln` function creates a symbolic link or "symlink" of a file or directory. This creates a pointer to a file's location, like an alias. This allows you to make "copies" of a file or directory in a new place without taking up disk space.

Usage is:

```
ln -s <path to original file> <name and location of new file>
``` 

If you leave out the second argument, the symlink will be created in your current directory and will have the same name as the original file or directory.

Be careful with symbolic links. If the original file that the symlink is pointing to moves or is deleted, the symlink will become non-functional. Similarly, moving the symlink to another directory may result in it becoming non-functional.

Let's create a symbolic link in your home directory (`/home/<netid>` or `~`) to the workshop project folder so you'll have easy access for later:

```
cd ~
ln -s /projects/e32825
```

## Section 2.9 `rm`

`rm` deletes files or folder

> [!CAUTION]
> Be very careful using the `rm` function. There is no recycle bin or trash can that files go into before deletion. There is no way to recover a file or folder that has been deleted with `rm`. When it's gone, it's gone.

Usage:

```
rm <file to be deleted>

rm -r <directory to be deleted>
```

## Section 2.10 `less`

The `less` command allows you to look at the contents of a file in your Terminal without printing the whole thing at once.

* You can either use `less` and the name of the file (i.e. `less genome.fasta`) or you can pipe the output of another command to `less` using the **pipe character** "|" to explore it in a controlled way (i.e. `cat genome.fasta | less`)
* Use the **arrow keys** to scroll up or down one line at a time or use the **space bar** to scroll down several lines at a time 
* To exit the `less` screen, hit the `q` key (without shift)

## Section 2.11 `head` and `tail`

The `head` command will print the first few lines of a file and the `tail` command will print the last few lines of a file. 

Usage: 

```Shell
head file.txt
```

The default is to output the first or last 10 lines. You can control the number of lines output by `head` or `tail` with the `-n` option.

For example, to output the last 5 lines of a file:

```Shell
tail -n 5 file.txt
```

## Section 2.12 `wc`

The `wc` command counts is used to count lines, words, bytes, or characters in a file. 

To output the number of lines in a file, use the `-l` option:

Example:

```Shell
wc -l file.txt
```

Character counts can be output with `-c` and word counts with `-w`.


## Section 2.13 Redirect `>`

If you want to direct the output of a command that usually prints to the screen to a file instead, just use the redirect character `>` at the end of the command and type a file name to direct the file to.

Example: 

```
cat genome.fasta > new_file.fasta
```

> [!CAUTION]
> If you redirect to an existing file, it will be overwritten by the new file. The overwritten data will not be able to be recovered. 

To addend a file, i.e. to add new data to the end of the file wihtout overwriting the old data, you can use the `>>` redirect instead. 

Programs will sometimes output data to two separate streams: standard output (STDOUT) and standard error (STDERR). Usually the results of the program are output to the STDOUT stream whereas error messages or other information such as progress reports will be output to the STDERR stream. 

To redirect the STDOUT stream to a file, use `>`, whereas if you needed to redirect the STDERR stream to a file you would use `2>`.  

## Section 2.14 `|`

The `|` is the "pipe" character. It is used to string commands together such that the output of one command becomes the input to the next command.

Here is a simple example of three commands piped together:

```Shell
echo "B C A" | tr " " "\n" | sort
```

The `echo` command prints the letters "B C A", `tr` translates the spaces (`" "`) into new lines or returns (`"\n"`) and then `sort` sorts the resulting list alphabetically such that the output of this command is: 

```
A
B
C
```

Piping is a good way to save time or easily execute complex commands. In later exercises we'll also show how this approach can save storage space by skipping the creation of large intermediate files.

## Section 2.15 `tee`

The `tee` command, when used with `|` pipe, allows you to write STDOUT to the terminal and to a file simultaneously. This is useful if you want see the output of a command on the screen but also capture it in a file in just one step.

Usage:  

```Shell
ls -l | tee file.txt
```

## Section 2.16 `echo`

The `echo` command we mentioned briefly above does just what it sounds like: it "echoes" whatever text you give it to the terminal. This can be useful when you either need to quickly write text to a file using the `>` redirect without opening a text editor like `nano` (more on this below) or you want to send text to another command using the `|` pipe. 

For example:

```Shell
echo "The quick brown fox"
```

will print `The quick brown fox` to the terminal. 

Be aware that if you want the text printed by `echo` to contain line breaks (`\n`) or tab (`\t`) characters, you will need to use the `-e` option:

Example:

```Shell
echo -e "The quick\nbrown fox"
```

will print:

```
The quick
brown fox
```

---

# Section 3 - Useful command line applications

## Section 3.1 `gzip`

Gzip compression software is not necessarily a standard program, but is so widely distributed that it's more likely than not that it will be part of any distribution you might use. It comes standard on Mac and almost all flavors of Linux. Gzip is used to compress files to save space and decompress them when needed.

* Gzipped files usually end with the `.gz` suffix
* Sequence read files (ending with `.fastq.gz`) are almost always gzipped and it's best to leave them this way. Most software that uses sequencing reads can automatically decompress them as needed.
* To gzip a file, just use the command `gzip <file to be compressed>`. The output file will be named the same as the input file, but with a `.gz` suffix
* To take a quick peek at a gzipped file, you can string a few commands together. For a read file named "reads_1.fastq.gz" you use this command: `gzip -cd reads_1.fastq.gz | less`. The `-cd` setting is actually two settings together, `-d` to decompress (rather than the default compress) and `-c` tells the program to output the decompressed file to the Terminal. You can then pipe that output to `less`.
* An alternative to `gzip -cd` is the `zcat` command which works the same as `cat`, but for gzipped files. (`zcat` comes standard on Lubuntu, but is not found on all other systems)  

## Section 3.2 `screen`

One way to run concurrent programs or functions on Quest is to use the `screen` application. This allows you to open multiple virtual terminals within your current session. 

Applications running in a `screen` session on Quest will continue even if you disconnect.

* To start a session: `screen`  
* To disconnect from a screen session, but leave it running in the background: `ctrl+a` then `d` to "detatch"
* To reconnect to a detatched screen session: `screen -r`. If you have multiple screen sessions going, it will prompt you to enter the ID number of the session you want to reattach.
* To exit from a screen session and end the session: `exit`

If you want to disconnect Quest and be able to log back into your screen session later, you will have to make sure to keep track of which login node screen is running on. To determine which login node you are currently on, look at your current command prompt. For example:

```Shell
[eoz639@quser33 ~]$
```

The node I am logged into is `quser33`. If exit from Quest and log in again later and don't happen to log back into `quser33` again, then I can switch to that node after logging in using the command:

```
ssh quser33
```

Then I should be able to resume my screen session with:

```
screen -r
```
## Section 3.3 `nano`

Most Linux distributions and Macs have one or more built-in file editors for the command line. One example is VIM. But we're going to talk about another one called `nano`. This is useful for quickly creating or editing small text-based files.

<img src="images/nano.png" width="580">

Usage:

```
nano <file>
```

If the file exists, `nano` will open it. If it doesn't exist, it will open a blank file that will save to the given file name when you close `nano`.

Use the arrow keys to move around. 

Some useful commands in `nano`

* Ctrl-k: Delete a line. 
* Ctrl-x: Exit `nano`

## Section 3.4 - `nano` syntax highlighting

If you are editing files in `nano` on quest it is nice to be able to have syntax highlighting available. Syntax highlighting, or syntax coloring, is used to distinguish parts of source code using color. It can draw attention to syntax errors or other problems with code. It's also a bit prettier!

Without syntax highlighting:

<img src="images/without_sh.png">

With syntax highlighting:

<img src="images/with_sh.png"> 

To use syntax highlighting for nano, you can install [nanorc](https://github.com/scopatz/nanorc). 

```
curl https://raw.githubusercontent.com/scopatz/nanorc/master/install.sh | sh

echo "include $install_path/*.nanorc" >> ~/.nanorc
```

If you ever want to go back to boring nano, then just delete the .nanorc file: `rm ~/.nanorc` and log back in to Quest. 


---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.


  