# Day 01 - Linux Installation & Environment

## Topics Learned

- Linux environment
- Bash shell
- PATH
- Environment variables
- .bashrc
- PS1 prompt customization
- Bash aliases
- Custom commands
- LS_COLORS

## Commands Practiced

```bash
echo $SHELL
echo $PATH
env
printenv
which bash
which zsh
echo $PS1
source ~/.bashrc
PATH

Learned that Linux searches directories listed in $PATH
when executing commands.

Added and verified:

/home/gayathri/bin
Custom Command

Created:

~/bin/hello

Made it executable using:

chmod +x ~/bin/hello

Verified using:

which hello
PS1 Customization

Created a custom Bash prompt using ANSI color codes.

Used:

36 → Cyan
33 → Yellow
File Color Customization

Configured:

Directories → Blue
.txt → White
Images → Violet
.pdf → Green
.docx → Green

Used LS_COLORS for extension-based colors.

Backup

Created a backup of .bashrc:

~/.bashrc.backup
What I Learned

Today I learned how Bash environment variables,
PATH, .bashrc, PS1, custom commands, and terminal
color customization work in Linux.



Save:


**Ctrl + O → Enter → Ctrl + X**





