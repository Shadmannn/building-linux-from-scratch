# Building Linux From Scratch

As-salamu alaykum everyone!

I started this project to understand Linux more deeply. I was introduced to Linux when I first learned about cybersecurity. That led me to Kali Linux, and then I began exploring other Linux distributions. My interest kept growing, so I decided to build my own Linux system from scratch to learn how everything actually works under the hood.

Throughout this journey, I will share:

- The problems I faced and how I solved them
- The bash/shell scripts I used or modified
- Notes and other material related to the project

## About the Project

I am following the [Linux From Scratch](https://www.linuxfromscratch.org/) book, **version 13.1 (systemd)**.

## Host System

- **OS & Virtualization:** Debian 13 in VirtualBox
- **Processor:** 4 cores
- **RAM:** 8192 MB (8 GB)
- **Storage:** 60 GB
- **Video Memory:** 256 MB
- **Network:** NAT

## Required Software

The required software and development tools are listed in Chapter 2 of the LFS book. To check whether the required software is installed on my host system, I used the `version-check.sh` script (included in this repository). `version-check.sh` is from the [Linux From Scratch](https://www.linuxfromscratch.org/) book (13.1-systemd), whose computer instructions are under the MIT License. Copyright © 1999-2026 Gerard Beekmans.

I made it executable with:

```bash
chmod +x version-check.sh
```

Then I ran it in the terminal using:

```bash
bash version-check.sh
```
The scan showed that some required software was not installed yet.

![Initial software scan result](screenshots/initial_software_scan_result.png)

> **Note:** In the screenshot above, the version on the left side of `>=` is the version currently installed on the system, and the version on the right is the minimum required by LFS.
