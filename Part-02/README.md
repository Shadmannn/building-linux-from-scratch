## Host System

- **OS & Virtualization:** Debian 13 in VirtualBox
- **Processor:** 4 cores
- **RAM:** 8192 MB (8 GB)
- **Storage:** 60 GB
- **Video Memory:** 256 MB
- **Network:** NAT

## Required Software

The required software and development tools are listed in section 2.2 of the LFS book. To check whether they were installed on my host system, I ran the [`version-check.sh`](version-check.sh) script included in this directory. `version-check.sh` is from the [Linux From Scratch](https://www.linuxfromscratch.org/) book (13.1-systemd), whose computer instructions are under the MIT License. Copyright © 1999-2026 Gerard Beekmans.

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

## Installing the Missing Software

The first scan showed that these tools were missing: Binutils (`ld`), Bison, Gawk, GCC, G++ (GCC C++), M4, Make and Patch. It also showed that `awk` was not GNU awk, `yacc` was not Bison, and `/bin/sh` was not Bash. LFS requires `sh` to be Bash.

Commands I used to install the missing software:

```bash
apt install binutils
apt install bison
apt install gawk build-essential
```

`build-essential` installs GCC, G++ and Make, and M4 and Patch were installed as dependencies of the other packages.

Then I checked which shell `/bin/sh` points to:

```bash
ls -lh /bin/sh
```

The output showed `/bin/sh -> dash`, so I had to switch it to `bash`. `dpkg-reconfigure dash` did not work for me, so I used a symlink instead:

```bash
ln -sf bash /bin/sh
```

After that, `ls -lh /bin/sh` showed `/bin/sh -> bash`.

## Result After Installing

I ran `bash version-check.sh` again, and all checks passed.

![Result after installing the missing software](screenshots/result_after_installed.png)
