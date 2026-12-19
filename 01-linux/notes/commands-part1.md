# Commands cd, ls, touch, file, cat, less, history, cp 

## cd

### cd [DIRECTORY]

### Essential Navigation Shortcuts

Navigating with full paths can be tedious. Fortunately, the shell provides several shortcuts to make moving around much faster.  

- `cd .` (current directory): Represents the directory you are currently in.
- `cd ..` (parent directory): Moves you one level up to the directory containing your current one.
- `cd ~` (home directory): A shortcut to your personal home directory, like `/home/user`.
- `cd -` (previous directory): Takes you back to the last directory you were in.

## ls

Common `ls` Options  
- `-a`: Show all files, including hidden files.
- `-l`: Use long format.
- `-h`: Show human-readable sizes with -l.
- `-r`: Reverse the sort order.
- `-t`: Sort by modification time.
- `-S`: Sort by file size.
- `-d`: List the directory itself instead of its contents.  

There are many more ls options to explore. Here are a few more you might find useful:  

- `-R`: List subdirectories recursively (shows contents of all subdirectories)
- `-X`: Sort alphabetically by entry extension
- `-1`: List one file per line (useful for scripts)

## touch 

### touch [OPTIONS] FILE

- `$ touch -a notes.txt` Use -a to change only the access time. 
- `$ touch -m notes.txt` or -m to change only the modification time.
- `$ touch -d "2026-06-23 12:30:00" mysuperduperfile` The -d option accepts a date string instead of using the current time. 
- `$ touch -r file1.txt file2.txt` To give a file the same access and modification times as a reference file, use -r. 
- `$ touch -c existing-file.txt` Add -c when you want to update a file only if it already exists. 

## file 

Useful `file` Options  
- `-i`: Show MIME-style information.
- `-b`: Use brief mode and omit the filename from the output.
- `-L`: Follow symbolic links and classify their targets.
- `-z`: Try to examine the contents of compressed files.
- `*`: The shell expands * to matching non-hidden names, and file inspects each resulting operand.

## cat

Several options make `cat` output easier to inspect:  

- `-n`: Number all output lines, starting from 1.
- `-b`: Number only non-empty output lines.
- `-s`: Squeeze multiple blank lines into one blank line.
- `-A`: Show nonprinting characters, tabs, and line endings.

## less

### Navigating in less 

Use these keys while the pager is open:  

- Use Up, Down, Page Up, and Page Down to move by lines or screens.  
- Press g to jump to the beginning.  
- Press G to jump to the end.  
- Press u to move up half a screen or d to move down half a screen.  
- Press h to open the built-in help.  

### Searching in less

Type / followed by a pattern and press Enter to search forward. Begin with ? to search backward.  

- `/search_term`: Search forward for search_term.  
- `?search_term`: Search backward for search_term.  
- `n`: Repeat the search in the same direction.  
- `N`: Repeat the search in the opposite direction.  

Options and initial commands can change how the pager starts:  

- `-N`: Show line numbers. `$ less -N file.txt`
- `+G`: Open at the end of the file. `$ less +G file.txt`
- `+F`: Follow new content as it is added, similar to tail -f. `$ less +F /var/log/syslog`  

## history 

### Managing the History List 

The history builtin can modify or save the current list:  

- `history -c`: Clear the current in-memory history list.  
- `history -w`: Write the current list to the configured history file, commonly ~/.bash_history.  
- `history -d <offset>`: Delete the entry at the given history position.  

## cp

### cp [OPTIONS] SOURCE DESTINATION

### Selecting Files with Wildcards 

The shell can expand wildcard patterns into several source pathnames:  

- `*`: Matches any sequence of characters. `$ cp *.jpg /home/pete/Pictures`
- `?`: Matches any single character.
- `[]`: Matches any one of the characters enclosed in the brackets.  

### Copying Directory Trees 

Copying a directory and everything below it requires recursive operation. Use `-r` or `-R`:  
- `$ cp -r Pumpkin/ /home/pete/Documents`

Archive mode, `-a`, is useful for backup-style copies. It copies recursively while preserving links and many file attributes:  
- `$ cp -a project/ project-backup/`

By default, cp can replace an existing destination file. Use -i to request confirmation before an overwrite:  
```
$ cp -i mycoolfile /home/pete/Pictures
cp: overwrite '/home/pete/Pictures/mycoolfile'? n
```

Use `-n` when an existing destination should not be overwritten:  
- `$ cp -n mycoolfile /home/pete/Pictures`

Use `-p` to preserve the source file's mode, ownership when permitted, and timestamps:  
- `$ cp -p mycoolfile /home/pete/backups/` 

Use `-u` to copy a source only when the destination is missing or the source is newer:  
- `$ cp -u *.txt /home/pete/Documents/`

Other common options include:  
- `-f`: Force overwriting by removing the destination first if needed.
- `-v`: Show each file as it is copied.


