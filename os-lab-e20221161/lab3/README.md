# Lab 3 — Wildcards, Hard Links and Symbolic Links: Individual Report

- **Student name:** KEO Siengheng
- **Student ID:** e20221161
- **Ubuntu username:** gic-keo-siengheng

## My Values

- `name = river`
- `tag = saved`
- `v1 = 377`
- `v2 = 379`

## Evidence Files

- `evidence/wildcards.txt`
- `evidence/links.txt`
- `evidence/replacement.txt`

## What I Did

In this lab, I learned how to use wildcards to find files with matching names. I also learned how to create hard links and symbolic links.

First, I used wildcards to select files. Wildcards help me find files without typing every full file name.

Next, I created a file called `river.txt`. I also created a hard link called `river-hard.txt` and a symbolic link called `river-soft.txt`.

After that, I renamed `river.txt` to `river-saved.txt`. The symbolic link could not find the old file because its target name had changed. I then created a new `river.txt` with new content.

Finally, I fixed the symbolic link by changing its target to `river-saved.txt`. I checked the links again to make sure they worked.

## What I Learned

A wildcard helps me find several files using a matching pattern.

A hard link points to the same file data as the original file. Both names refer to the same inode.

A symbolic link points to another file by its path. If the target file is renamed or moved, the symbolic link may stop working.

I also learned how to fix a broken symbolic link by updating its target.

## What I Found

When I renamed `river.txt`, the symbolic link became broken because it still pointed to the old file name.

The hard link still referred to the original file data. After creating a new `river.txt`, it was a different file from the old one.

I fixed the symbolic link by pointing it to `river-saved.txt`.

## Conclusion

This lab helped me understand how Linux handles file names, hard links, and symbolic links. I also learned that hard links and symbolic links work in different ways. Practicing these commands helped me become more confident when managing files in Linux.

## Plus / Challenge

Not completed.
