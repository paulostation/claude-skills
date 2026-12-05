---
name: ssh-access
description: >
  Unlock SSH for the session through a time-limited ssh-agent the user feeds their passphrase
  into via tmux. Use when an ssh, scp, rsync or git-over-ssh command is denied
  ("Permission denied (publickey", no agent, agent has no identities), or when the user asks
  for SSH access, an ssh-agent, or "a 24h session".
---

# ssh-access

The key is passphrase-protected and the Bash tool has no agent. The fix is a **detached
ssh-agent** on a fixed socket, loaded once by the user through tmux, for a **lifetime** the
user chose. Every later ssh command just points at that socket.

- **Socket:** `~/.ssh/claude-agent.sock`. Every ssh/scp/rsync/git command in this session starts
  with `export SSH_AUTH_SOCK=$HOME/.ssh/claude-agent.sock;` (the Bash tool keeps no env between
  calls).
- **Lifetime:** `8h` unless the user names one in this conversation ("24h session", "for 2
  days" → `24h`, `2d`). OpenSSH time format: `90m`, `8h`, `2d`.

## Steps

### 1. Check the agent

```bash
SOCK=$HOME/.ssh/claude-agent.sock; SSH_AUTH_SOCK=$SOCK ssh-add -l; echo "rc=$?"
```

- `rc=0` with keys listed: the agent is fine, so the denial is something else. Go to
  **Diagnose**.
- `rc=1` (agent alive, no identities): go to step 3.
- `rc=2` (no agent at that socket): go to step 2.

### 2. Start the agent, detached

```bash
SOCK=$HOME/.ssh/claude-agent.sock; rm -f "$SOCK"; ssh-agent -a "$SOCK" -t <lifetime> >/dev/null
```

Started outside tmux on purpose: an agent that lives inside a tmux window dies when the user
closes that window.

### 3. Load the key through tmux-helper

Pick the key from the host's config: `ssh -G <host> | awk '/^identityfile/{print $2}'`, the first
one that exists (default `~/.ssh/id_ed25519`).

Run the passphrase prompt with the **tmux-helper** skill's standard pattern (session
`claude-ssh-access`, nonce sentinel, prompt detection):

```bash
SSH_AUTH_SOCK=$HOME/.ssh/claude-agent.sock ssh-add -t <lifetime> <key>
```

When it reaches `Enter passphrase`, hand off exactly as tmux-helper says, naming the lifetime:

> SSH key needs your passphrase. Run `tmux attach -t claude-ssh-access` and type it; it stays
> loaded for **<lifetime>**. Tell me when it's done.

Wait for the user. Never ask for the passphrase in chat.

### 4. Verify and retry

`SSH_AUTH_SOCK=$HOME/.ssh/claude-agent.sock ssh-add -l` lists the key: done. Retry the original
command with the `export SSH_AUTH_SOCK=…;` prefix. Add `-A` only when the remote side needs the key
too (e.g. `git fetch` from GitHub on the remote host).

Tell the user the lifetime and when it ends, e.g. "loaded until 17:40 tomorrow (24h)".

## Diagnose

When the agent holds the key and ssh is still denied, the key isn't the problem. Check in order,
and report rather than retry:

- **Wrong user:** `ssh -G <host> | grep -E '^(user|hostname) '`. Try the host's known login
  (the ssh config, or memory) before guessing.
- **Key not authorized there:** `ssh -v` shows `Offering public key … ` with no `Server accepts
  key`. The user must add the key, or provide another way in.
- **Host key changed** (`REMOTE HOST IDENTIFICATION HAS CHANGED`): stop and tell the user. A
  possible MITM is theirs to judge.
- **Network** (`Connection refused`, `No route to host`, timeouts): not an auth problem; report it.
