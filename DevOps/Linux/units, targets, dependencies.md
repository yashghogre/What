
To understand **systemd**, you have to stop thinking of it as just a "service manager." It is the **System and Service Manager** for Linux, acting as the first process (PID 1) that the kernel starts. It is the "brain" that coordinates everything from mounting your disks to starting your web servers.

In your journey toward **DevOps and NixOS**, systemd is arguably the most important component you will master. It replaces the old, slow, serial "SysVinit" scripts with a parallel, dependency-based system.

---

## 1. The Building Blocks: Units

In systemd, everything it manages is called a **Unit**. Instead of writing complex bash scripts to start a program, you write a **Unit File**—a declarative configuration file that tells systemd _what_ the resource is and _how_ to handle it.

### Common Unit Types

There are 12 types of units, but as a DevOps/AI engineer, you will interact with these four the most:

- **`.service` units:** These are the most common. They manage background processes (daemons). For example, `nginx.service` or `docker.service`.
    
- **`.target` units:** These are used to group other units. They don't "do" anything themselves but act as milestones (e.g., "The network is up" or "The GUI is ready").
    
- **`.timer` units:** These are the modern replacement for `cron`. They trigger other units (usually services) based on time or system events.
    
- **`.socket` units:** These manage network or IPC sockets. Systemd can listen on a port and only start the corresponding service when someone actually tries to connect to it (this is called "Socket Activation").
    

### The Anatomy of a Unit File

Unit files are usually stored in `/etc/systemd/system/` (for user-defined ones) or `/lib/systemd/system/` (for system ones). A typical file (e.g., `myapp.service`) looks like this:

Ini, TOML

```
[Unit]
Description=My AI Model Inference Server
After=network.target

[Service]
ExecStart=/usr/bin/python3 /home/yash/app/main.py
Restart=on-failure
User=yash

[Install]
WantedBy=multi-user.target
```

, [Service], and [Install] sections]

---

## 2. The Logic: Dependencies (Ordering vs. Requirement)

This is where most people get confused. Systemd distinguishes between **"Who do I need?"** (Requirement) and **"When do I start?"** (Ordering).

### A. Requirement Dependencies

These define if a unit _must_ exist for another to function.

- **`Requires=`:** A **strong** dependency. If `App-A` requires `App-B`, and you start `App-A`, systemd will also start `App-B`. If `App-B` fails to start, `App-A` will also fail.
    
- **`Wants=`:** A **weak** dependency. Systemd will _try_ to start the dependency, but if it fails, the main unit will still continue. This is the recommended choice for most services to keep the system robust.
    

### B. Ordering Dependencies

**Crucial Note:** `Requires=` and `Wants=` **do not** guarantee order. They start things in parallel. To fix the order, you need:

- **`After=`:** Tells systemd: "If you are starting both of us, wait until the other unit is finished before starting me."
    
- **`Before=`:** The inverse of `After`.
    

### Real-World Example

Imagine you are deploying a **Neo4j** database and a **Python API** that uses it.

- In your `api.service`, you should set `Requires=neo4j.service` and `After=neo4j.service`.
    
- This ensures that systemd doesn't try to start your API until the database is fully up and running.
    

---

## 3. The Milestones: Targets

In the old days of Linux, we had "Runlevels" (0–6). Systemd replaced these with **Targets**. A Target is essentially a "state" the system is in.

### Major Targets you must know:

- **`poweroff.target` (Runlevel 0):** Used to shut down the system.
    
- **`rescue.target` (Runlevel 1):** A minimal single-user mode for fixing the system.
    
- **`multi-user.target` (Runlevel 3):** The standard state for a server. Networking is up, multiple users can log in via SSH, but there is no GUI.
    
- **`graphical.target` (Runlevel 5):** Includes everything in `multi-user`, plus the display manager (GUI).
    

### Why "Targets" are powerful

Targets allow for **synchronization points**.

- When your computer boots, it tries to reach the `default.target` (usually a symlink to `graphical` or `multi-user`).
    
- Systemd looks at all the units that are "WantedBy" that target and starts them.
    
- Because systemd understands the tree of dependencies, it can start dozens of services **at the same time** (parallelism), only pausing when an `After=` directive tells it to wait.
    

---

## 4. Practical Commands for a DevOps Engineer

To manage these units, you use the `systemctl` command.

- **`systemctl start/stop/restart <unit>`:** Immediate action.
    
- **`systemctl enable/disable <unit>`:** This handles the **[Install]** section. "Enabling" a service creates a symlink so that it starts automatically when its `WantedBy` target is reached during boot.
    
- **`systemctl status <unit>`:** The "holy grail" of debugging. It shows you the last few logs, the PID, and the dependency tree.
    
- **`systemctl list-dependencies <unit>`:** Visualizes exactly what other units your service is waiting on.
    
- **`journalctl -u <unit>`:** Shows the full logs for that specific service.
    

### Summary Checklist for your DevOps workflow:

1. **Define the Unit:** Create the `.service` file.
    
2. **Define Dependencies:** Use `After=` and `Wants=` to ensure your app doesn't crash because the network or database isn't ready.
    
3. **Reload Daemon:** Run `systemctl daemon-reload` every time you edit a file so systemd sees the changes.
    
4. **Enable and Start:** Use `systemctl enable --now <unit>` to start it and set it for the next boot.