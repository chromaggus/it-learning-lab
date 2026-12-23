# Commands mv, mkdir, rm, find, help, man, whatis, alias, exit

## mv (Move) 
### mv [OPTIONS] SOURCE DESTINATION  

GNU mv also provides `-t` for placing the target directory before the sources:  

`$ mv -t somedirectory/ file_1 file_2`  

### Controlling Existing Destinations 
- `-i`: Ask for confirmation before replacing an existing destination.  
`$ mv -i source_file destination_directory`
- `-n`: Do not overwrite an existing destination.  
`$ mv -n source_file destination_directory`
- `-b`: On GNU/Linux, make a backup of a destination that would otherwise be replaced. The default backup suffix is usually ~.  
`$ mv -b file1 directory_with_file1`
- `-v`: Print each move as it happens.  
`$ mv -v file1 file2 somedirectory/`  

Shell wildcards can select multiple sources:  

```
$ ls *.txt
$ mv *.txt notes/
```

## mkdir (Make Directory) 

### mkdir [OPTIONS] DIRECTORY...

### Creating Missing Parent Directories
Without an option, `mkdir books/hemingway/favorites` fails if an intermediate directory is missing. Add `-p` to create missing parent directories along the path:  
`$ mkdir -p books/hemingway/favorites`
- Add `-v` to print a message for each directory as it is created:

```
$ mkdir -pv projects/app/src
mkdir: created directory 'projects'
mkdir: created directory 'projects/app'
mkdir: created directory 'projects/app/src'
```

### Setting the Initial Mode
Use `-m` MODE to specify permissions for a newly created directory:  
`$ mkdir -m 755 public`

## rm (Remove) 

### rm [OPTIONS] FILE...

The `-i` option asks before each removal:  
```
$ rm -i important.txt
rm: remove regular file 'important.txt'? y
```

The `-I` option is a less intrusive safeguard in GNU rm: it prompts once when a command would remove more than three files or operate recursively.  

### Ignoring Missing Files with -f
The `-f` option ignores missing operands and suppresses prompts:

`$ rm -f old-cache.txt`

### Plain rm does not remove a directory

Use `-r` or `-R` only when you intend to remove a directory tree and all of its contents:  
`$ rm -r old-project`  

For an empty directory, `rmdir` is a narrower alternative:  
`$ rmdir empty-directory`  
`rmdir` fails when the directory is not empty, which protects its contents from recursive deletion.  

Use `--` before a target that could begin with a hyphen so it is not interpreted as an option:  

`$ rm -- -old-name`  

Use `-v` when you want rm to report each successful removal:  
```
$ rm -rv old-project
removed 'old-project/notes.txt'
removed directory 'old-project'
```

## find 

### find [PATH] [EXPRESSION]

The path chooses the starting point, and the expression selects or acts on entries below it.  
This command searches `/home` and its descendants for entries named `puppies.jpg`:  

`$ find /home -name puppies.jpg`  

Recursion is the default.  
Use `.` as the starting path when you want to search the current directory tree.  

### Matching Names and Types

The `-name` test accepts an exact basename or a shell-style pattern. Quote wildcard patterns so the current shell passes them unchanged to `find`:  
`$ find . -name "*.txt"`  
Use `-iname` instead of `-name` when the name match should ignore letter case.  

Add `-type d` to select directories or `-type f` to select regular files:  
`$ find /home -type d -name MyFolder`

### Matching Size and Modification Time

Use `-size` with `+` for greater than the specified unit or `-` for less than it:  

```
$ find . -type f -size +10M
$ find . -type f -size -1k
```
Here, uppercase `M` represents 1,048,576-byte units, while lowercase `k` represents 1,024-byte units. find rounds sizes up to the selected unit before applying the numeric comparison, so boundary behavior is based on those units.  

Use `-mtime` to test the number of complete 24-hour periods since the file was modified:

```
$ find . -type f -mtime -7
$ find . -type f -mtime +30
```

`-mtime -7` matches a value less than 7, while `-mtime +30` matches a value greater than 30. Because complete 24-hour periods are used, these tests are not based on calendar-midnight boundaries.  

### Printing and Acting on Matches
If no action is supplied, GNU `find` prints matching paths.  
You can write `-print` explicitly when you want the expression's action to be clear:  

Print matches explicitly:  
`$ find . -name "*.log" -print`  

Use `-exec` to run another command for matches:  
`$ find . -name "*.log" -exec ls -l {} \;`

For the `\;` form, `{}` is replaced by one matching pathname for each command invocation. The semicolon terminates the `-exec` action and is escaped so the shell passes it to find.  

## help 

### Finding How Bash Resolves a Name
Use `type` to see whether Bash resolves a name as a builtin, alias, function, keyword, or executable file:  
```
$ type cd
cd is a shell builtin
$ type ls
ls is /usr/bin/ls
```

### Choosing the Level of Detail
- Use `help COMMAND` for a Bash builtin.
- Use `COMMAND --help` for a quick summary from many external commands.
- Use `man COMMAND` for an installed manual page with more detailed documentation.
- Use `whatis COMMAND` for a one-line description.  

## man 

### $ man ls

### Navigating and Searching a Page
On many systems, `man` displays pages through a pager such as `less`.  
While a page is open, you can scroll with arrow or page keys and use these controls:  
Inside a man page:  
- Type `/pattern` and press Enter to search forward.
- Press `n` to repeat the search in the same direction.
- Press `N` to repeat it in the opposite direction.
- Press `q` to quit.  

### Selecting a Manual Section
The manual is organized into numbered sections. Common sections include:  

- 1: User commands.
- 2: System calls.
- 3: Library functions.
- 5: File formats.
- 8: System administration commands.  

## whatis

Pass one or more exact topic names to `whatis`.  
Each result is derived from the NAME section recorded for an installed manual page:  

```
$ whatis cat
cat (1)              - concatenate files and print on the standard output
```

If the same topic has manual pages in several sections, whatis can display more than one result:  

```
$ whatis passwd
passwd (1)           - change user password
passwd (5)           - the password file
```

### Choosing between whatis, man, and apropos

- `whatis NAME`: Show concise descriptions for an exact manual topic name.
- `man NAME`: Open a full manual page.
- `apropos KEYWORD`: Search manual-page names and descriptions for a keyword.

## alias 

### Creating an Alias in the Current Shell
In Bash, define an alias with alias NAME='REPLACEMENT'. Do not put spaces around the equals sign:  

`$ alias ll='ls -la'`

Loading an Alias in Future Bash Sessions
An alias defined at the prompt belongs to the current shell and disappears when that shell exits. Interactive non-login Bash sessions normally read ~/.bashrc, so that file is the usual place for personal Bash aliases:

`alias ll='ls -la'`  

After editing the file, start a new interactive Bash session or reload it in the current shell:  

`$ source ~/.bashrc`

### Inspecting Aliases and Name Resolution

- Run `alias` without arguments to list aliases in the current shell:

```
$ alias
alias ll='ls -la'
alias grep='grep --color=auto'
```
- Use `type NAME` to inspect how Bash resolves a particular name:

```
$ type ll
ll is aliased to 'ls -la'
```

- Remove an alias from the current shell with `unalias`:  

`$ unalias ll`

