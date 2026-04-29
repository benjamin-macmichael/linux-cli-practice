# Linux Troubleshooting Typing Quiz

A typing-based flashcard app for practicing Linux troubleshooting commands. Read the scenario, type the command you'd run, and get character-by-character feedback as you go. Supports both Ubuntu and RHEL/CentOS command variants.

## Features

- 50+ scenarios across 10 categories covering real-world sysadmin troubleshooting
- Ubuntu / RHEL toggle — switches the expected command for distro-specific syntax
- Character-by-character highlighting — green for correct, red for incorrect
- Hide/show answer mode — masks the command as colored blocks so you can test yourself
- Hint button — reveals the first word or two of the command
- Skip button — sends the current card to the back of the deck
- Filter by category to focus on specific areas
- Rank system that progresses from Helpdesk to Linux Wizard as you complete cards

## Categories

SSH, Disk, Networking, Processes, Permissions, Services, Users, Groups, Logs, Memory, Packages

## Commands That Differ Between Distros

- SSH service name — `ssh` (Ubuntu) vs `sshd` (RHEL)
- Auth log location — `/var/log/auth.log` (Ubuntu) vs `/var/log/secure` (RHEL)
- System log location — `/var/log/syslog` (Ubuntu) vs `/var/log/messages` (RHEL)
- Package manager — `apt` (Ubuntu) vs `dnf` (RHEL)
- Admin group — `sudo` (Ubuntu) vs `wheel` (RHEL)
- Apache package — `apache2` (Ubuntu) vs `httpd` (RHEL)
- Apache user — `www-data` (Ubuntu) vs `apache` (RHEL)
- Package query tool — `dpkg -l` (Ubuntu) vs `rpm -q` (RHEL)

## Running Locally

No install or build step needed. Just open `index.html` in your browser.

## Tech

Vanilla HTML, CSS, and JavaScript — no frameworks or dependencies.