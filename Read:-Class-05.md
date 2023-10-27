# [Professor Messer: Microsoft Command Line Tools – CompTIA A+ 220-1002 – 1.4](https://www.professormesser.com/free-a-plus-training/220-1002/microsoft-command-line-tools/)

### How can you list the files in the current directory using the command prompt?
* Using the `dir` command.

### How might the “sfc” command and the “gpupdate” command help in troubleshooting on Windows?
* The System File Checker also called 'sfc' is a command that scans through all the  files to locate any that may be damaged and repairs them.
* The `gpupdate` command forces group policy updates.

### What advantages does the “robocopy” command offer over the “xcopy” command, and why is it useful for file transfers in certain situations?
* The `robocopy` command has the ability to resume file transfers if it gets interrupted anywhere in the middle.
* It is robust, good for backup, able to migrate data and do large file transfers.

### Think about any real-life scenarios from your cultural context where the use of command line tools could be beneficial. Describe one such scenario and explain how a specific command line tool would help address the situation.
* Scenario : Renaming files in Windows
Tools: `Get-ChildItem` command to get all files the current directory and next the `Rename-Item` command which can be use as script to rename each file if needed.