---
name: sso-reauth
description: >
  Renew an expired AWS SSO session with a device-code login the user approves from their phone
  via a one-tap link. Use when an aws, sops, terraform or other AWS-backed command fails on an
  expired or invalid SSO token ("Token has expired", "refresh cached SSO token failed",
  "UnauthorizedSSOTokenError", "aws sso login"), or when the user asks to re-login to AWS SSO.
---

# sso-reauth

An expired SSO token blocks every AWS-backed tool (aws, sops with KMS, terraform, `gitea-api`).
The fix is a **device-code login** run in tmux: the command prints a link with the code already
filled in, the user taps it on their phone, and the login completes on its own.

## Steps

### 1. Pick the profile

Take the first that applies:

1. The failing output names it (e.g. `run: aws sso login --profile personal-admin-management`).
2. The failing command names it: `--profile X`, or `AWS_PROFILE=X`.
3. The tool's own config: `sops` KMS keys carry `aws_profile` in `.sops.yaml` or in the
   encrypted file's `sops.kms[].aws_profile`; terraform has `profile =` in the provider block.
4. Memory or this conversation ties the task to an account (e.g. SystemFrame prod →
   `admin-system-prod`). Use it only when the link is explicit.

Still unsure: list the SSO profiles (`grep '^\[profile ' ~/.aws/config`) and ask the user with
AskUserQuestion, putting the likeliest first. Never guess between accounts.

Confirm the profile really is expired, unless the failing output already said so:
`aws sts get-caller-identity --profile <p>`. If it succeeds, the failure is something else: report
it.

### 2. Start the device-code login in tmux

Use the **tmux-helper** skill's pattern (session `claude-sso-reauth`, nonce sentinel), with this
command:

```bash
aws sso login --profile <p> --use-device-code --no-browser
```

`--no-browser` stops it trying to open a browser on a headless box, where it would hang.

### 3. Surface the link

Poll the pane until the prefilled link appears (a few seconds):

```bash
tmux capture-pane -t claude-sso-reauth -pJ -S - | grep -oE 'https://\S+user_code=\S+' | tail -1
```

`-J` joins wrapped lines: the pane wraps the long link, and without it the grep finds nothing.

Send the user one short message, link first, so it's one tap on a phone:

> AWS SSO for **<profile>** expired. Tap to approve: <link>
> (code `<XXXX-XXXX>`, valid ~10 min.) I'll continue once it goes through.

### 4. Wait for approval, then retry

Keep polling the pane (`capture-pane -pJ`, tmux-helper's loop, ~10 min bound) for the sentinel. `Successfully logged
into Start URL` with exit 0 means done. Then rerun the command that failed.

- **Exit non-zero or the code expired:** say so and offer a fresh link. Each run gives a new code;
  an old link stops working.
- **The user says they approved but the pane is still waiting:** capture the pane and show the
  last lines rather than restarting.

One login renews every profile that shares the same `sso_session`.
