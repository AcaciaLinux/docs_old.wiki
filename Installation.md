# AcaciaLinux Installation

The core installation package is currently not available. The package will soon be distributed as a tarball.

## The virtual machine

Currently it is recommended to test AcaciaLinux in a virtual machine. At the moment, we do not build a universal kernel, so the Kernel may not boot and we do not take any responsibility for any damage you may cause to your computer by testing this distribution.

### Qemu

Qemu provides a powerful emulator to test your OS in. AcaciaLinux currently requires:

- UEFI virtual machine

- Host-CPU

- Disk BUS needs to be **SATA**

- The NIC needs to be emulated Intel E1000, others might work

## Partitioning

From a running Linux system you will have to execute some commands.

You will need 2 partitions (3 if you wish to use a swap partition):

- EFI partition (FAT32 - 250Mb)

- root parition (ext4 - ...)

- [optional] swap partition (swap - ...)

### EFI partition

You can create your EFI-partition using the following command:

```bash
mksf.fat -F32 /dev/<your partition>
```

### root partition

```bash
mkfs.ext4 /dev/<your partition>
```

### swap partition (optional)

```bash
mkswap /dev/<your partition>
```