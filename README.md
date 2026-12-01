# Lab 2: System Interaction Lab (Linux for IT Jobs)

## Objective

Acting as a Junior Linux Systems Administrator, investigate a Red Hat Enterprise Linux (RHEL) 10 server from the command line. The aim of the lab is to:

- Check how long the system has been running, its load averages and how many CPUs it has
- Identify the current terminal device and explore the `/etc` directory structure with file sizes
- Find where Linux commands live and how the shell interprets them (executable, built-in or alias)
- Review command history and use built-in documentation
- Check the date, calendar and who is logged in and what they are doing
- Pause the terminal and monitor the system in real time with `watch`
- Read the start and end of key system files

## Skills Learned

- Linux system investigation and basic health checks
- Navigating and reading system configuration under `/etc`
- Locating commands and understanding shell built-ins and aliases
- Monitoring users, uptime and load in real time
- Reading log-style and configuration files with `head` and `tail`

## Environment

- **OS:** Red Hat Enterprise Linux 10.2 (Coughlan), confirmed with `head -n 3 /etc/os-release`
- **Setup:** RHEL 10 virtual machine, GNOME Terminal, standard user account
- **CPUs:** 8 (from `nproc`)

---

## Steps

### 1. System Uptime & CPU Load

| Task | Command | What it does |
|---|---|---|
| 1.1 Show how long the system has been running and its load averages | `uptime` | Shows the current time, time since boot, logged-in users and the 1, 5 and 15 minute load averages |
| 1.2 Show how many processing units are available | `nproc` | Prints the number of CPU cores available. Result: **8** |

![uptime, nproc, tty and tree -s /etc](screenshots/01-uptime-nproc-tty-tree-size.png)

### 2. Terminal & Directory Structure

| Task | Command | What it does |
|---|---|---|
| 2.1 Identify the terminal device for the current shell | `tty` | Prints the terminal device. Result: **/dev/pts/0** (a pseudo-terminal) |
| 2.2 Show the `/etc` directory tree with file sizes | `tree -s /etc` and `tree -h /etc` | `-s` shows each file's size in bytes, `-h` shows it in readable units (K, M). Result: **391 directories, 2147 files** |

The `tree -s /etc` output is in the screenshot above. The `tree -h /etc` output with readable sizes:

![tree -h /etc](screenshots/02-tree-human-readable-etc.png)

### 3. Finding Linux Commands

| Task | Command | What it does |
|---|---|---|
| 3.1 Find the executable path of `ls` | `which ls` | Shows the full path of the program that runs |
| 3.2 Locate the `ls` and `bash` binaries and related files | `whereis ls bash` | Lists binary, source and man page locations |
| 3.3 Check whether `cd` is built-in or external | `type cd` | Shows that `cd` is a shell built-in |
| 3.4 See how the shell interprets `ls` | `type ls` | Shows that `ls` is an alias (for example `ls --color=auto`) |

### 4. Command History & Documentation

| Task | Command | What it does |
|---|---|---|
| 4.1 Show the last 10 commands entered | `history 10` | Lists the 10 most recent commands from shell history |
| 4.2 One-line description of `passwd` | `whatis passwd` | Prints the short man page description |
| 4.3 Description of `uptime` | `whatis uptime` | Prints the short man page description |

### 5. Date, Calendar & Logged-In Users

| Task | Command | What it does |
|---|---|---|
| 5.1 Show the current date and time | `date` | Prints the system date and time |
| 5.2 Show only the current year | `date +%Y` | Formats the output to the four-digit year |
| 5.3 Show the calendar for December 2026 | `cal 12 2026` | Prints that month's calendar |
| 5.4 See which users are logged in | `who` | Lists logged-in users, their terminal and login time. Result: `iyanu` on `tty2` |
| 5.5 See logged-in users and what they are doing | `w` | Adds uptime, load, idle time and the running process for each user |

The `who` and `w` output is in the screenshot under section 7.

### 6. Delays & System Monitoring

| Task | Command | What it does |
|---|---|---|
| 6.1 Pause the terminal for 5 seconds | `sleep 5` | Waits 5 seconds before returning the prompt |
| 6.2 Show the date and time every second | `watch -n 1 date` | Re-runs `date` every 1 second until stopped with Ctrl+C |
| 6.3 Show uptime every 3 seconds | `watch -n 3 uptime` | Re-runs `uptime` every 3 seconds to monitor load live |

`watch -n 1 date` refreshing every 1.0 second:

![watch -n 1 date](screenshots/03-watch-date-every-1s.png)

`watch -n 3 uptime` refreshing every 3.0 seconds:

![watch -n 3 uptime](screenshots/04-watch-uptime-every-3s.png)

`sleep 5` is in the command list in the section 7 screenshot.

### 7. Viewing File Contents

| Task | Command | What it does |
|---|---|---|
| 7.1 First 5 lines of `/etc/passwd` | `head -n 5 /etc/passwd` | Shows the first system accounts, starting with `root` |
| 7.2 Last 5 lines of `/etc/passwd` | `tail -n 5 /etc/passwd` | Shows the most recently added accounts, including local users |
| 7.3 First 3 lines of `/etc/os-release` | `head -n 3 /etc/os-release` | Confirms the OS name, version and release type |
| 7.4 Last 10 lines of `/etc/services` | `tail -n 10 /etc/services` | Shows the last service names mapped to port numbers and protocols |

![who, w, sleep, watch, head and tail](screenshots/05-users-sleep-and-file-contents.png)

---

## Objectives Achieved

| Objective | Shown by | Proof |
|---|---|---|
| Check uptime, load and CPU count | `uptime`, `nproc` | Up 2 min, load 0.58 / 0.52 / 0.22, 8 CPUs (section 1) |
| Identify the terminal and explore `/etc` with sizes | `tty`, `tree -s`, `tree -h` | `/dev/pts/0`, 391 directories and 2147 files listed with sizes (section 2) |
| Find commands and how the shell reads them | `which`, `whereis`, `type` | `ls` path located, `cd` identified as a built-in and `ls` as an alias (section 3) |
| Review history and documentation | `history`, `whatis` | Last 10 commands listed and one-line descriptions of `passwd` and `uptime` (section 4) |
| Check date, calendar and logged-in users | `date`, `cal`, `who`, `w` | `iyanu` logged in on `tty2` since 21:06 (section 5) |
| Pause and monitor the system live | `sleep`, `watch` | `watch` refreshing every 1.0s and 3.0s (section 6) |
| Read key system files | `head`, `tail` | `/etc/passwd`, `/etc/os-release` (RHEL 10.2) and `/etc/services` output (section 7) |

**Result:** The RHEL 10 server was investigated from the terminal: its uptime, load, CPU count, terminal, `/etc` layout, logged-in users, live activity and key configuration files were all checked and documented.

#LinuxForITJobs
