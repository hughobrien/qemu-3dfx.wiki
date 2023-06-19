```bash
#!/usr/bin/env bash
set -euo pipefail

sleep_scale=1

monitor="socat - UNIX-CONNECT:/tmp/qemu-$(basename $PWD).sock"
cmd() { echo "$1" | $monitor; }
send() { ruby ./sendkeys "$1" | $monitor; }
slp() { sleep $(($1*$sleep_scale)); }

cmd 'change fd "sources/patcher9x-0.8.50-boot.ima"'
cmd 'boot_set a'
cmd 'system_reset'

# boot into patcher9x
slp 2
send '<ret>'
slp 5

# partition disk
send 'fdisk<ret>'
send '<ret>'
send '<ret>'
send '1<ret>'
send '<ret>'
send '<esc>'
send '<esc>'
send '<esc>'

# reset system to pick up changes
cmd 'change cd "sources/EN_WIN98SE_115_OEM_WPLUS.ISO"'
cmd 'system_reset'
slp 2
send '<ret>'
slp 5

# format CL
send 'format C: /V:win98 /Q<ret>'
slp 1
send 'yes<ret>'
slp 3

# copy installer files onto HD for patching
send 'xcopy /E /H /I D: C:\win98cd<ret>'
slp 120
send 'patch9x -auto -no-backup C:\win98cd\win98<ret>'
slp 40

# install win98 from HD
cmd 'eject cd'
cmd 'change fd "sources/Windows 98 Boot Disk.IMA"'
cmd 'system_reset'
slp 2
send '3<ret>'
send 'C:\win98cd\setup /ie /im /is /iv /nr<ret>'
slp 2
send '<ret>'
slp 10

send '<ret>'
slp 10

send '<ret>'
send '<ret>'
send 'qemu<ret>'
send '<ret>'
send '<ret>'

slp 120
cmd 'eject fd'
send '<ret>'
send '<ret>'

slp 10
send 'User<ret>'
send '<tab><ret>'
send 'VP9VVVJW7QMHY6WJK47RM2KGJ<ret>'
slp 1
send '<ret>'

slp 120
send '<tab><tab><tab><tab><tab><tab><tab>'
send '<down><down><down><down><down><down><down>'
send '<tab><tab><ret>'

```