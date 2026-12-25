# Dual-Booting Pop!_OS with Windows 11 (UEFI / GPT)

A clean, verified procedure for installing Pop!_OS alongside Windows 11 on a UEFI/GPT system using `systemd-boot` with an isolated EFI System Partition (ESP).

> [!CAUTION]
> Disk partitioning carries data-loss risk. Back up important data before modifying partitions, and verify every disk number and device path (`/dev/nvme0n1pX` or `/dev/sdaX`) before running destructive commands.

## Prerequisites

- UEFI firmware with GPT disk layout (not Legacy BIOS / MBR).
- At least 50 GB of unallocated disk space (100 to 200 GB recommended for container images, local Kubernetes clusters, and VMs).
- An 8 GB or larger USB flash drive.

---

## Step 1: Create the Pop!_OS Bootable USB

1. Download the official ISO from [System76 Pop!_OS](https://pop.system76.com/):
   - **NVIDIA ISO** for systems with a dedicated NVIDIA GPU.
   - **Intel/AMD ISO** for integrated graphics or AMD GPUs.
2. Flash the ISO using [Balena Etcher](https://etcher.balena.io/) or [Rufus](https://rufus.ie/) (DD mode):
   - In Balena Etcher: **Flash from file** -> **Select target** -> **Flash**.
   - Leave any optional BalenaCloud / device-management prompts disabled.

### Troubleshooting a USB That Fails to Flash

If a USB drive contains a leftover EFI partition from a previous Linux ISO, Windows Disk Management cannot delete it and Etcher may fail. Wipe the partition table with `diskpart` in an Administrator Command Prompt:

> [!WARNING]
> Double-check the disk number in `list disk` before running `clean`. Selecting the internal SSD will wipe Windows and all data.

```cmd
diskpart
list disk
select disk X
clean
exit
```

Re-flash the ISO with Etcher after `clean` finishes.

---

## Step 2: Remove Leftover Linux Boot Entries (Optional)

Run this step only if an earlier Linux distribution was installed and left stale UEFI entries behind. Open **Command Prompt as Administrator** in Windows.

### 1. Remove Stale UEFI Firmware Entries

```cmd
bcdedit /enum firmware
```

Identify any leftover Linux entry (for example, `ubuntu`, `debian`, or `pop`) by its `identifier` GUID, then delete it:

```cmd
bcdedit /delete {GUID}
```

### 2. Remove Stale Linux Folders from the Windows ESP

Mount the Windows EFI System Partition to drive `S:`:

```cmd
mountvol S: /s
S:
cd EFI
dir
```

Remove only leftover Linux directories (for example, `ubuntu` or `debian`):

```cmd
rmdir /s /q ubuntu
```

> [!CAUTION]
> Never delete `Microsoft`, `Boot`, or OEM folders (such as `HP`, `Dell`, or `Lenovo`). Deleting them prevents Windows from booting.

Unmount the ESP when done:

```cmd
mountvol S: /d
```

---

## Step 3: Create Unallocated Disk Space in Windows

1. Open **Disk Management** (`Win + X` -> **Disk Management**).
2. If old Linux partitions exist, delete them only after completing Step 2 so the firmware does not attempt to boot a deleted GRUB binary.
3. Otherwise, right-click `C:` -> **Shrink Volume** and shrink by the desired amount (for example, `204800` MB for 200 GB).
4. **Leave the space unallocated.** Do not create a volume or format it as NTFS, FAT32, or ext4.

---

## Step 4: Understand the Pop!_OS EFI System Partition (ESP)

Unlike Ubuntu or Mint (which use GRUB), Pop!_OS uses **`systemd-boot`** and stores kernel and initramfs images directly on the ESP.

- The default Windows ESP is **100 MB**, which is too small for Pop!_OS (System76 requires at least **512 MB**; **1024 MB** is recommended to hold current and previous kernels comfortably).
- **Do not resize or extend the Windows 100 MB ESP.** Modifying the Windows ESP risks corrupting the Windows Boot Configuration Data (BCD), and Windows updates can overwrite shared ESP files.
- **Create a dedicated 1024 MB FAT32 ESP for Pop!_OS** inside your unallocated space.

> [!NOTE]
> Under the UEFI/GPT specification, an EFI System Partition does **not** need to be physically adjacent to the Windows MSR partition or placed before `C:`. Placing the new 1024 MB ESP inside the unallocated space at the end of the disk is fully valid in UEFI and avoids the high risk of shifting the start boundary of Windows `C:` with third-party partition movers.

---

## Step 5: Pre-Installation System Checks

### 1. Confirm BitLocker Is Off

Run in an Administrator Command Prompt:

```cmd
manage-bde -status
```

Verify `Protection Status: Protection Off` and `Conversion Status: Fully Decrypted`. If BitLocker is enabled, suspend or decrypt it before installing Linux so firmware boot-order changes do not trigger a BitLocker recovery prompt.

### 2. Disable Secure Boot

Pop!_OS does not ship signed `systemd-boot` shims for Secure Boot by default. Check its status in PowerShell:

```powershell
Confirm-SecureBootUEFI
```

If it returns `True`, reboot into UEFI/BIOS settings and disable **Secure Boot**.

### 3. Boot from the USB Drive

- Insert the USB drive and power on the laptop.
- Open the UEFI Boot Menu (on HP laptops, press **`F9`**; `ESC` opens the general Startup Menu).
- Select the **`UEFI: <USB Drive>`** entry.

---

## Step 6: Install Pop!_OS Using Custom (Advanced) Mode

> [!CAUTION]
> Select **Custom (Advanced)** in the Pop!_OS installer. Selecting **Clean Install** wipes the entire disk, including Windows 11.

Click **Modify Partitions** to open GParted, locate your unallocated space (for example, 200 GB), and create three partitions inside it:

| Partition | Size | Filesystem | Mount Point (in Installer) | Format |
|---|---|---|---|---|
| Pop!_OS ESP | `1024 MiB` | `fat32` (flags: `boot`, `esp`) | `/boot/efi` | Yes |
| Swap | `4096 MiB` (for 16 GB RAM, no hibernation) | `linux-swap` | `swap` | Yes |
| Root | Remaining unallocated space | `ext4` | `/` | Yes |

> [!TIP]
> Swap sizing guide: 4 GB is sufficient for 16 GB RAM without hibernation. Match RAM size (16 GB) only if you plan to configure hibernation.

Close GParted, return to the Pop!_OS installer, and assign each mount point:

1. Select the new **1024 MiB FAT32** partition -> **Use partition** -> **Boot (`/boot/efi`)** -> Format: **On**.
2. Select the new **linux-swap** partition -> **Use partition** -> **Swap**.
3. Select the new **ext4** partition -> **Use partition** -> **Root (`/`)** -> Format: **On**.

> [!WARNING]
> Double-check that the installer has **not** auto-selected the 100 MB Windows ESP as `/boot/efi`. Leave the Windows ESP, MSR, `C:`, and Recovery partitions completely untouched.

Click **Erase and Install** and reboot once installation finishes.

---

## Step 7: Post-Installation Boot Menu Configuration

After installation, Pop!_OS boots directly because `systemd-boot` defaults to a zero-second timeout, and Windows lives on its own separate 100 MB ESP.

### 1. Enable the `systemd-boot` Menu Timeout

Edit `/boot/efi/loader/loader.conf` in Pop!_OS:

```bash
sudo nano /boot/efi/loader/loader.conf
```

Ensure `timeout` and `auto-entries` are set:

```ini
default Pop_OS-current
timeout 5
console-mode max
editor no
auto-entries yes
auto-firmware yes
```

> [!IMPORTANT]
> Do **not** disable `kernelstub` (`manage_mode` or `manage_systemd_boot`) in `/etc/kernelstub/configuration`. `kernelstub` is required to update kernel and initrd entries on system upgrades, and it preserves `timeout` in `loader.conf`.

### 2. Choose How to Boot Windows 11

You have two clean options:

#### Option A: UEFI Firmware Boot Menu (Zero Maintenance)
Leave the two ESPs completely isolated. Pop!_OS boots by default; press **`F9`** (HP) at startup whenever you want to boot Windows 11. Windows updates will never interfere with Pop!_OS, and you never need to sync boot files.

#### Option B: Add Windows 11 to the `systemd-boot` Menu
`systemd-boot` only auto-detects Windows Boot Manager if the `EFI/Microsoft` directory exists inside the **same ESP** that `systemd-boot` runs from.

1. Identify the Windows 100 MB ESP partition (for example, `/dev/nvme0n1p1` or `/dev/sda1`):

```bash
lsblk -o NAME,SIZE,FSTYPE,PARTTYPENAME,MOUNTPOINT
```

2. Mount the Windows ESP read-only and copy its `Microsoft` folder into Pop!_OS's already-mounted `/boot/efi/EFI/`:

```bash
sudo mkdir -p /mnt/win-esp
sudo mount -o ro /dev/sdX1 /mnt/win-esp
sudo cp -a /mnt/win-esp/EFI/Microsoft /boot/efi/EFI/
sudo umount /mnt/win-esp
```

3. Update `systemd-boot` and verify that Windows Boot Manager is detected:

```bash
sudo bootctl update
bootctl list
```

With `auto-entries yes` in `loader.conf`, `systemd-boot` automatically lists **Windows Boot Manager** without needing a manual `.conf` file in `/boot/efi/loader/entries/`.

> [!WARNING]
> Because this copies Windows boot files into Pop!_OS's ESP, major Windows feature updates will update the original Windows ESP rather than the copy. If Windows fails to boot from the `systemd-boot` menu after a Windows update, either boot Windows via the UEFI menu (`F9`) or re-run the `cp -a` command above.

---

## References

- [System76: Install Pop!_OS](https://support.system76.com/articles/install-pop/)
- [System76: Dual Booting with Windows](https://support.system76.com/articles/dual-booting/)
- [freedesktop.org: systemd-boot Documentation](https://www.freedesktop.org/wiki/Software/systemd/systemd-boot/)
