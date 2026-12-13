# Linux commands
Source: Missing Semester 2020, Lecture 1 (Course overview + the shell)

## Commands
| Command | What it does | Example |
|---|---|---|
| pwd | Print the current directory | `pwd` |
| cd | Change directory | `cd ~/nde-prep` |
| cd .. | Go up one folder | `cd ..` |
| cd ~ / cd | Go to my home folder | `cd ~` |
| cd - | Go back to the previous folder | `cd -` |
| ls | List files | `ls notes` |
| ls -a | List all files, including hidden ones (names starting with .) | `ls -a ~` |
| ls -l | List files with details (type, permissions, owner, size, time) | `ls -l notes` |
| ls -la | Details + hidden files | `ls -la` |
| mkdir -p | Make a folder, plus any missing parent folders; no error if it already exists | `mkdir -p notes/linux` |
| touch | Create an empty file | `touch day03.md` |
| cp | Copy a file | `cp ~/nde-prep/notes/ccna/day01.md food01.md` |
| mv | Move or rename a file (overwrites without asking) | `mv notes.md notes/ccna/day03.md` |
| mv -i | Same, but ask before overwriting | `mv -i a.md b.md` |
| cat | Print a file's contents in the terminal | `cat food01.md` |
| man | Show the manual for a command (q to quit) | `man ls` |
| date | Show the current date and time | `date` |
| echo | Print text | `echo hello` |
| echo $PATH | Show the folders the shell searches for commands | `echo $PATH` |
| which | Show where a command's program file is | `which echo` |
| code | Open a file or folder in VS Code | `code .` |
| echo $SHELL | Show which shell I'm using (/bin/zsh on my Mac) | `echo $SHELL` |
| > | Write a command's output into a file (replaces what was there) | `echo hello > hello.txt` |
| >> | Add a command's output to the end of a file | `echo world >> hello.txt` |
| < | Use a file as a command's input | `cat < hello.txt` |
| \| (pipe) | Send one command's output into the next command's input | `ls -l / \| tail -n1` |
| tail -n | Show only the last N lines | `tail -n1 hello.txt` |
| curl --head --silent | Fetch only a web page's headers, no progress bar | `curl --head --silent google.com` |
| grep -i | Keep only the lines that contain a word; -i ignores upper/lower case | `curl --head --silent google.com \| grep -i content-length` |
| cut -d ' ' -f2 | Split each line at spaces and keep part 2 | `... \| cut -d ' ' -f2` |
| sudo | Run one command as root (asks for my Mac password; typing is hidden) | `sudo touch /tmp/rootfile` |
| tee | Write its input to a file and to the screen | `echo 3 \| sudo tee /tmp/rootfile` |
| tee -a | Same, but append instead of replace | `echo 4 \| sudo tee -a /tmp/rootfile` |
| chmod +x | Give a file execute (x) permission | `chmod +x semester` |
| ./file | Run a script in the current folder (needs x) | `./semester` |
| sh file | Run a script with sh (works without x) | `sh semester` |

## Key ideas (in my own words)
- **Shell vs Linux vs terminal.** Linux is an operating system. The shell is a program that reads my commands and asks the OS to run them. The terminal is the window the shell runs in. Mac uses zsh (prompt ends in %), most Linux systems use bash (prompt ends in $). Basic commands work the same in both.
- **Root directory vs home directory.** `/` is the root directory, the top of the whole file system. `~` is my home directory, `/Users/chenmingyang` on my Mac (`/home/<user>` on Linux). My own files live under `~`.
- **Root user.** "root" also means the admin account with full permissions. `sudo` runs one command as root. Root directory (a place) and root user (an account) are different things.
- **`~` is an address, `cd` is the action.** `~/xxx` always means `/Users/chenmingyang/xxx`, from anywhere. So `cd ~/nde-prep` works from any folder.
- **Absolute vs relative path.** An absolute path starts from `/` (or `~`) and means the same place wherever I am: `/Users/chenmingyang/nde-prep/notes`. A relative path starts from the current folder (what `pwd` shows): `notes/ccna`. `.` = current folder, `..` = one folder up.
- **The word before % in the prompt is my current folder.** `nde-prep %` means I'm in nde-prep.
- **Mac ls is not Linux ls.** Mac uses BSD ls, which doesn't accept long options like `--help` or `--all`. On Mac, use `man ls` and short options like `-a`. WSL Ubuntu has the Linux version.
- **Reading `ls -l`.** `drwxr-xr-x` = type + 3 groups of 3. First character: `d` folder, `-` file. Then rwx for owner, group, others. r = read, w = write, x = execute, `-` = no permission.
- **man page keys.** q = quit, space = next page, b = previous page, /word = search, n = next match.
- **Every program has an input and an output.** Input (stdin) is the keyboard by default, output (stdout) is the screen. `>`, `>>` and `<` rewire them to files.
- **The shell does the rewiring, not the program.** `echo` doesn't know its output went into a file. `cat hello.txt`: cat opens the file itself. `cat < hello.txt`: the shell opens it and feeds it to cat. Same result, different worker.
- **`>` replaces, `>>` appends.** `echo hi > hello.txt` wipes everything that was in hello.txt.
- **A pipe skips the temp file.** `ls -l / | tail -n1` = `ls -l / > list.txt` then `tail -n1 < list.txt`. Each program does one small job, and pipes chain them: curl (get headers) → grep (keep one line) → cut (keep the number).
- **Headers.** Before the page itself, a server sends headers, like a shipping label: content type, size, date, last-modified. `curl --head` fetches only the label.
- **Mac cut is not Linux cut.** The lecture's `cut --delimiter=' '` fails on Mac (BSD cut has no long options, same as ls). Use `cut -d ' '`.
- **Why `sudo echo 3 > file` fails.** sudo only covers `echo 3`. The `> file` part is done by my shell, as my normal user, before anything runs, so a root-owned file gives "permission denied". Fix: `echo 3 | sudo tee file`, because now tee, running as root, opens the file. Rule: who opens the file decides whether it works.
- **Don't sudo by habit.** On "permission denied", first check whether I really need root.
- **sysfs.** On Linux, files under `/sys` are kernel and hardware settings (e.g. screen brightness), and writing them needs root. macOS has no `/sys`, so exercise 10 is skipped on Mac.
- **Making a script run.** A new file is `-rw-r--r--` (no x), so `./semester` gives "permission denied". `chmod +x semester` adds x. `sh semester` works even without x, because the program being run is sh, which only reads the file.
- **Shebang.** The first line `#!/bin/sh` tells the system which program should run the script.
- **Use single quotes for `#!`.** Inside double quotes, `!` still triggers history expansion (zsh says "event not found"). Single quotes keep every character as typed: `echo '#!/bin/sh' > semester`.
- **Exercise 9 = the header line.** `./semester | grep -i last-modified > ~/last-modified.txt` saves the page's last-modified header, not the file's own modified time.

## Mistakes I made
| What I typed | Why it failed | Fix |
|---|---|---|
| `ls ccna` (inside nde-prep) | ccna is inside notes, not inside nde-prep | `ls notes/ccna` |
| `cd ～` | Full-width tilde from the Chinese keyboard | Switch to English input, type `~` |
| `cd ~/users/chenmingyang` | `~` already means /Users/chenmingyang, so this looks for /Users/chenmingyang/users/chenmingyang | `cd ~` |
| `ls --help` on Mac | BSD ls has no `--help` | `man ls` |
| `code temp/food01.md` (inside temp) | Looks for ~/temp/temp/food01.md | `code food01.md` |

## Questions
-