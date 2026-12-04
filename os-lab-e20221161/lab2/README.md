# Lab 2 — Linux Navigation and File Management: Individual Report

- **Student name:** KEO Siengheng
- **Student ID:** e20221161
- **Ubuntu username:** gic-keo-siengheng
- **My values:**
  - file1 = `audit notes.txt`
  - file2 = `sales north.txt`
  - owner = `Legal`
  - reader = `Support`
  - third = `Engineering`
- **Files:** `evidence/paths.txt`, `evidence/tree.txt`, `evidence/checkpoint.txt`

## What I Did

| Step | My command | Current folder when I ran it |
|---|---|---|
| Move the first file (relative destination) | `mv -- "$file1" ../reports/` | `~/oslab-work/lab2/incoming` |
| Move the second file (absolute paths) | `mv -- "$OSLAB_WORKSPACE/lab2/incoming/$file2" "$OSLAB_WORKSPACE/lab2/reports/"` | `~/oslab-work/lab2` |
| Read the report from my reader department (relative path) | `cat "../Legal/$file1"` | `~/oslab-work/lab2/TechCorp/Support` |
| The path error I made on purpose, and its message | `cat "reports/$file1"` — No such file or directory | `~/oslab-work/lab2/TechCorp/Support` |
| The relative path that fixed it | `../../reports/audit notes.txt` | `~/oslab-work/lab2/TechCorp/Support` |

## Explanation

A correct file name can still give "No such file or directory" because Linux also needs the correct path to find the file. A relative path starts from my current folder, so it can fail when I am in the wrong location. The `mv` command moves a file to another folder, while `cp` creates another copy and keeps the original file. For example, I moved my two reports into the reports folder and copied them into the Legal department.

## What My Tests Do Not Prove

The `ls` command only shows the names of files and folders. It does not prove that two files have the same content. The `cmp` command compares two files and prints nothing when they are identical.

## Plus / Challenge

Not completed.

## AI Note

AI suggested using `../../reports/audit notes.txt` to read my report from the Support folder. I tested this command using `cat` and confirmed that it displayed the correct report content.
