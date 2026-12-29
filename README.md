# Infinity Video Skill

Turn any Antigravity workspace into a **remote Remotion-Studio-style video production pipeline** powered by your own **GitHub Pages (`github.io`)** player and **Google Drive (`Infinity Video`)** archive—without needing to run `localhost` Remotion Studio on your personal machine.

> If this workflow helps you build and preview videos remotely, please **Star this repository** on GitHub!

---

## How to Install

### Option 1 — Paste the GitHub Link into Antigravity (Recommended)

Open a new conversation in **Antigravity**, paste the prompt below (replacing the URL with this repository's link), and hit Enter:

```text
Install the skill from https://github.com/vedavyas1235/Infinity-Video and initiate Infinity Video Studio.
```

Antigravity will read `SKILL.md`, install the skill, check that your **Google Drive** and **GitHub** plugins are connected, and set everything up automatically.

---

### Option 2 — Manual Copy-Paste (For Non-Technical Users)

1. Click **`SKILL.md`** (or **`Infinity Video Skill.md`**) in this repository.
2. Click the **Copy raw file** icon in the top-right corner of the file viewer.
3. Open a new **Antigravity** chat, paste the contents, and type:
   > *"Save this as my `infinity-video` skill and initiate it."*

---

### Option 3 — Local CLI / Workspace Setup (For Technical Users)

Clone or copy `SKILL.md` into your workspace or global skills folder:

```bash
mkdir -p ~/.gemini/antigravity/skills/infinity-video
curl -fsSL https://raw.githubusercontent.com/vedavyas1235/Infinity-Video/main/SKILL.md -o ~/.gemini/antigravity/skills/infinity-video/SKILL.md
```

---

## Prerequisites

Make sure these two plugins are connected in Antigravity (the skill will prompt you with one-click connect cards if either is missing):

1. **Google Drive (`gdrive`)** — stores your raw notes, voiceovers, music, final MP4 exports, and archived project code under `Infinity Video/`.
2. **GitHub (`github`)** — clones `Vedavyas-R/Infinity-video` into your personal GitHub account (`<your-username>/Infinity-video`) and deploys your own live **Infinity Studio** viewer on GitHub Pages.

---

## What Happens After Setup

Once installed and initiated, the skill automatically:

1. Creates an **`Infinity Video`** folder in your Google Drive (if not already present).
2. Clones **`Vedavyas-R/Infinity-video`** as a clean, empty Studio shell into your own GitHub repository (`<your-username>/Infinity-video`).
3. Enables **GitHub Pages (`github.io`)** and gives you your personal live link:
   `https://<your-username>.github.io/Infinity-video/`
4. Explains the **Static Remote Viewer** workflow and asks what video you want to build first.

---

## Important Note About Remote Viewing

- Because Antigravity runs in a remote cloud VM, traditional local `localhost` Remotion Studio URLs aren't directly reachable from your personal browser.
- Your personal **Infinity Studio** link on GitHub Pages gives you a full Remotion-style interface (compositions sidebar, scene & beat index, multi-track `V1/V2/A1/A2` timeline, frame stepping, safe guides, speed/volume controls, and fullscreen hover controls) to inspect and review changes anywhere.
- **Static Read-Only Limitation:** GitHub Pages hosts static files only, so you cannot add clips, edit code, or export MP4s directly inside the web page—tell Antigravity what edits you want and it pushes live updates right to your Studio link.

---

## Production Lifecycle

1. **Iterate Fast:** Preview every visual & audio tweak directly on your `github.io` Studio link (no waiting for full MP4 renders on intermediate drafts).
2. **Finish & Archive:** Once you approve the final video, Antigravity renders the MP4, uploads the MP4 + thumbnail + complete project code `.zip` into `Google Drive → Infinity Video/<Project Name>`, and cleans your GitHub repository back to the empty Studio shell for your next project.
