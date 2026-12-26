# cDarzi OS

cDarzi is a minimal, bootable x86_64 Linux environment. The repository builds a hybrid BIOS/UEFI ISO with GitHub Actions.

The image contains:

- Linux kernel (default: `6.12.6`)
- Statically linked BusyBox (default: `1.36.1`)
- A small initramfs with the cDarzi PID 1 startup script
- GRUB boot menu with normal and verbose-debug entries
- BIOS and UEFI boot support through `grub-mkrescue`

This first build is a command-line Linux system. It does not include a graphical desktop, a package manager, or a persistent disk installation. The shell runs from RAM; changes made during a session are not saved after reboot.

## Build the ISO

1. Open the **ratinmv/cdarzi** repository on GitHub.
2. Select the **Actions** tab.
3. If GitHub asks you to enable workflows, enable them.
4. Select **Build cDarzi ISO** in the workflow list.
5. Select **Run workflow**.
6. Keep the default versions or enter other available Linux 6.x and BusyBox versions.
7. Press **Run workflow** and wait for the job to finish.
8. Open the completed workflow run, scroll to **Artifacts**, and download **cDarzi-ISO**.
9. Extract the downloaded ZIP archive. It contains `cDarzi.iso`.

The workflow runs on `ubuntu-24.04`. The build can take several minutes and may take longer depending on runner load.

## Booting

Write `cDarzi.iso` to a USB drive using an ISO-writing utility, or attach it to a virtual machine.

For a virtual machine, use an x86_64 guest and select either legacy BIOS or UEFI firmware. For a physical computer, choose the USB device from its boot menu. The ISO is intended to support both BIOS and x86_64 UEFI boot.

**Warning:** Writing an ISO to a USB device can erase the selected device. Verify the target drive before writing.

After booting, choose **cDarzi** from the GRUB menu. Choose **cDarzi (verbose debug)** to display more kernel boot messages.

## Build inputs

| Input | Default | Description |
| --- | --- | --- |
| `kernel_version` | `6.12.6` | Linux kernel release to download and compile |
| `busybox_version` | `1.36.1` | BusyBox release to download and compile |

The workflow uploads the resulting ISO as an artifact named **cDarzi-ISO**. GitHub retains the artifact for 14 days.

## Repository layout

```text
.github/workflows/build-cdarzi.yml   GitHub Actions build
rootfs/init                          cDarzi init process
grub/grub.cfg                        GRUB boot menu
README.md                            Project documentation
```

## Current scope

cDarzi currently provides a minimal Linux boot, basic BusyBox utilities, mounted virtual filesystems, a network-interface listing, and an interactive shell. Enabling kernel wireless drivers does not itself configure Wi-Fi; network firmware and userspace network-management tools would be additional work.
