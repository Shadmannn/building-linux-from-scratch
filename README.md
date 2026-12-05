# Building Linux From Scratch
As-salamu alaykum everyone!

I started this project to understand Linux more deeply. I was introduced to Linux when I first learned about cybersecurity. That led me to Kali Linux, and then I began exploring other Linux distributions. My interest kept growing, so I decided to build my own Linux system from scratch to learn how everything actually works under the hood.
Throughout this journey, I will share:
- The problems I faced and how I solved them
- The bash/shell scripts I used or modified
- Notes and other material related to the project

## About the Project
I am following the Linux From Scratch book, **version 13.1 (systemd)**.

---

## Directory Index

Each directory below corresponds to a major phase of the LFS 13.1-systemd book and contains my detailed build notes, troubleshooting logs, custom scripts, and terminal screenshots.

| Part | Directory | Chapters | What It Covers |
| :--- | :--- | :--- | :--- |
| **Part-02** | [`./Part-02`](./Part-02) | Ch. 2 – 4 | **Preparing for the Build:** Verifying host system requirements (`version-check.sh`), partitioning & formatting the LFS disk, downloading all source packages & patches, setting up `$LFS`, and configuring the isolated `lfs` user environment. |
| **Part-03** | [`./Part-03`](./Part-03) | Ch. 5 – 7 | **Building the Cross-Toolchain & Temporary Tools:** Compiling a cross-toolchain (`Binutils`, `GCC`, `Glibc`, `Libstdc++`), cross-compiling temporary utilities to isolate the build from the host OS, entering the `chroot` environment, and building the remaining temporary tools. |
| **Part-04** | [`./Part-04`](./Part-04) | Ch. 8 – 11 | **Building the LFS System:** Compiling and installing all final system software packages (including `systemd`), configuring networking, locale, and system files, compiling the **Linux 7.1.8 kernel**, and setting up **GRUB** to make the OS bootable. |

*(Note: **Part I (Introduction)** covers book conventions, changelogs, and prerequisites, and **Part V (Appendices)** serves as a reference for dependencies, acronyms, and licenses.)*

---

## Download & Run My LFS Build

Once the build is complete, you can download the disk image / system archive from Google Drive and boot it in a virtual machine (such as VirtualBox or QEMU) or write it to a drive:

- **Google Drive Link:** Coming soon
