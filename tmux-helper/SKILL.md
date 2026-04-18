---
name: tmux-helper
description: >
  Run commands through tmux so the user can observe progress and interact when
  needed. Use this skill for ANY long-running, remote, or potentially interactive
  bash command — especially: SSH connections, Ansible playbooks, kubectl exec,
  git push/pull with credentials, sudo commands, GPG/ansible-vault operations,
  docker build/run, and any script that might block on a prompt. When a command
  requires interactive input (passphrase, password, host key confirmation,
  yes/no), this skill pauses execution and surfaces a tmux session for the user
  to handle it directly. Always prefer this skill over raw bash_tool when the
  task involves more than a single fast command or touches remote systems.
---

# tmux-helper

Run commands transparently through tmux, giving the user a live window into
what's happening and a way to intervene when commands block on interactive
prompts.

## Core Philosophy

- **Transparency first**: every non-trivial command runs inside a named tmux
  session. The user can `tmux attach -t <session>` at any time.
- **Never silently hang**: if a command is waiting for input, stop and tell
  the user immediately. Never leave them staring at a frozen Claude.
- **Minimal surprise**: session names describe the task. The user should be
  able to guess what a session is for just from its name.

---

## Session Naming

Name sessions as `claude-<verb>-<noun>`, kebab-case, max ~28 chars total.

| Task                          | Session name example          |
|-------------------------------|-------------------------------|
| SSH into prod                 | `claude-ssh-prod`             |
| Ansible deploy                | `claude-ansible-deploy`       |
| kubectl exec into pod         | `claude-kubectl-exec`         |
| docker build image            | `claude-docker-build`         |
| git push with credentials     | `claude-git-push`             |
| Running tests                 | `claude-test-run`             |
| General scripting             | `claude-task-<slug>`          |

Derive the noun from task context (hostname, environment, repo name, etc.).

---

## Standard Execution Pattern

### 1. Ensure session exists

```bash
tmux has-session -t claude-<name> 2>/dev/null || \
  tmux new-session -d -s claude-<name> -x 220 -y 50
```

Use `-x 220 -y 50` so long log lines don't wrap badly in captures.

### 2. Send command with sentinel

Wrap commands with a **unique per-invocation** sentinel so a stale sentinel
from a prior run can't false-match, and so the literal string echoed as
command data can't false-match either:

```bash
NONCE=$RANDOM$RANDOM                       # or: $(date +%s%N)
SENTINEL="__TMUX_DONE_${NONCE}__"
tmux send-keys -t claude-<name> \
  "your-command-here; echo \"${SENTINEL}:\$?\"" Enter
```

The sentinel format is `__TMUX_DONE_<nonce>__:<exit-code>`. Keep `$NONCE`
in scope so the poll loop below can reference it.

### 3. Poll for completion or interactive prompt

```bash
# Poll loop — run in bash_tool with a timeout
for i in $(seq 1 120); do
  OUT=$(tmux capture-pane -t claude-<name> -p -S -)
  
  # Check completion — anchor to end-of-line so we don't match the
  # echoed command line (zsh/bash often redraw it in the pane).
  if echo "$OUT" | grep -qE "${SENTINEL}:[0-9]+$"; then
    EXIT=$(echo "$OUT" | grep -oE "${SENTINEL}:[0-9]+$" | tail -1 | cut -d: -f2)
    echo "Command finished, exit=$EXIT"
    break
  fi
  
  # Check for interactive prompt (see patterns below)
  if echo "$OUT" | grep -qiE "$INTERACTIVE_PATTERNS"; then
    echo "INTERACTIVE_PROMPT_DETECTED"
    break
  fi
  
  sleep 0.5
done
```

Set the loop bound based on expected runtime (120 × 0.5s = 60s default).
For long operations (builds, ansible runs) increase accordingly.

**SSH note:** Linux TCP connect timeout is ~127s, so polling for SSH needs
a comfortable margin above that — use `seq 1 320` × 0.5s = 160s. 150s is
too close to the edge once you add capture overhead.

### 4. Capture final output

```bash
tmux capture-pane -t claude-<name> -p -S -
```

`-S -` grabs the full scrollback. Use `-S -<N>` only if you need to bound it.

---

## Interactive Prompt Detection

Set this variable before your poll loop:

```bash
INTERACTIVE_PATTERNS="Enter passphrase for key|Enter passphrase|Bad passphrase|\
password:|Password:|Password for|Password: $|\
Are you sure you want to continue connecting|\
Host key verification failed|\
\(yes/no(/\[fingerprint\])?\)|\
\[sudo\] password|\
Vault password:|vault password:|\
Username for|Enter PIN:|PIN:"
```

### What to do when a prompt is detected

**Stop. Do not send keys blindly.** Instead:

1. Capture the current pane to show the user context:
   ```bash
   tmux capture-pane -t claude-<name> -p -S -30
   ```

2. Tell the user exactly what's happening and what to do:
   ```
   ⚠️  Command is waiting for interactive input in session `claude-<name>`.
   
   The prompt appears to be: <paste the relevant output line>
   
   Please handle it in one of these ways:
     • In a new terminal: tmux attach -t claude-<name>
     • Or tell me the value to send and I'll forward it via send-keys.
   
   Let me know when it's done so I can continue.
   ```

3. **Wait for the user's reply** before doing anything else. Do not attempt
   to guess or auto-forward secrets unless the user explicitly asks.

### Forwarding user-provided input (when asked)

If the user says "send `<value>`":

```bash
# For passwords/passphrases — note: visible in tmux history
tmux send-keys -t claude-<name> '<user-provided-value>' Enter
```

Warn the user that the value will appear in the tmux pane buffer (not in
Claude's output, but visible if someone looks at the session).

For `(yes/no)` confirmations always ask the user before sending `yes`.

---

## Anti-Patterns — Do NOT Do These

Under pressure to "make it not hang," there's a reflex to add flags that
suppress interactivity. These defeat the entire point of this skill:

| Reflex                         | Why it's wrong                                    |
|--------------------------------|---------------------------------------------------|
| `ssh -o BatchMode=yes`         | Disables passphrase/password prompts — the skill's prompt-detection machinery can never trigger. |
| `ssh -o ConnectTimeout=10`     | Fails fast instead of letting the user see and handle real interactive prompts. OK only for pure reachability checks. |
| `ssh -o StrictHostKeyChecking=no` | Silently accepts unknown/changed host keys — a MITM risk. The skill wants the user to decide. |
| Piping `yes` into a command    | Auto-confirms destructive prompts without consent. |
| Redirecting stdin from `/dev/null` | Same failure mode as BatchMode — hides prompts. |

The goal is **transparency and user control**, not "command completes without
blocking." If a command needs interactive input, surface it; don't suppress it.

---

## SSH-Specific Patterns

SSH has several distinct blocking modes. Detect them separately:

| Output pattern                              | Meaning                    | Action               |
|---------------------------------------------|----------------------------|----------------------|
| `Enter passphrase for key '/…'`             | Encrypted private key      | Ask user for pass    |
| `password:` after SSH command               | Remote host needs password | Ask user for pass    |
| `Are you sure you want to continue…`        | Unknown host key           | Ask user: yes/no     |
| `Host key verification failed`              | Known-hosts mismatch       | Stop, explain danger |
| `Permission denied (publickey,password)`    | Auth failed entirely       | Stop, diagnose       |
| `Connection refused` / `No route to host`  | Network issue              | Stop, report         |

For **host key verification failed**, do not blindly send anything — flag it
explicitly, as this can be a MITM situation. Let the user decide.

---

## Sudo / Privilege Escalation

When a command needs sudo and prompts for a password:

1. Detect `[sudo] password for` or `Password:` in the pane.
2. Pause and ask: *"The command needs sudo. Send your password to the tmux
   session or type it directly in `tmux attach -t claude-<name>`."*
3. After the user handles it, resume polling.

If you know sudo will be needed upfront, prefer running the command with
`sudo -S` piped from a heredoc — but only if the user explicitly provides
the password and consents to it being passed this way.

---

## Long-Running Commands (Ansible, Docker, etc.)

For commands expected to take minutes:

```bash
# Increase poll timeout and interval
for i in $(seq 1 600); do   # 600 × 1s = 10 minutes
  OUT=$(tmux capture-pane -t claude-<name> -p -S -200)
  ...
  sleep 1
done
```

Provide progress updates every ~30 iterations by capturing and summarizing
the tail of the pane output.

For Ansible, parse task/play headers to give structured progress:
```bash
echo "$OUT" | grep -E "^TASK \[|^PLAY \[|^PLAY RECAP"
```

---

## Session Lifecycle

### Reuse vs. recreate

If a session with the right name already exists (`tmux has-session` returns 0)
you have two safe options:

1. **Kill and recreate** (preferred for retries and clean runs):
   ```bash
   tmux kill-session -t claude-<name> 2>/dev/null
   tmux new-session  -d -s claude-<name> -x 220 -y 50
   ```
2. **Suffix a new session**: `claude-<name>-2`, `-3`, ...

**Do NOT naively reuse a stale session.** A leftover sentinel from a prior
run will satisfy your poll loop on iteration 1 with a bogus exit code —
this is why the sentinel in step 2 must include a fresh `$NONCE` per
invocation. Even so, a dirty pane makes debugging harder; prefer option (1).

### Cleanup

By default, leave sessions alive after the task so the user can scroll back.
Mention the session name at the end:

```
✅ Done. Session `claude-<name>` is still open — attach with:
   tmux attach -t claude-<name>
```

Only kill a session if the user explicitly asks, or if you're starting a
fresh task and the old session is confirmed stale:
```bash
tmux kill-session -t claude-<name>
```

---

## Additional Useful tmux Commands

```bash
# List all claude-* sessions
tmux list-sessions | grep "^claude-"

# Run a command in a new window within existing session
tmux new-window -t claude-<name> -n <window-name>

# Split pane horizontally (useful for side-by-side logs)
tmux split-window -h -t claude-<name>

# Synchronize panes (send same keys to all panes — use carefully)
tmux set-window-option -t claude-<name> synchronize-panes on

# Resize pane
tmux resize-pane -t claude-<name> -x 200 -y 50

# Rename session mid-task if scope changes
tmux rename-session -t claude-<name> claude-<new-name>

# Check what's currently running in pane (last few lines)
tmux capture-pane -t claude-<name> -p | tail -5

# Save full scrollback to file for analysis
tmux capture-pane -t claude-<name> -p -S - > /tmp/claude-<name>-log.txt
```

---

## Quick Reference: Common Workflows

### SSH command (non-interactive)
```bash
tmux has-session -t claude-ssh-prod 2>/dev/null || \
  tmux new-session -d -s claude-ssh-prod -x 220 -y 50
tmux send-keys -t claude-ssh-prod \
  'ssh user@host "uptime && df -h"; echo "__TMUX_DONE__:$?"' Enter
# poll with interactive detection
```

### Ansible playbook
```bash
tmux has-session -t claude-ansible-deploy 2>/dev/null || \
  tmux new-session -d -s claude-ansible-deploy -x 220 -y 50
tmux send-keys -t claude-ansible-deploy \
  'ansible-playbook -i inventory site.yml; echo "__TMUX_DONE__:$?"' Enter
# poll with long timeout, provide progress updates from TASK/PLAY lines
```

### kubectl exec
```bash
# For interactive shells, skip the sentinel — just open the session and hand
# control to the user immediately
tmux new-session -d -s claude-kubectl-exec -x 220 -y 50
tmux send-keys -t claude-kubectl-exec \
  'kubectl exec -it <pod> -- /bin/sh' Enter
# Immediately tell user: attach with tmux attach -t claude-kubectl-exec
```

---

## Edge Cases

- **Command exits instantly with no output**: capture still works, sentinel
  appears immediately, treat as normal completion.
- **Nested tmux** (user is already in tmux): works fine — sessions are by
  name. User can switch with `tmux switch-client -t claude-<name>`.
- **SSH multiplexing (ControlMaster)**: if the user's SSH config uses
  ControlMaster, subsequent SSH commands to the same host won't prompt again.
  Note this when relevant.
- **tmux not installed**: bail early with a clear message:
  ```bash
  command -v tmux >/dev/null || { echo "tmux not found — install with pacman -S tmux"; exit 1; }
  ```
- **Session name collision across tasks**: append a short timestamp suffix
  when needed: `claude-ssh-prod-$(date +%H%M)`.
