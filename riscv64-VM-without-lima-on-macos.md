
I now prefer lima, see https://github.com/cakemanny/pymontrace/wiki/Development-Tips#developing-and-testing-on-non-native-architectures-eg-riscv64, but this is for posterity as it's nice sometimes to a have a record of how we managed to do something with qemu.

Based on what existed before https://canonical-ubuntu-boards.readthedocs-hosted.com/en/latest/how-to/qemu-riscv/ - but that might be useful.

## Requirements
- `qemu`: `brew install qemu`
- `docker` or equivalent

## Process

This would be the contents of a `run.sh`. We symlink it to `run-installer.sh` (`ln -s run.sh run-installer.sh`).

```sh
#!/bin/sh

# https://wiki.ubuntu.com/RISC-V/QEMU

IMG=$HOME/Downloads/ubuntu-24.04-live-server-riscv64.img
#BIOS=/usr/lib/riscv64-linux-gnu/opensbi/generic/fw_jump.bin
BIOS=opensbi/generic/fw_jump.bin

# got necessary bios + bootloader images from an ubuntu docker image

if [ "$(basename "$0")" = "run-installer.sh" ]; then
    FIRST_DRIVE="-drive file=$IMG,format=raw,if=virtio"
else
    FIRST_DRIVE=""
fi

qemu-system-riscv64 -machine virt -m 4G -smp cpus=2 -nographic \
    -bios $BIOS \
    -kernel u-boot/qemu-riscv64_smode/u-boot.bin \
    -netdev user,id=net0,hostfwd=tcp:127.0.0.1:22322-:22 \
    -device virtio-net-device,netdev=net0 \
    $FIRST_DRIVE \
    -drive file=disk,format=raw,if=virtio \
    -device virtio-rng-pci
```

Getting the u-boot and BIOS files would be a case of 

```shell
docker run -it --rm --name=vmprep ubuntu:latest
# inside:
sudo apt update
sudo apt install opensbi qemu-system-misc u-boot-qemu
```

```shell
# in a second terminal on the mac
mkdir -p u-boot/qemu-riscv64_smode/
docker cp vmprep:/usr/lib/u-boot/qemu-riscv64_smode/u-boot.bin u-boot/qemu-riscv64_smode/.
mkdir -p opensbi/generic/
docker cp vmprep:/usr/lib/riscv64-linux-gnu/opensbi/generic/fw_jump.bin opensbi/generic/.
```


To make it easy to connect to I add a host alias to the end of `~/.ssh/config`
```
Host debian-riscv64
    HostName localhost
    User dan
    Port 22322
    IdentityFile ~/.ssh/id_ed25519
    ForwardAgent yes
```