# Bash for SCO OpenServer 5

The shell you know from Linux: command history and Tab completion that work, arrays, `[[ ]]` tests, and the other features that scripts written for Linux expect.

This is GNU Bash 5.3, packaged by SCO Expert and tested on OpenServer 5.0.5, 5.0.6 and 5.0.7. It needs nothing else installed, and SCO's own shells stay as they are.

**[Download Bash 5.3](https://github.com/scoexpert/Bash-for-SCO-OpenServer-5/releases/latest)** · [More SCO OpenServer 5 binaries](https://scoexpert.com/guides/sco-openserver-5-binaries/)

## Install

As root, in an empty directory on the SCO machine, download the package with [our curl](https://github.com/scoexpert/curl-for-SCO-OpenServer-5):

```sh
/usr/local/bin/curl -LO https://github.com/scoexpert/Bash-for-SCO-OpenServer-5/releases/download/v5.3.20/bash-5.3.20-vols.tar.gz
```

Or download it on another machine and copy it over. Then, in the same directory:

```sh
gunzip -c bash-5.3.20-vols.tar.gz | tar xf -
/etc/custom -i -z `pwd`/bash-5.3.20-vols -p Scoexpert:BASH
/etc/custom -v strict -p Scoexpert:BASH
/usr/local/bin/bash --version
```

The third command should report 0 discrepancies, and the last one should show 5.3.20. If it doesn't, the reason is in `/var/adm/bash-ccs.log`.

## If you already have a bash

**Our Bash 5.2** is in `/usr/local/bash-5.2` and can stay there. The two don't share any files. To remove 5.2 later, first check that nobody logs in with it, because they would be locked out:

```sh
grep bash-5.2 /etc/passwd
/etc/custom -p Tachytelic:BASH -r
```

If you unpacked 5.2 by hand, it isn't in `custom`. Leave it there, or delete the directory once nothing uses it.

**If `/usr/local/bin/bash` already exists**, perhaps as a link to an older version, the package won't replace it. Move it aside before you install:

```sh
mv /usr/local/bin/bash /usr/local/bin/bash.old
```

If anyone logs in with `/usr/local/bin/bash`, root included, stay logged in until the new one is installed and shows its version.

## Use it

Type `/usr/local/bin/bash` to start it. Put `/usr/local/bin` in your `PATH` and `bash` is enough. In a script, make this the first line:

```sh
#!/usr/local/bin/bash
```

A few things that `sh` and `ksh` on OpenServer can't do:

```bash
declare -A port=([web]=80 [mail]=25)          # look things up by name
echo "${port[mail]}"

mapfile -t users < <(cut -d: -f1 /etc/passwd)  # a whole file into an array
echo "${#users[@]} users, the first is ${users[0]}"

name=invoice.txt
echo "${name^^} ${name%.txt}.pdf"             # INVOICE.TXT invoice.pdf

shopt -s globstar
ls /etc/**/*.conf                             # look in every directory below
```

It works as a login shell too. Keep root on `/bin/sh`. When the machine starts in single-user mode, `/usr/local` may not be there yet.

The full manual is plain text: `more /opt/K/Scoexpert/BASH/5.3.20/share/doc/bash/bash.txt`

## What's new since 5.2

- Bash 5.3 with all twenty official patches, where the last release was 5.2 with none
- Tested on 5.0.5 and 5.0.6 as well as 5.0.7
- Installs as `/usr/local/bin/bash`, so there is no long path to type
- `${ command; }` puts a command's output in a variable without starting another process, which is slow on OpenServer
- `GLOBSORT` sorts file names by size or date: `GLOBSORT=-mtime` puts the newest first
- The manual is included as plain text

## Good to know

- **One pattern fault:** inside `[[ text =~ pattern ]]`, two named classes in the same brackets match nothing, and there is no error message. `[[:alpha:][:blank:]]` fails even on a letter. The fault is in OpenServer's own C library, so every bash on OpenServer has it. Write `[a-zA-Z ]` instead, or `([[:alpha:]]|[[:blank:]])`. One class on its own works.
- **Limits:** files up to 2 GB and dates up to January 2038, as everywhere on OpenServer. Accented letters and other UTF-8 characters are treated as separate bytes.
- **Earlier versions** are still available: [Bash 5.2](https://github.com/scoexpert/Bash-for-SCO-OpenServer-5/releases/tag/v2.0.1) and [Bash 3.2.57](https://github.com/scoexpert/Bash-for-SCO-OpenServer-5/releases/tag/v1.0.0).

## Remove

```sh
/etc/custom -p Scoexpert:BASH -r
```

If an account still logs in with `/usr/local/bin/bash`, the package refuses to go, because that account would be locked out. `custom` may not say so. The names are in `/var/adm/bash-ccs.log`. Give them another shell, then remove it again.

## Check it

[test-bash.sh](test-bash.sh) in this repository runs 48 checks. The last line should say `PASS: 48   FAIL: 0`:

```sh
sh test-bash.sh /usr/local/bin/bash
```

## Source

`bash-5.3.20-source.tar.gz` on the [release page](https://github.com/scoexpert/Bash-for-SCO-OpenServer-5/releases/latest) has the original source, the twenty official patches and our two small changes. The changes, and how it was built, are also in [sco](sco/README).

## Licence

Bash is free to use and share under the [GNU GPL version 3](LICENCE).
