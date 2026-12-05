# Building Linux From Scratch
As-salamu alaykum everyone!

I started this project to understand Linux more deeply. I was introduced to Linux when I first learned about cybersecurity. That led me to Kali Linux, and then I began exploring other Linux distributions. My interest kept growing, so I decided to build my own Linux system from scratch to learn how everything actually works under the hood. I am following the [Linux From Scratch](https://www.linuxfromscratch.org/) book, **version 13.1 (systemd)**.

Throughout this journey, I will share:
- The problems I faced and how I solved them
- The bash/shell scripts I used or modified
- Notes and other material related to the project

---

## Directory Index

Each directory below corresponds to a major phase of the LFS 13.1-systemd book and contains my detailed build notes, troubleshooting logs, custom scripts, and terminal screenshots.

| Part | Directory | Chapters | What It Covers |
| :--- | :--- | :--- | :--- |
| `Part&#8209;02` | [`./Part&#8209;02`](./Part-02) | `Ch.&nbsp;2&#8209;4` | **Preparing for the Build:** Verifying host system requirements (`version-check.sh`), partitioning & formatting the LFS disk, downloading all source packages & patches, setting up `$LFS`, and configuring the isolated `lfs` user environment. |
| `Part&#8209;03` | [`./Part&#8209;03`](./Part-03) | `Ch.&nbsp;5&#8209;7` | **Building the Cross-Toolchain & Temporary Tools:** Compiling a cross-toolchain (`Binutils`, `GCC`, `Glibc`, `Libstdc++`), cross-compiling temporary utilities to isolate the build from the host OS, entering the `chroot` environment, and building the remaining temporary tools. |
| `Part&#8209;04` | [`./Part&#8209;04`](./Part-04) | `Ch.&nbsp;8&#8209;11` | **Building the LFS System:** Compiling and installing all final system software packages (including `systemd`), configuring networking, locale, and system files, compiling the **Linux 7.1.8 kernel**, and setting up **GRUB** to make the OS bootable. |

*(Note: **Part I (Introduction)** covers book conventions, changelogs, and prerequisites, and **Part V (Appendices)** serves as a reference for dependencies, acronyms, and licenses.)*

---

## Download & Run My LFS Build

1. Download the LFS build image from the link below.
2. Open any virtualization software (such as VirtualBox, VMware, or QEMU), attach/import the image, and run it.

- **Google Drive Link:** Coming soon
