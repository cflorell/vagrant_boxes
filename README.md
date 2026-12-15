# vagrant-boxes

Packer templates and scripts for building local Vagrant base boxes (Arch
Linux, Fedora 44, Ubuntu 26.04) used to verify Ansible playbooks in the
`ansible_nodes` repository.

Each box installs unattended under QEMU/KVM, gets a `vagrant`/`vagrant`
account with the standard [Vagrant insecure keypair](https://github.com/hashicorp/vagrant/tree/main/keys)
pre-authorized, and is packaged as a `.box` file.

## Layout

| Path | Purpose |
| --- | --- |
| `build.sh` | Generic build driver: runs `packer init`/`packer build` for `$BOX_NAME.pkr.hcl`, producing a `.box` artifact without adding it to Vagrant. |
| `build_archlinux.sh`, `build_fedora.sh`, `build_ubuntu.sh` | Wrappers setting `BOX_NAME`/`BOX_FILE` and calling `build.sh`. |
| `archlinux.pkr.hcl`, `fedora44.pkr.hcl`, `ubuntu2604.pkr.hcl` | Packer templates (QEMU builder plus `vagrant` post-processor). |
| `http/` | Boot-time files: Arch install script, Fedora kickstart (`fedora-ks.cfg`), Ubuntu autoinstall cloud-init (`user-data`/`meta-data`). |
| `publish_box.sh` | Copies a built box from `artifacts/` to shared storage, then adds it to local Vagrant. |
| `vagrant.pub` | Vagrant public key, fetched fresh by `build.sh` and injected into `authorized_keys`. |
| `artifacts/`, `build-tmp/`, `build/`, `packer_cache/`, `packer.log` | Gitignored build outputs and Packer working directories. |
| `.gitlab-ci.yml` | CI pipeline building all three boxes and publishing on `main`. |

## Requirements

- [Packer](https://developer.hashicorp.com/packer) with `qemu` and `vagrant`
  plugins
- QEMU/KVM (`qemu-system-x86_64`, hardware acceleration enabled)
- [Vagrant](https://developer.hashicorp.com/vagrant)
- `curl`

## Building

```bash
./build_archlinux.sh   # -> artifacts/archlinux.vagrant.box
./build_fedora.sh      # -> artifacts/fedora44.vagrant.box
./build_ubuntu.sh      # -> artifacts/ubuntu26.04.vagrant.box
```

Custom template:

```bash
BOX_NAME=<template-name-without-.pkr.hcl> ./build.sh
```

`build.sh` downloads the current Vagrant insecure public key, boots the ISO
headless under QEMU, waits for the unattended installer, and produces
`artifacts/<box>.vagrant.box` through Packer's `vagrant` post-processor. The
box is not added to Vagrant's local cache until `publish_box.sh` runs.

## Publishing

`publish_box.sh` copies a built artifact to shared storage (default
`/mnt/Storage3/boxes`, override with `BOX_STORAGE_DIR`) and registers it with
Vagrant:

```bash
BOX_NAME=archlinux BOX_FILE=archlinux.vagrant.box ./publish_box.sh
```

## CI

`.gitlab-ci.yml` defines one job per distro (`build_archlinux`,
`build_fedora`, `build_ubuntu`) on merge requests and manual web triggers,
using the `ansible` runner. On pushes to `main`, each job also runs
`publish_box.sh`.
