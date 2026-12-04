# OS Lab 1 – Introduction to Operating Systems

**Student:** KEO Siengheng  
**Username:** gic-keo-siengheng  
**Course:** Operating Systems  
**Lab:** Lab 1

## 1. Task 1 – System Information

I used `uname -a` and `lsb_release -a` to check my operating system information.

My results:

- Operating System: Ubuntu
- Ubuntu Version: 26.04.1 LTS
- Kernel Version: 7.0.0-44-generic
- Architecture: x86_64
- Hostname: i4gic-os

I learned that the kernel is the main part of an operating system. It manages the computer's hardware, memory, and running programs.

## 2. Task 2 – Files and Folders

In this task, I practised using Linux commands to create, copy, rename, and delete files.

My personal values were:

- Count: 3
- File 1: candle
- File 2: forest

Commands I used:

- `mkdir` – Creates a folder.
- `touch` – Creates a file.
- `echo` – Writes text into a file.
- `cat` – Shows the content of a file.
- `cp` – Copies a file.
- `mv` – Renames or moves a file.
- `rm` – Deletes a file.

At the end, my folder contained:

```text
task2_files/
├── candle.txt
└── forest_renamed.txt
```

I learned how to use the terminal to manage files and folders.

## 3. Task 3 – Install, Remove and Purge Software

In this task, I used `mc` (Midnight Commander) to learn how to install, remove, and completely delete a program.

I used these commands:

- `sudo apt-get update` – Updates the software list.
- `sudo apt-get install mc -y` – Installs the program.
- `sudo apt-get remove mc -y` – Removes the program but keeps its settings.
- `sudo apt-get purge mc -y` – Removes the program and its settings.

My results showed that:

1. After installing `mc`, the `/etc/mc` folder existed.
2. After removing `mc`, the `/etc/mc` folder was still there.
3. After purging `mc`, the `/etc/mc` folder was deleted.

I saved the results in `task3_apt.txt`.

I learned that **remove** deletes the program but keeps its settings, while **purge** deletes both the program and its settings.

## 4. Task 4 – Program and Process

I used the `which sleep` command to find where the sleep program is located.

My result:

```text
/usr/bin/sleep
```

I used `sleep 30 &` to run the program in the background. Then, I used `ps` to check the running process.

I learned that a program is a file stored on the computer, while a process is a program that is currently running.

Even after a process finishes, the program file is still on the computer.

## 5. Task 5 – Multitasking

My personal count was 3, so I started three sleep processes using:

```bash
sleep 300 &
```

I ran this command three times and used the following command to check them:

```bash
ps -ef | grep '[s]leep 300'
```

My results showed three sleep processes running at the same time.

I learned that an operating system can run and manage several processes at the same time. This is called multitasking.

## 6. Task 6 – Virtual Machine Detection

In this task, I checked whether my Ubuntu system was running inside a virtual machine.

I used these commands:

```bash
systemd-detect-virt
lscpu | grep -i "hypervisor vendor"
uname -r
hostname
```

My results:

- Virtualization: QEMU
- Hypervisor Vendor: No output detected
- Kernel Release: 6.17.0-5-generic
- Hostname: ubuntu

The result showed that my Ubuntu system is running inside a virtual machine using QEMU through UTM.

I learned how to check whether a computer is running on a virtual machine.

## 7. Conclusion

In this lab, I learned many basic Linux commands and how to use them in the terminal. I practised creating and managing files, installing and removing software, and checking running processes.

I also learned how multitasking works and how to check whether a system is running inside a virtual machine.

Overall, this lab helped me understand more about Linux and how an operating system works.

## 8. Screenshots

### Task 3 – APT Package Management

![Task 3 Screenshot](images/task3.png)

### Task 5 – Multitasking

![Task 5 Screenshot](images/task5.png)

### Task 6 – Virtualization Detection

![Task 6 Screenshot](images/task6.png)
