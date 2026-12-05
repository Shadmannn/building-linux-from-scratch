# Building Linux From Scratch
As-salamu alaykum everyone!

I started this project to understand Linux more deeply. I was introduced to Linux when I first learned about cybersecurity, which led me to Kali Linux and eventually other Linux distributions. As my interest grew, I decided to build my own Linux system from scratch to learn how everything actually works under the hood. I followed the [Linux From Scratch](https://www.linuxfromscratch.org/) book, **version 13.1 (systemd)**.

Throughout this journey, I documented:
- The problems I faced and how I solved them
- The bash/shell scripts I used or modified
- Notes and other material related to the project

*(Note: During this build, I also used online resources, documentation, and AI tools to troubleshoot errors, understand concepts, and help format this README.)*

---

## Directory Index

Each directory below corresponds to a major phase of the LFS 13.1-systemd book and contains my build notes, troubleshooting logs, custom scripts, and terminal screenshots.

| Part | Directory | Chapters | What It Covers |
| :--- | :--- | :--- | :--- |
| **Part‑02** | [`./Part‑02`](./Part-02) | Ch.&nbsp;2‑4 | **Preparing for the Build:** Verified host system requirements (`version-check.sh`), partitioned & formatted the LFS disk, downloaded all source packages & patches, set up `$LFS`, and configured the isolated `lfs` user environment. |
| **Part‑03** | [`./Part‑03`](./Part-03) | Ch.&nbsp;5‑7 | **Building the Cross-Toolchain & Temporary Tools:** Compiled a cross-toolchain (`Binutils`, `GCC`, `Glibc`, `Libstdc++`), cross-compiled temporary utilities to isolate the build from the host OS, entered the `chroot` environment, and built the remaining temporary tools. |
| **Part‑04** | [`./Part‑04`](./Part-04) | Ch.&nbsp;8‑11 | **Building the LFS System:** Compiled and installed all final system software packages (including `systemd`), configured networking, locale, and system files, compiled the **Linux 7.1.8 kernel**, and set up **GRUB** to make the OS bootable. |

*(Note: **Part I (Introduction)** covers book conventions, changelogs, and prerequisites, and **Part V (Appendices)** serves as a reference for dependencies, acronyms, and licenses.)*

---

## Download & Run My LFS Build

1. Download the LFS build image from the link below.
2. Open any virtualization software (such as VirtualBox, VMware, or QEMU), attach/import the image, and run it.

- **Google Drive Link:** Coming soon
