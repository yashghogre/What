In Linux, everything starts from the **root** directory, represented by a forward slash `/`. Unlike Windows, there are no "C:" or "D:" drives at the top level; everything is mounted as a branch under root.

---

## The Filesystem Hierarchy Standard (FHS)

The FHS is the convention that defines the main directories and their contents. Here is a breakdown of the most critical directories you need to know:

### 1. `/bin` and `/sbin` (Essential Binaries)

- **`/bin`**: Contains essential command binaries that need to be available in single-user mode (e.g., `ls`, `cp`, `mkdir`). These are usable by all users.
    
- **`/sbin`**: Contains system binaries used for system administration and root-level tasks (e.g., `fdisk`, `reboot`, `iptables`).
    

### 2. `/etc` (Configuration Files)

This is one of the most important folders for a DevOps engineer. It contains all the **system-wide configuration files**.

- If you install Nginx, its config lives in `/etc/nginx`.
    
- User passwords (encrypted) live in `/etc/shadow`.
    
- Network settings live in `/etc/network` (or similar depending on the distro).
    

### 3. `/home` and `/root` (User Data)

- **`/home`**: Contains personal directories for regular users (e.g., `/home/yash`). This is where your personal configs (dotfiles) and projects usually sit.
    
- **`/root`**: This is the home directory for the **root user** (the system administrator). It is kept separate from regular user homes for security.
    

### 4. `/var` (Variable Data)

As the name suggests, this directory holds files that are expected to grow or change frequently during system operation.

- **`/var/log`**: Contains system and application logs (crucial for debugging).
    
- **`/var/lib`**: Dynamic data libraries (e.g., where Docker stores its images/containers).
    
- **`/var/tmp`**: Temporary files that survive a reboot.
    

### 5. `/usr` (User Binaries & Data)

In modern Linux, most user-installed software and libraries live here.

- **`/usr/bin`**: Non-essential binaries for users.
    
- **`/usr/local`**: This is where you typically install software manually from source so it doesn't interfere with the system-managed files.
    

### 6. `/dev`, `/proc`, and `/sys` (Virtual/Special Filesystems)

These are not "real" files on the disk; they are interfaces to the kernel.

- **`/dev`**: Contains device files (e.g., `/dev/sda` for your hard drive, `/dev/null` for the "black hole").
    
- **`/proc`**: A "pseudo-filesystem" containing information about running processes and system resources.
    
- **`/sys`**: Used to view and manage kernel-level device information.
    
### 7. `/run` (Runtime Variable Data)1

The `/run` directory is a modern addition to the Linux hierarchy (standardized in FHS 3.0). It is a **temporary filesystem (tmpfs)**, meaning it exists entirely in **RAM**.

- **Purpose:** It stores "volatile" runtime data—information that the system needs while it's running but should be wiped clean on every reboot.
    
- **What lives here:**
    
    - **PID Files:** Files containing the Process ID of running daemons (e.g., `/run/sshd.pid`).
        
    - **Socket Files:** Communication points for different programs to talk to each other (e.g., Docker or systemd sockets).
        
    - **Lock Files:** Files that prevent two programs from using the same resource at once.
        
- **Why it exists:** Before `/run`, these files were stored in `/var/run`. However, `/var` might be on a physical disk that isn't mounted yet when the system first boots. By having `/run` in RAM, systemd and other early-boot services can store their status information immediately.
    

> **Note for NixOS users:** In NixOS, you'll see a lot of activity in `/run/current-system`, which is a symlink pointing to the currently active system generation.

---

### 8. `/srv` (Service Data)

The `/srv` directory stands for **"Service."** It is designed to hold site-specific data that is served by the system to the outside world.

- **Purpose:** It centralizes all the data for the services you are running (Web servers, FTP, Game servers, etc.) so that you don't have to hunt for them in `/home` or `/var`.
    
- **What lives here:**
    
    - `/srv/www`: For website files (HTML, CSS, JS).
        
    - `/srv/ftp`: For files shared via FTP.2
        
    - `/srv/git`: For hosting local git repositories.
        
- **DevOps Context:** While many tutorials tell you to put web files in `/var/www`, the official Linux standard prefers `/srv`. In a professional DevOps environment, using `/srv` makes it clear that "this folder contains the core data our server is providing to the network."
---

## Key Concepts to Remember

|**Directory**|**Purpose**|**DevOps Use Case**|
|---|---|---|
|**`/etc`**|System Configs|Editing `nginx.conf` or `hosts` files.|
|**`/var/log`**|Logs|Using `tail -f` to monitor application errors.|
|**`/opt`**|Optional Software|Installing large self-contained apps (like Google Chrome or some IDEs).|
|**`/tmp`**|Temporary Files|Storing short-lived session data; usually cleared on boot.|
|**`/mnt` / `/media`**|Mounting|Temporarily mounting an external drive or network share.|

---

### Why this matters for DevOps

As you progress toward **MLOps** and **Kubernetes**, you'll realize that:

- **Docker Volumes** often map a folder from your host (like `/var/lib/mysql`) into a container.
    
- **Permissions** are strictly enforced across these folders (e.g., regular users can't write to `/etc`).
    
- **NixOS** (which you've explored) actually handles this hierarchy uniquely by symlinking things into the `/nix/store`, but it still presents a standard FHS view for compatibility.

