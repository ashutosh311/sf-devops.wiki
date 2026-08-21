# GitHub SSH Access Setup — for the Claude Code Plugin

> **Track A · Using the Tool.** A no-assumptions, copy-paste walkthrough for setting up **SSH access** to the `Slalom/salesforce-devops` repository. You need this so Claude Code can clone Slalom's private plugin marketplace when you run **[Claude Code Setup](Claude-Code-Setup)** — Step 1.

This is a **one-time setup per machine**. Setup Time ~10 minutes. **You don't need to be a developer** — every command is provided in full, and there's a "✅ Check it worked" after each part.

---

## Why do I need this?

Installing the Slalom Otto plugin runs this command under the hood:

```bash
claude plugin marketplace add Slalom/salesforce-devops
```

To do that, Claude Code has to **clone a private GitHub repository over SSH**. SSH is just a secure way for your computer to prove to GitHub that it's really you — using a **key pair** (two matching files) instead of a password:

- a **private key** that stays secret on your machine, and
- a **public key** that you paste into GitHub once.

If you've never set this up, the install step will fail with an error like `Permission denied (publickey)` or `Repository not found`. This guide fixes that.

> **Already use `git` over SSH?** If `git clone git@github.com:...` already works for you today, you can skip straight to **[Step 5 — Authorise the key for Slalom SSO](#step-5--authorise-your-key-for-slalom-sso-required)** — that's the one extra step people miss.

---

## Before you start

| # | Requirement | How to check |
|---|---|---|
| 1 | **Membership of the `Slalom` GitHub org** | You can open [github.com/Slalom/salesforce-devops](https://github.com/Slalom/salesforce-devops) in a browser and see the code (not a 404). If you get a 404, ask your lead to be added — no SSH setup will help until you're a member. |
| 2 | **`git` installed** | Run `git --version` in a terminal. On macOS it's usually already there; on Windows install [Git for Windows](https://git-scm.com/download/win), which gives you **Git Bash** — run all commands below in Git Bash. |
| 3 | **A terminal** | macOS: **Terminal** app. Windows: **Git Bash** (installed with Git for Windows). |

---

## Step 1 — Check whether you already have an SSH key

Run this in your terminal:

```bash
ls -al ~/.ssh
```

Look for a pair of files named **`id_ed25519`** and **`id_ed25519.pub`** (or the older **`id_rsa`** / **`id_rsa.pub`**).

- **If you see them** → you already have a key. Skip to **[Step 3](#step-3--add-your-key-to-the-ssh-agent)**.
- **If the folder doesn't exist or is empty** (`No such file or directory`) → continue to Step 2 to create one.

---

## Step 2 — Generate a new SSH key

Replace the email with **your Slalom email address** and run:

```bash
ssh-keygen -t ed25519 -C "you@slalom.com"
```

You'll be asked three things — **press Enter to accept the default for all three**:

1. `Enter file in which to save the key` → just press **Enter** (accepts the standard location `~/.ssh/id_ed25519`).
2. `Enter passphrase` → press **Enter** for no passphrase (simplest), or type one if you prefer extra security. **If you set a passphrase, remember it** — you'll type it occasionally.
3. `Enter same passphrase again` → press **Enter** (or retype it).

✅ **Check it worked:** you'll see a "randomart image" and running `ls ~/.ssh` now shows `id_ed25519` and `id_ed25519.pub`.

---

## Step 3 — Add your key to the ssh-agent

The **ssh-agent** is a small helper that holds your key in memory so you don't re-enter your passphrase constantly.

**macOS:**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

> On newer macOS you can also store the passphrase in Keychain so you never re-enter it: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.

**Windows (Git Bash):**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

✅ **Check it worked:** `ssh-add -l` lists your key's fingerprint (not "The agent has no identities").

---

## Step 4 — Add your **public** key to GitHub

1. **Copy your public key to the clipboard.**

   **macOS:**
   ```bash
   pbcopy < ~/.ssh/id_ed25519.pub
   ```
   **Windows (Git Bash):**
   ```bash
   clip < ~/.ssh/id_ed25519.pub
   ```
   > If those don't work, just open the file and copy its contents manually: `cat ~/.ssh/id_ed25519.pub` — copy the entire line starting with `ssh-ed25519`.

2. Go to **[github.com/settings/ssh/new](https://github.com/settings/ssh/new)** (GitHub → your avatar → **Settings** → **SSH and GPG keys** → **New SSH key**).
3. **Title:** anything memorable, e.g. `Work MacBook — Slalom`.
4. **Key type:** leave as **Authentication Key**.
5. **Key:** paste (Cmd/Ctrl+V) — it should start with `ssh-ed25519` and end with your email.
6. Click **Add SSH key** (confirm with your GitHub password if prompted).

✅ **Check it worked:** back in your terminal, run:

```bash
ssh -T git@github.com
```

The first time, type **`yes`** when asked to trust GitHub's fingerprint. You should then see:

```
Hi <your-username>! You've successfully authenticated, but GitHub does not provide shell access.
```

That "does not provide shell access" line is **success** — it means the key works.

---

## Step 5 — Authorise your key for Slalom SSO (required)

**This is the step almost everyone misses.** The `Slalom` GitHub organisation enforces **SAML single sign-on (SSO)**. A brand-new SSH key works for your *personal* repos immediately, but it **won't access `Slalom/salesforce-devops` until you authorise it for the Slalom org**.

1. Go to **[github.com/settings/keys](https://github.com/settings/keys)**.
2. Find the key you just added and click the **Configure SSO** button next to it.
3. Next to **Slalom**, click **Authorize** and complete the SSO sign-in.

> No **Configure SSO** button? Either your org doesn't enforce SSO (nothing to do), or you're not yet a member of the `Slalom` org — see requirement 1 at the top.

✅ **Check it worked — the real test:** clone the repo over SSH:

```bash
git clone git@github.com:Slalom/salesforce-devops.git /tmp/slalom-ssh-test
```

If it clones without a `Permission denied` or `Repository not found` error, **your SSH access is fully working**. You can delete the test copy afterwards:

```bash
rm -rf /tmp/slalom-ssh-test
```

---

## Step 6 — (If needed) tell git to use SSH instead of HTTPS

Claude Code clones the marketplace from the shorthand `Slalom/salesforce-devops`, which git may try over **HTTPS** by default. If Step 1 of [Claude Code Setup](Claude-Code-Setup) still fails *after* the checks above pass, force git to use SSH for GitHub:

```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

This one-line rule transparently rewrites any `https://github.com/...` clone to use your SSH key instead. It's safe and applies to all your GitHub work.

✅ **Check it worked:** re-run the install command from [Claude Code Setup](Claude-Code-Setup) Step 1.

---

## Common errors & fixes

| You see… | Cause | Fix |
|---|---|---|
| `Permission denied (publickey)` | Key not added to GitHub, or ssh-agent doesn't have it | Re-do **Step 3** and **Step 4**; confirm with `ssh -T git@github.com` |
| `ERROR: ... is not a Slalom member` / clone gives `Repository not found` | Key not authorised for SSO, **or** you're not an org member | Do **Step 5**; if no SSO button, ask your lead to add you to the org |
| `Repository not found` even after SSO | git is using HTTPS, not SSH | Do **Step 6** |
| `Host key verification failed` | You answered "no" (or nothing) to the trust prompt | Re-run `ssh -T git@github.com` and type **`yes`** |
| `ssh-add: The agent has no identities` | Agent isn't running / key not loaded | Re-run the two commands in **Step 3** |
| Windows: `pbcopy`/`ssh` not found | You're in the wrong terminal | Use **Git Bash**, not PowerShell or CMD |

---

## Next step

👉 Return to **[Claude Code Setup — Step 1](Claude-Code-Setup#step-1--add-the-marketplace-and-install-the-plugin)** and install the plugin.

Still stuck? See the **[FAQ](User-FAQ)** or ask in your project channel.
