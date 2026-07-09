# Linux Commands — Reference Notes

A quick-reference cheat sheet for learning core Linux commands, organized by category.

---

## 📁 Navigation

```bash
pwd
```
Prints the full path of the current working directory. Useful to confirm where you are before running other commands.

```bash
ls
ls -la
```
Lists files and folders. `-l` shows details (permissions, size, date), `-a` shows hidden files too.

```bash
cd /var/log
cd ..
cd ~
```
Changes directory. `cd ..` goes up one level, `cd ~` goes to your home folder.

```bash
tree -L 2
```
Displays a directory structure as a visual tree, limited to 2 levels deep.

---

## 📄 File & Directory Management

```bash
mkdir new_folder
```
Creates a new directory.

```bash
touch newfile.txt
```
Creates an empty file, or updates its timestamp if it already exists.

```bash
cp file1.txt backup/
cp -r folder1/ folder2/
```
Copies files or folders. `-r` (recursive) is needed for directories.

```bash
mv old.txt new.txt
mv file.txt /home/user/docs/
```
Moves or renames files/folders — used for both moving and renaming.

```bash
rm file.txt
rm -r old_folder/
```
Deletes files or folders. `-r` for folders. **Permanent — no recycle bin.**

```bash
find / -name "*.log"
```
Searches for files/directories matching a pattern across the filesystem.

```bash
locate filename
```
Quickly finds files by name using a prebuilt index (faster than `find`, needs `updatedb`).

---

## 👀 Viewing File Content

```bash
cat file.txt
```
Prints the entire file content to the terminal. Best for small files.

```bash
less file.txt
```
Views a file one page at a time — scrollable, searchable. Press `q` to quit.

```bash
head -n 20 file.txt
```
Shows the first N lines of a file (default 10). Good for previewing.

```bash
tail -f app.log
```
Shows the last lines of a file. `-f` "follows" the file, showing new lines live — great for watching logs.

```bash
nano file.txt
vim file.txt
```
Opens a file in a terminal text editor. `nano` is beginner-friendly; `vim` is more powerful but has a learning curve.

---

## 🔐 Permissions & Ownership

```bash
chmod 755 script.sh
chmod +x script.sh
```
Changes file permissions. `755` sets read/write/execute for owner and read/execute for others. `+x` just makes it executable.

```bash
chown user:group file.txt
```
Changes the owner and group of a file — controls who can access it.

```bash
sudo apt update
```
Runs a command with administrator (root) privileges — required for system-level changes.

---

## ⚙️ Process Management

```bash
ps aux
```
Lists all currently running processes with details like PID, CPU, and memory usage.

```bash
top
htop
```
Shows real-time system resource usage and running processes. `htop` is a nicer, interactive version of `top`.

```bash
kill 1234
kill -9 1234
```
Stops a process by its Process ID (PID). `-9` forces it to stop immediately.

```bash
bg
fg
```
Manages background/foreground jobs — lets you run long tasks while continuing to use the terminal.

---

## 🌐 Networking

```bash
ping google.com
```
Tests connectivity to a host and measures response time (latency).

```bash
curl -O https://example.com/file.zip
wget https://example.com/file.zip
```
Downloads files or makes HTTP requests from the command line, without a browser.

```bash
ip a
ifconfig
```
Displays network interfaces and their IP addresses.

```bash
ssh user@192.168.1.10
```
Connects securely to a remote machine over an encrypted connection.

```bash
ss -tulnp
netstat -tulnp
```
Shows active network connections and which ports are listening — useful for diagnosing services.

---

## 📦 Package Management

```bash
sudo apt update && sudo apt upgrade
```
Refreshes the package list and upgrades installed software (Debian/Ubuntu).

```bash
sudo apt install nginx
```
Installs a package from configured repositories (Debian/Ubuntu).

```bash
sudo dnf install httpd
```
Installs a package on RHEL/Fedora-based systems.

```bash
sudo apt remove nginx
```
Uninstalls a package.

---

## 💾 Disk & System Info

```bash
df -h
```
Shows disk space usage for mounted filesystems, in human-readable format.

```bash
du -sh folder/
```
Shows how much disk space a folder is using.

```bash
free -h
```
Shows memory (RAM) usage — total, used, and free.

```bash
uname -a
```
Displays system and kernel information (OS version, architecture, etc.).

---

## 🔍 Text Processing & Search

```bash
grep -r "error" logs/
```
Searches text for lines matching a pattern. `-r` searches recursively through folders. Great for finding errors in logs.

```bash
sed 's/foo/bar/g' file.txt
```
Stream editor — finds and replaces text. `g` replaces all matches on each line.

```bash
awk '{print $1}' file.txt
```
Processes structured text by columns/fields — here it prints the first column.

```bash
sort file.txt
sort -n numbers.txt
```
Sorts lines alphabetically (or `-n` numerically).

```bash
wc -l file.txt
```
Counts lines (or words/characters with `-w`/`-c`) in a file.

---

## 🗜️ Compression & Archiving

```bash
tar -czvf archive.tar.gz folder/
tar -xzvf archive.tar.gz
```
Creates (`-c`) or extracts (`-x`) a compressed archive. `-z` = gzip, `-v` = verbose, `-f` = filename.

```bash
zip -r archive.zip folder/
unzip archive.zip
```
Compresses or extracts `.zip` files — a common cross-platform format.

---

## 👤 User Management

```bash
whoami
```
Displays the currently logged-in username.

```bash
sudo adduser john
```
Creates a new user account.

```bash
passwd john
```
Changes a user's password.

```bash
su - username
```
Switches to another user account.

---

## 🖥️ System Control

```bash
sudo systemctl restart nginx
sudo systemctl status nginx
```
Manages system services — start, stop, restart, or check status (e.g., web servers, databases).

```bash
sudo reboot
sudo shutdown now
```
Restarts or powers off the system.

```bash
history
```
Shows a list of previously run commands — press `!123` to rerun command #123.

---

## 🔗 Pipes, Redirection & Combining Commands

```bash
ls -la | grep ".txt"
```
The pipe `|` sends the output of one command as input to another — here, filtering `ls` output for `.txt` files.

```bash
echo "Hello" > file.txt
echo "World" >> file.txt
```
`>` writes output to a file (overwrites). `>>` appends to a file without overwriting.

```bash
command1 && command2
```
Runs `command2` only if `command1` succeeds — useful for chaining dependent steps.

```bash
man ls
```
Opens the manual page for a command — the built-in help/reference for almost every Linux command.

---

## ⌨️ Terminal Keyboard Shortcuts

These work in most Linux shells (bash/zsh) and save a ton of time once memorized.

### Navigating & Editing the Command Line
| Shortcut | What It Does |
|---|---|
| `Ctrl + A` | Move cursor to the **beginning** of the line |
| `Ctrl + E` | Move cursor to the **end** of the line |
| `Ctrl + U` | Delete everything **before** the cursor |
| `Ctrl + K` | Delete everything **after** the cursor |
| `Ctrl + W` | Delete the **word** before the cursor |
| `Alt + B` | Move back one word |
| `Alt + F` | Move forward one word |
| `Ctrl + Left / Right` | Jump word-by-word (in many terminals) |

### Process & Program Control
| Shortcut | What It Does |
|---|---|
| `Ctrl + C` | **Kill/interrupt** the currently running command |
| `Ctrl + Z` | **Suspend/pause** the current process (resume with `fg`) |
| `Ctrl + D` | Exit the current shell / send "end of input" (EOF) |
| `Ctrl + L` | Clear the terminal screen (same as `clear`) |

### History & Search
| Shortcut | What It Does |
|---|---|
| `Ctrl + R` | **Reverse search** through command history — type to search, press again to cycle |
| `↑ / ↓` | Move backward/forward through previous commands |
| `!!` | Re-run the **last** command |
| `!123` | Re-run command number `123` from `history` |
| `Tab` | Auto-complete file names, folder names, or commands |
| `Tab Tab` | Show **all** possible completions when there's more than one match |

### Copy, Paste & Misc
| Shortcut | What It Does |
|---|---|
| `Ctrl + Shift + C` | Copy (in most terminal apps — `Ctrl+C` alone is interrupt, not copy) |
| `Ctrl + Shift + V` | Paste (in most terminal apps) |
| `Ctrl + Insert` | Copy (alternative in some terminals) |
| `Shift + Insert` | Paste (alternative in some terminals) |
| `Ctrl + Alt + T` | Open a new terminal window (common in GUI desktop environments like Ubuntu) |
| `Ctrl + Shift + T` | Open a new terminal **tab** |

### Inside `less` / `man` pages
| Shortcut | What It Does |
|---|---|
| `Space` | Scroll down one page |
| `b` | Scroll back one page |
| `/text` | Search forward for "text" |
| `n` | Jump to the next search match |
| `q` | Quit and return to the terminal |

### Inside `nano`
| Shortcut | What It Does |
|---|---|
| `Ctrl + O` | Save (write out) the file |
| `Ctrl + X` | Exit nano |
| `Ctrl + K` | Cut the current line |
| `Ctrl + U` | Paste the cut line |
| `Ctrl + W` | Search within the file |

### Inside `vim` (basics)
| Shortcut | What It Does |
|---|---|
| `i` | Enter **Insert mode** (start typing) |
| `Esc` | Return to **Normal mode** |
| `:w` | Save the file |
| `:q` | Quit |
| `:wq` or `ZZ` | Save and quit |
| `:q!` | Quit **without** saving |
| `dd` | Delete the current line |
| `u` | Undo last action |

---

### 📝 Tips for Learning
- Start with **navigation** and **file management** — you'll use them constantly.
- Use `man <command>` or `<command> --help` any time you forget the options.
- Practice in a safe sandbox (like a virtual machine or WSL) before running destructive commands (`rm -r`, `chmod`, `kill -9`) on anything important.
