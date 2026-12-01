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