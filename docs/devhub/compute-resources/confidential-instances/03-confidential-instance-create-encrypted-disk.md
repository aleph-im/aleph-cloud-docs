# Creating an Encrypted Disk Image

This guide walks you through the process of creating an encrypted virtual machine disk image for confidential computing on Aleph Cloud. The encrypted disk ensures that even the compute resource node running your instance cannot access, read, or modify its content.

::: warning Legacy full-disk flow
Steps 1–9 describe the legacy full-disk image flow: a partitioned image with GRUB, an initramfs, and an encrypted OS partition. It is used by the legacy AMD SEV workflow.

The current SEV-SNP `aleph instance create --encrypt-rootfs` flow works differently: it encrypts a plain **ext4 rootfs**, and the measured runtime chroots into it. See [SEV-SNP encrypted rootfs](#sev-snp-encrypted-rootfs) below.
:::

## Overview

The process involves:

1. Retrieving sample scripts
2. Customizing the VM
3. Fetching a base image
4. Extracting the root filesystem
5. Creating the encrypted disk
6. Testing the image (optional)
7. Uploading the disk image to IPFS
8. Registering the disk image on Aleph Cloud

## Prerequisites

Before starting, ensure you have completed all the [requirements](/devhub/compute-resources/confidential-instances/02-confidential-instance-requirements) for confidential computing.

## Step-by-Step Guide

### 1. Retrieving the Scripts

Download the necessary sample scripts from the Aleph VM repository:

```bash
wget https://raw.githubusercontent.com/aleph-im/aleph-vm/main/examples/example_confidential_image/build_debian_image.sh
wget https://raw.githubusercontent.com/aleph-im/aleph-vm/main/examples/example_confidential_image/setup_debian_rootfs.sh
```

These scripts are specifically designed to create an encrypted VM image for confidential computing purposes. They will:

- Create an encrypted partition
- Set up a boot partition
- Generate the required initramfs for decrypting the encrypted partition during boot

The resulting disk image is designed to work with the custom OVMF (Open Virtual Machine Firmware) used by Aleph Cloud, which can receive the decryption key securely and pass it to GRUB for disk decryption.

### 2. Customizing the VM

You can customize your VM by modifying the `setup_debian_rootfs.sh` script. This script is executed within the VM's chroot environment, allowing you to tailor the system to your needs.

It is strongly recommended to at least add a user with both a password and an SSH key in the sudo group. You can also:

- Install additional software
- Modify the default configuration
- Set up application-specific settings

Simply add your custom instructions at the end of the `setup_debian_rootfs.sh` script.

### 3. Fetch a Base Image

For this example, we'll use Debian 12. It's recommended to start from the genericcloud image, as it contains cloud-init, which is used to set up the network when launching the VM:

```bash
wget https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-genericcloud-amd64.qcow2
```

::: info Note
The CRN relies on cloud-init being enabled (which it is by default). Other cloud-init features can be disabled if not needed.
:::

### 4. Extract the Root Filesystem

Mount the raw image with `guestmount`:

```bash
sudo mkdir -p /mnt/debian
sudo guestmount \
  --format=qcow2 \
  -a ./debian-12-genericcloud-amd64.qcow2 \
  -o allow_other \
  -i /mnt/debian
```

Copy the root filesystem to a directory, preserving proper permissions with the `--archive` option:

```bash
export ROOT_DIR=./extracted
mkdir ${ROOT_DIR}
sudo cp --archive /mnt/debian/* ${ROOT_DIR}
```

Clean up the mount:

```bash
sudo guestunmount /mnt/debian
sudo rm -r /mnt/debian
```

### 5. Create the Encrypted Disk

Run the build script to create the image with the encrypted disk:

```bash
bash ./build_debian_image.sh --rootfs-dir $ROOT_DIR -o ~/destination-image.img --password your-secure-password
```

::: warning Important
The password option is the _secret_ password key with which the disk will be encrypted. You will need this password to launch the VM. Store it securely and don't forget it!
:::

::: tip Debugging
To debug the image creation, pass the `-x` option to bash in front of the script name:

```bash
bash -x ./build_debian_image.sh --rootfs-dir $ROOT_DIR -o ~/destination-image.img --password your-secure-password
```

:::

### 6. Test Your Image (Optional)

You can test your confidential VM locally using QEMU:

```bash
sudo qemu-system-x86_64 \
  -drive format=raw,file=~/destination-image.img \
  -enable-kvm \
  -m 2048 \
  -nic user,model=virtio \
  -nographic \
  -serial mon:stdio \
  -drive if=pflash,format=raw,unit=0,file=/usr/share/ovmf/OVMF.fd,readonly=on
```

::: info Note
After entering your password, you might need to wait a minute or so for the disk to decrypt and boot.
:::

To exit QEMU: press `Ctrl + a`, then `x`, and then `[Enter]`.

This is a good opportunity to make final customizations:

- Add your user and SSH key
- Install additional programs
- Configure services

### 7. Upload the Disk Image to IPFS

Upload the disk file you created to IPFS. You can use an IPFS interface or `curl`:

```bash
curl -L -X POST -F file=@~/destination-image.img "http://ipfs-2.aleph.im/api/v0/add"
```

This will return an IPFS hash that you'll need for the next step.

### 8. Register the Disk Image on Aleph Cloud

Pin the IPFS file on Aleph Cloud using the [Aleph CLI](/devhub/sdks-and-tools/aleph-cli/):

```bash
aleph file pin <ipfs-hash>
```

Replace `<ipfs-hash>` with the hash you received in the previous step.

### 9. Verify the Registration

Check that your file is properly registered and get its ItemHash (which you'll need when creating the instance):

```bash
aleph file list
```

Look for your file in the output and note the ItemHash.

## SEV-SNP Encrypted Rootfs

The current `aleph instance create --encrypt-rootfs` flow encrypts a plain ext4
rootfs, uploads the LUKS2 container, and injects the passphrase after attestation.
It does not create a full boot disk: the measured runtime mounts the rootfs,
chroots into it, and starts its `/sbin/init`.

::: danger The rootfs init must stay in the foreground
The runtime starts `/sbin/init` from the rootfs as a child process, not as PID 1.
The init must stay in the foreground. Standard systemd cannot run in this
environment: a Debian or Ubuntu `/sbin/init` that points to systemd exits
immediately and the VM powers off with:

```text
init: starting /sbin/init from rootfs
init: /sbin/init exited; powering off
```

Do not use a stock systemd cloud image as the `--encrypt-rootfs` source. Use a
foreground init that starts the service the VM should run.
:::

A minimal foreground init for an SSH-only test looks like this:

```sh
#!/bin/sh
# /sbin/init inside the encrypted rootfs
mkdir -p /dev/pts
mount -t devpts devpts /dev/pts 2>/dev/null || true
[ -e /dev/ptmx ] || ln -s pts/ptmx /dev/ptmx
ssh-keygen -A
mkdir -p /run/sshd
exec /usr/sbin/sshd -D -e
```

Fresh Debian/Ubuntu rootfs images, including debootstrap ones, do not have SSH
host keys; `ssh-keygen -A` generates any missing keys before `sshd` starts.
The `devpts` mount is required for interactive SSH sessions; without it,
`sshd` reports `PTY allocation request failed`.

::: warning Image changes vs. running guest
The INSTANCE message points to an immutable image hash. Mounting `devpts` in a
running guest only fixes the current boot; it does not change the image. Write
the fix into `/sbin/init`. If the instance rootfs is host-persistent, that edit
persists for that instance, but new instances and reinstalls still use the
original image. Rebuild and re-upload the image for future deployments.
:::

### Build the Plain ext4 Rootfs

The input for `--encrypt-rootfs` is a plain ext4 filesystem, not a partitioned
disk. A minimal Debian 13 rootfs can be built with `debootstrap`:

```bash
sudo apt-get install debootstrap e2fsprogs
sudo debootstrap --variant=minbase \
  --include=openssh-server,ca-certificates,iproute2 \
  trixie /mnt/rootfs http://deb.debian.org/debian
```

For Debian 12, use `bookworm` instead of `trixie`.

Install the SSH public key that should be able to log in:

```bash
sudo mkdir -p /mnt/rootfs/root/.ssh
sudo cp ~/.ssh/id_ed25519.pub /mnt/rootfs/root/.ssh/authorized_keys
sudo chmod 700 /mnt/rootfs/root/.ssh
sudo chmod 600 /mnt/rootfs/root/.ssh/authorized_keys
```

Replace the distribution init with the foreground init:

```bash
sudo rm -f /mnt/rootfs/sbin/init
sudo tee /mnt/rootfs/sbin/init >/dev/null <<'EOF'
#!/bin/sh
mkdir -p /dev/pts
mount -t devpts devpts /dev/pts 2>/dev/null || true
[ -e /dev/ptmx ] || ln -s pts/ptmx /dev/ptmx
ssh-keygen -A
mkdir -p /run/sshd
exec /usr/sbin/sshd -D -e
EOF
sudo chmod 755 /mnt/rootfs/sbin/init
```

Create the ext4 image:

```bash
sudo truncate -s 10G ./debian13-rootfs.ext4
sudo mkfs.ext4 -F -L debian13-rootfs -d /mnt/rootfs ./debian13-rootfs.ext4
sudo e2fsck -f ./debian13-rootfs.ext4
```

The CLI requires at least one SSH key on the INSTANCE message: pass
`--ssh-pubkey-file`, `--ssh-key`, or have at least one key registered with
`aleph account ssh-key`; if none are available, creation fails.

For SNP instances the CRN ignores message-borne `authorized_keys` as
unmeasured host input. The key that actually authenticates is the one baked
into `/root/.ssh/authorized_keys` above, so pass the same key through the
message flags to satisfy the CLI and bake it into the rootfs.

The runtime provides `/proc`, `/sys`, `/dev`, and a secrets directory inside
the chroot. Injected secrets are available under `/tmp/secrets`; the LUKS
passphrase is consumed as `/tmp/secrets/luks_passphrase`.

Create the encrypted instance:

```bash
aleph instance create <name> \
  --encrypt-rootfs ./debian13-rootfs.ext4 \
  --passphrase-file ./luks-passphrase \
  --confidential --tee sev-snp \
  --runtime snp-1.2 \
  --size 4vcpu-8gb \
  --crn-hash <CRN_HASH> \
  --ssh-pubkey-file ~/.ssh/id_ed25519.pub
```

For a confidential GPU instance, use the `--confidential-gpu blackwell` and
`--confidential-gpu-model 10de:2bb5` flags with the `snp-gpu-1.1` runtime. The
full copy-pasteable command is in the
[SEV-SNP deployment guide](/devhub/compute-resources/confidential-instances/04-confidential-instance-deploy#sev-snp-confidential-instance).

`--crn-hash` is the create-time placement flag and takes a node hash. On
`instance start` and `instance unlock`, `--crn` targets the CRN and accepts a
node hash or a CRN URL.

::: info GPU driver compatibility
The `snp-gpu-1.1` runtime advertises NVIDIA driver `595.71.05`. A userspace
driver from an older distribution release may not match the runtime's kernel
driver. Confirm the userspace NVIDIA version in the rootfs before relying on
CUDA or `nvidia-smi`.
:::

The CCN upload endpoint may reject files larger than its IPFS limit (currently
around 1 GiB on the official CCN). For larger images, pre-encrypt the rootfs as
LUKS2 with the same layout as `--encrypt-rootfs` (plain image rounded up to MiB
plus 64 MiB):

```bash
PLAIN=./debian13-rootfs.ext4
LUKS=./debian13-rootfs.luks
PASS=./luks-passphrase
PLAIN_MIB=$(( ($(stat -c%s "$PLAIN") + 1048575) / 1048576 ))
LUKS_MIB=$((PLAIN_MIB + 64))
truncate -s "${LUKS_MIB}M" "$LUKS"
LOOP=$(sudo losetup --find --show "$LUKS")
printf '%s' "$(cat "$PASS")" |
  sudo cryptsetup luksFormat --type luks2 --batch-mode "$LOOP" -
printf '%s' "$(cat "$PASS")" |
  sudo cryptsetup luksOpen "$LOOP" aleph-rootfs -
sudo dd if="$PLAIN" of=/dev/mapper/aleph-rootfs bs=4M conv=fsync
sudo e2fsck -fp /dev/mapper/aleph-rootfs
sudo resize2fs /dev/mapper/aleph-rootfs
sudo cryptsetup close aleph-rootfs
sudo losetup -d "$LOOP"
```

Upload the `.luks` file to IPFS and pin it. Use your own Kubo node:

```bash
ipfs add --cid-version 1 ./debian13-rootfs.luks
```

or through an IPFS HTTP endpoint:

```bash
curl -L -X POST -F file=@./debian13-rootfs.luks \
  "http://ipfs-2.aleph.im/api/v0/add"
```

Then pin the returned CID:

```bash
aleph file pin <CID>
```

The command prints the STORE item hash; if it does not, run `aleph file list`
and use the matching item hash. Create the instance with `--image
<STORE_ITEM_HASH>` instead of `--encrypt-rootfs`. The `--image` path does not
encrypt the image; it must already be the LUKS2 container expected by the
runtime.

After the instance is created, see [Deploying a Confidential Instance](/devhub/compute-resources/confidential-instances/04-confidential-instance-deploy)
for the `start` and `unlock` steps.

## Next Steps

If you followed the legacy full-disk flow above, now that you have created and
registered your encrypted disk image, you can proceed to
[creating a confidential instance](/devhub/compute-resources/confidential-instances/04-confidential-instance-deploy)
on Aleph Cloud.

If you used the SEV-SNP `--encrypt-rootfs` flow, continue with the
[SEV-SNP deployment steps](/devhub/compute-resources/confidential-instances/04-confidential-instance-deploy#sev-snp-confidential-instance).

If you encounter any issues during this process, refer to our [troubleshooting guide](/devhub/compute-resources/confidential-instances/05-confidential-instance-troubleshooting).
