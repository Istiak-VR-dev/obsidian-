---
title: "The Easiest Way to Setup Obsidian Git (4 Minutes)"
source: https://www.youtube.com/watch?v=5YZz38U20ws
author: Fleeting Notes (YouTube)
published: 2023-01-04
written_guide: https://linked-blog-starter.vercel.app/connect-obsidian-vault-with-github
captured: 2026-12-13
type: video-note
tags: [obsidian, git, sync, backup, setup]
---

# Obsidian Git setup (Fleeting Notes video)

> [!summary] In one sentence
> Connect Obsidian to a GitHub repository using the **Git** community plugin and a **GitHub personal access token**, so that your notes are backed up online and can be synced to other devices.

**Why it matters for my second brain:** this is the "sync and backup" layer from the [[README]] plan. Once it works, every note is saved to GitHub with full history, and any other computer can get the same vault.

---

## The steps, in plain words

| # | Video time | What to do | What it means |
|---|---|---|---|
| 1 | 0:12 | **Create a GitHub repository** (or fork an existing one). | This is the online "box" where your notes will live. |
| 2 | 0:26 | **Install Git** on your computer from [git-scm.com](https://git-scm.com). Macs usually have it already. | Git is the program that does the actual uploading and downloading. |
| 3 | 0:35 | **Make a personal access token** on GitHub: profile picture → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate. Give it the `repo` permission. Copy it and keep it somewhere safe. | A token is like a special password that only lets an app reach your repositories. |
| 4 | 1:27 | **Install the Git plugin** in Obsidian: Settings → Community plugins → turn them on → Browse → search "Git" → Install → Enable. | The plugin lets Obsidian talk to Git. A "not a git repository" error at this point is normal. |
| 5 | 1:48 | **Create a folder** in your vault to hold the repository (the video calls it `remote blog`). | The place on your computer where the online files will be copied to. |
| 6 | 1:56 | Press **Ctrl + P** (Cmd + P on Mac) and run **"Clone an existing remote repo"**. | This downloads the GitHub repository into Obsidian. |
| 7 | 2:02 | **Paste the repository address with your token in it**, like this: `https://<TOKEN>@github.com/<username>/<repo>.git`. Then type the folder name from step 5. | Putting the token in the address means you won't be asked to log in again. |
| 8 | 2:55 | **Restart Obsidian.** | The plugin needs a restart to pick up the new repository. |
| 9 | 3:00 | **Edit a note, then run the backup command** (Ctrl/Cmd + P → "Git: Commit-and-sync", called "Create backup" in older versions). Refresh GitHub to see the change. | Backup = save a snapshot and upload it. |
| 10 | 3:27 | **Turn on automatic saving** in the plugin's settings (auto commit and push every few minutes). | So you don't have to remember to back up by hand. |

---

## Things the video doesn't tell you (checked Dec 2026)

- **The plugin's name changed.** It was "Obsidian Git" and is now just **"Git"** in the community plugins list.
- **The video only syncs one folder, not the whole vault.** It clones the repo *into a subfolder*, so only that folder is backed up. Several viewers asked about this. **To sync your whole vault**, do it the way the [[README]] describes: clone the repo to your computer first, then in Obsidian choose *Open folder as vault* and pick that folder. The whole vault becomes the repository.
- **Use a safer token.** The video uses a classic token with no expiry that can reach *all* your repositories. A better choice is a **fine-grained token** that can only reach this one repository, with **Contents: Read and write** permission. You can give it a long expiry date such as one year.
- **Your token is stored on your computer in plain text** (inside the hidden `.git/config` file) once you put it in the address. That file is not uploaded to GitHub, but don't share your vault folder or paste that address anywhere.
- **If pushing fails with an email error**, GitHub is blocking a push that would reveal your private email. Fix: in the plugin settings (or with Git), set your author email to your GitHub "noreply" address, which is shown under GitHub → Settings → Emails.
- **If cloning fails on Windows**, viewers said their antivirus was blocking Git. Allow Git through it.
- **Images and attachments are backed up too**, as long as they are saved inside the repository folder.
- **Publishing as a website is optional.** The video's starter repo (`linked-blog-starter`) and Vercel are only needed if you want to publish notes as a public blog. For a private second brain, skip that part.

## Recommended settings for the Git plugin

| Setting | Value | Why |
|---|---|---|
| Auto commit-and-sync interval | 10 minutes | Saves your work regularly without you thinking about it. |
| Pull on startup | On | Gets the latest notes from other devices when you open Obsidian. |
| Push on commit-and-sync | On | Uploads right after saving. |
| Commit message | `vault backup: {{date}}` | Makes history easy to read. |

## Related

- [[README]]: the overall $0 sync plan (Obsidian + private GitHub repo + Git plugin + optional Claude skill)
- Written version of this video: <https://linked-blog-starter.vercel.app/connect-obsidian-vault-with-github>
