# vmctl

Small CLI for one KVM/libvirt host: clone a base VM, update bases through the QEMU guest agent, list VMs, archive a VM.

Requires Python ≥ 3.11 (standard library only) and `virsh`, `virt-clone`, `qemu-img` (`libvirt-clients`, `virtinst`, `qemu-utils`).

## Install

    sudo install -m 755 vmctl /usr/local/bin/vmctl

## Config

Run `vmctl config init` to create a template at the default location (`--force` overwrites an existing file; `--config FILE` picks another path). The file is `~/.config/vmctl/config.toml` (under sudo: the invoking user's home):

```toml
uri         = "qemu:///system"              # optional
vm_dir      = "/var/lib/libvirt/images"     # optional, where clone disks go
archive_dir = "/srv/vm-archives"            # required

[bases.kali]
domain = "kali-base"
os     = "linux"                            # or "windows"
```

## Usage

    vmctl [--config FILE] [-v] clone <base> <new-name> [--start]
    vmctl [--config FILE] [-v] update <base>... | --all [--keep-running]
    vmctl [--config FILE] [-v] list [--archives]
    vmctl [--config FILE] [-v] archive <vm> [--keep] [--force]

    vmctl [--config FILE] config init [--force]
    vmctl [--config FILE] config validate

`config validate` checks syntax, unknown keys and types (exit 1 with the key named on error), then warns if `vm_dir`/`archive_dir` are missing or unwritable or a base's libvirt domain doesn't exist.

Update logs go to `~/.cache/vmctl/logs/`. Exit codes: 0 ok, 1 error, 2 usage.

## One-time setup of a base VM

- Add the agent channel (virt-manager does this for new VMs):
  `virt-xml <domain> --add-device --channel unix,target.type=virtio,target.name=org.qemu.guest_agent.0`
- Kali: `sudo apt install qemu-guest-agent && sudo systemctl enable --now qemu-guest-agent`
- Windows: install `virtio-win-guest-tools.exe` from the virtio-win ISO.
- Add the base to the config.

Renaming a Kali clone from inside it:

    sudo hostnamectl set-hostname <name> && sudo sed -i "s/^127.0.1.1.*/127.0.1.1\t<name>/" /etc/hosts && sudo rm /etc/machine-id && sudo systemd-machine-id-setup && sudo reboot

## Restoring an archive (manual)

1. `tar -xf <vm>-<ts>.vmarchive.tar -C /tmp/restore`
2. Copy the `*.qcow2` disks to `vm_dir`.
3. Fix the disk paths in `domain.xml` if needed.
4. `virsh define domain.xml`
5. Copy `nvram.fd` back to the path named in `<nvram>` and `tpm/` to `/var/lib/libvirt/swtpm/<uuid>/` if present.
