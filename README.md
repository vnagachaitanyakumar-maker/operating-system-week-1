# Operating Systems Lab: Experiment 01

## Basic Linux File and Directory Commands

| | |
|---|---|
| **Name** | Veeraboina Naga Chaitanya Kumar |
| **Roll No** | 25MVCSER0449 |
| **Year & Semester** | II-II |
| **Section** | B |
| **Department** | Computer Science & Engineering |
| **Subject** | Operating Systems Lab |

## Aim

To practise basic Linux commands for navigating directories and managing files.

## Requirements

A Linux terminal (for example, Ubuntu or WSL).

## Commands

| Command | Purpose |
|---|---|
| `pwd` | Show the current directory |
| `ls` | List files and folders |
| `ls -l` | List with permissions, owner, size and date |
| `cd Desktop` | Move into the Desktop folder |
| `mkdir test` | Create a directory named `test` |
| `echo` | Print text to the terminal |
| `rmdir test` | Remove the empty directory `test` |
| `touch file1.txt` | Create an empty file |
| `cp file1.txt file2.txt` | Copy a file |
| `mv file2.txt file3.txt` | Rename or move a file |
| `rm file3.txt` | Delete a file |
| `cat file1.txt` | Show the whole file |
| `more file1.txt` | View a file one screen at a time |
| `head file1.txt` | Show the first 10 lines |
| `tail file1.txt` | Show the last 10 lines |
| `man ls` | Open the manual for `ls` (press `q` to quit) |

## Errors Seen in the Output

| Command | Message | Reason |
|---|---|---|
| `cp 25MVCSER0449.txt` | missing destination file operand | `cp` needs a source and a destination |
| `mkdir 25MVCSER0449.TXT` | File exists | That name was already in use |
| `mr 25MVCSER0449.TXT` | command not found | `mr` was not an available command |
| `rm 25MVCSER0449.TXT` | Is a directory | Use `rmdir` for an empty directory |
| `rm 25MVCSER0449` | No such file or directory | Nothing had that exact name |

## Result

The basic file and directory commands were executed and their behaviour was observed.
