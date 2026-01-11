
To understand **Disk Management** in Linux, you have to look past the physical "disk" and understand the **Mounting** process. In Windows, when you plug in a drive, it automatically becomes `D:` or `E:`. In Linux, a drive is just a "block device" (a stream of raw bits) until you **mount** it into your existing file tree.

---

## 1. The Concept of Mounting

Imagine your Linux filesystem as a giant tree starting at `/`. Mounting is the process of taking a separate storage device (like a hard drive, a USB stick, or even a network share) and "attaching" it to one of the branches of that tree.

- **Block Device:** This is the raw hardware, found in `/dev/` (e.g., `/dev/sdb1`). You cannot directly read files from here; it's just raw data.
    
- **Mount Point:** This is a regular, empty directory you create (e.g., `mkdir /mnt/data`).
    
- **The Act of Mounting:** When you run `mount /dev/sdb1 /mnt/data`, the kernel "overlays" the contents of that disk onto the directory. Now, when you look inside `/mnt/data`, you are seeing the files stored on that physical disk.
    

---

## 2. The `/etc/fstab` File (The Filesystem Table)

If you manually mount a drive using the `mount` command, it will disappear when you reboot. To make a mount **permanent**, you must list it in `/etc/fstab`.

The `fstab` file is a table with six distinct columns. If you mess up even one character, your system might fail to boot and drop you into an "Emergency Shell."

### Anatomy of an `fstab` Entry

A typical line looks like this:

UUID=5e2... /mnt/data ext4 defaults 0 2

|**Field**|**Name**|**Description**|**Example**|
|---|---|---|---|
|**1**|**Device**|The identifier for the disk.|`UUID=...` or `/dev/sdb1`|
|**2**|**Mount Point**|Where the disk should "appear."|`/home`, `/var`, `/mnt/backup`|
|**3**|**Type**|The format of the disk.|`ext4`, `xfs`, `btrfs`, `vfat`|
|**4**|**Options**|Permissions and behavior settings.|`defaults`, `ro`, `noexec`|
|**5**|**Dump**|Ancient backup flag (almost always 0).|`0`|
|**6**|**Pass**|Order for the `fsck` disk check at boot.|`0` (none), `1` (root), `2` (others)|

---

## 3. Deep Awareness: UUIDs vs. Device Names

In your `fstab`, you should almost **never** use device names like `/dev/sdb1`.

**The Risk:** If you plug in a new hard drive or change your SATA cables, Linux might decide that your old `/dev/sdb` is now `/dev/sdc`. If your `fstab` is looking for `sdb`, your system won't boot.

The Solution: UUID (Universally Unique Identifier).

Every partition has a unique ID that never changes, even if you move the disk to a different computer.

- Find it with: `blkid`
    
- In `fstab`, use: `UUID=7b94...`
    

---

## 4. Understanding Mount Options (Column 4)

This is where you control the "personality" of the disk. You can combine multiple options with commas (no spaces!).

- **`defaults`**: Includes `rw` (read-write), `suid`, `dev`, `exec` (can run programs), `auto` (mounts on boot), `nouser`, and `async`.
    
- **`ro` (Read-Only)**: Great for backup drives where you want to prevent accidental deletion.
    
- **`noexec`**: Prevents any binaries on that disk from being executed. This is a classic security move for the `/tmp` or `/var` partitions.
    
- **`nofail`**: **Crucial for DevOps.** If you are mounting an external drive or a network share that might not be plugged in, `nofail` tells Linux: "Try to mount this, but if it's missing, don't crash the boot process; just keep going."
    

---

## 5. Systemd Awareness (The Modern Interaction)

Even though you edit `/etc/fstab`, modern Linux (including NixOS) actually uses **systemd** to do the heavy lifting.

1. During boot, a tool called `systemd-fstab-generator` reads your `fstab` file.
    
2. It converts every line into a **systemd .mount unit** (stored in `/run/systemd/generator/`).
    
3. This means your disk mounts are treated exactly like services. You can actually run:
    
    systemctl status mnt-data.mount
    
    to see if a specific disk failed to mount and why.
    

---

## 6. Practical Workflow: Adding a New Disk

When you get a new 1TB drive for your AI models, here is the exhaustive process:

1. **Find the device:** `lsblk` (Look for the one with no mount point).
    
2. **Format it (if new):** `sudo mkfs.ext4 /dev/sdb1`.
    
3. **Get the UUID:** `blkid /dev/sdb1`.
    
4. **Create the target folder:** `sudo mkdir -p /mnt/ai_models`.
    
5. **Edit fstab:** `sudo nano /etc/fstab` and add the UUID line.
    
6. **The Golden Rule:** **NEVER REBOOT** immediately after editing fstab.
    
7. **Test it:** Run `sudo mount -a`.
    
    - If there is an error, fix it now.
        
    - If there is no output, it worked. Your disk is now permanently part of your system.
        

---

### Summary Checklist for an AI Engineer

- **Use UUIDs**: Don't let a cable swap break your server.
    
- **`nofail` is your friend**: Especially for non-critical data drives.
    
- **`mount -a`**: This is your safety net. Always run it before restarting.
    
- **Check `journalctl -u <mount-unit>`**: If a disk won't mount, the logs are in the journal.