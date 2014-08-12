# Developer guide

Here are a few tips when first working on the codebase.

## Setup

It's recommended to dev from a desktop computer and connect to your ARM test board via ssh. The compilation will rarely fail on the ARM board when passing on a desktop machine, so it's reasonable to only compile locally when not testing the hardware.

In some cases when you need to iterate over a hardware feature, you'll be forced to compile on the ARM board.
To speed up the iteration cycles a small script is available to automatically sync your sources between the two machines. This also eliminates the need to edit your sources in two places and mess with git. 

Simply execute `ssh_rsync_source.sh` from the ARM board:
```shell
pushd ~ && ./ssh_rsync_source.sh pc-user@pc-ip:/home/pc-user/dev/leosac/ && popd
```

## Distcc

distcc is a powerful tool that allow cross-compilation in a distributed manner. It is strongly recommended to setup distcc when developing leosac, because standard ARM boards are very slow in the compilation stage (version 0.3 takes approx. 45 minutes on a Raspberry Pi).

A proper setup on a standard x86 machine can easily speed up the process by a factor of ten.