
In a DevOps environment, a service that simply "runs" is only half the battle. The real challenge—and where a senior engineer earns their keep—is managing **service failures** and preventing the dreaded **restart loop** (often called "flapping" or "CrashLoopBackOff" in Kubernetes).

When a service fails, systemd acts as the "first responder." If configured correctly, it can automatically recover the service. If configured poorly, it can inadvertently cause a "denial of service" by burning through CPU cycles or filling up disks with error logs.

---

## 1. What constitutes a "Failure" in Systemd?

To systemd, a process doesn't just "stop." It exits with a specific status. Systemd looks at two primary indicators to determine if a service has failed:

### A. The Exit Code

As we discussed in the process lifecycle, every process returns a number between 0 and 255 when it dies.

- **Success (0):** Systemd considers this a clean exit. If the service type is `oneshot`, it marks it as "active (exited)." If it’s a standard service, it simply stops.
    
- **Failure (1-255):** Any non-zero code is a failure. For example, a Python script might exit with `1` if an import fails, or `2` for a syntax error.
    

### B. The Death Signal

If a process is killed by the Kernel (e.g., the **OOM Killer** because the AI model used too much RAM) or by a user via `SIGKILL`, systemd recognizes this as an "abnormal" termination.

### C. Timeouts

If you set a `TimeoutStartSec=` and the service takes 5 minutes to load a massive LLM into memory when systemd expected 60 seconds, systemd will kill the process and mark it as a "timeout failure."

---

## 2. Managing Restarts: The `Restart=` Directive

The most powerful tool in your `.service` unit file for handling failures is the `Restart=` directive. It tells systemd under what exact conditions it should try to "revive" the process.

|**Setting**|**Behavior**|
|---|---|
|**`no`**|(Default) The service will never restart automatically.|
|**`always`**|The service restarts regardless of how it exited (even if it exited successfully with code 0).|
|**`on-failure`**|The most common DevOps choice. Restarts if the exit code is non-zero or if it was killed by a signal.|
|**`on-abnormal`**|Restarts only if it was killed by a signal, a timeout, or a watchdog—not if it simply returned an error code.|
|**`on-watchdog`**|Only restarts if the internal hardware/software watchdog timer expires.|

### The "Wait" Factor: `RestartSec=`

If you don't set this, systemd will try to restart the service almost instantly (usually 100ms).

Why this is dangerous: If your service is crashing because the database is down, restarting every 100ms will spam your logs and waste CPU.

The Solution: Set RestartSec=5s (or longer). This gives the system "breathing room" between attempts.

---

## 3. The Restart Loop (The "Infinite Crash")

A **Restart Loop** occurs when a service starts, crashes immediately, and then systemd restarts it, only for it to crash again.

**Example Scenario:**

1. You deploy a new version of your "Rivet" AI agent.
    
2. You forgot to set the `OPENAI_API_KEY` environment variable.
    
3. The code starts -> looks for key -> doesn't find it -> `exit(1)`.
    
4. Systemd sees the failure -> waits 5 seconds -> starts it again.
    
5. This repeats forever.
    

---

## 4. The Circuit Breaker: `StartLimitIntervalSec` and `StartLimitBurst`

To prevent a service from restarting infinitely and potentially damaging the system, systemd has a built-in **"Circuit Breaker"** mechanism. It tracks how many times a service has tried to start within a specific window of time.

- **`StartLimitBurst`**: The number of allowed restart attempts. (Default is usually 5).
    
- **`StartLimitIntervalSec`**: The time window. (Default is usually 10 seconds).
    

How it works:

If the service tries to start more than 5 times (Burst) within a 10-second (Interval) window, systemd will give up. It will put the service into a "failed" state and stop trying to restart it.

You will see this error in `systemctl status`:

> `Active: failed (Result: start-limit-hit)`

**Critical Note for modern Systemd:** In older versions, these settings lived in the `[Service]` section. In newer versions (like those you'd use on NixOS), they belong in the **`[Unit]`** section.

---

## 5. Practical Example: A "Resilient" Service File

Let's look at how you would write a service for an AI inference server that is prone to crashing when the GPU runs out of memory (OOM).

Ini, TOML

```
[Unit]
Description=AI Inference Service
# The Circuit Breaker: Allow 3 restarts every 30 seconds. 
# If it crashes a 4th time, stop trying.
StartLimitIntervalSec=30
StartLimitBurst=3

[Service]
ExecStart=/usr/bin/python3 /app/inference.py
User=ai-user

# Restart logic
Restart=on-failure
# Wait 10 seconds before trying to restart to let the GPU memory clear
RestartSec=10

# If the service fails, don't just sit there; 
# you could even trigger a script to send a Slack alert
ExecStopPost=/usr/bin/python3 /app/send_alert.py

[Install]
WantedBy=multi-user.target
```

---

## 6. How to Debug a Service in a Restart Loop

When you encounter a service that is failing, follow this exhaustive DevOps workflow:

### Step 1: Check the Status

Run `systemctl status my-service.service`.

- Look for the **Main PID**. If it keeps changing every time you run the command, you are in a restart loop.
    
- Look for the **Exit Code**. `exit-code` means the app quit itself. `signal` (like `SIGSEGV` or `SIGKILL`) means the OS forced it to quit.
    

### Step 2: Read the Logs (The "Source of Truth")

The status command only shows the last few lines. You need the full story.

- `journalctl -u my-service.service -f`: This follows the logs in real-time. You can watch the service crash, wait for the `RestartSec`, and crash again.
    
- `journalctl -u my-service.service -e --no-pager`: This jumps to the end of the logs and shows the most recent errors.
    

### Step 3: Test the Command Manually

Systemd environments are different from your shell. Before blaming systemd, try running the ExecStart command as the service user:

sudo -u ai-user /usr/bin/python3 /app/inference.py

Often, you'll realize a path is wrong or a permission is missing that only exists in your personal user account but not for the ai-user.

---

### Summary Checklist for Service Reliability

1. **Use `on-failure`**: Avoid `always` unless the service is _supposed_ to exit frequently.
    
2. **Add a `RestartSec` delay**: 5s to 10s is a safe starting point.
    
3. **Tune the Burst Limits**: If your app takes 20 seconds to load, a `StartLimitIntervalSec` of 10 seconds is too short.
    
4. **Logging**: Ensure your application logs to `stdout` or `stderr` so systemd (via journald) can capture every error.