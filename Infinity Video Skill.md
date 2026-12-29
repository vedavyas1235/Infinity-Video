---
name: infinity-video
description: Portable Infinity Video Studio setup & video production skill. Connects Google Drive and GitHub, clones Vedavyas-R/Infinity-video into the user's own GitHub account, enables GitHub Pages (github.io) for remote Remotion-Studio-style viewing, creates an "Infinity Video" Google Drive folder, and manages the build → preview → Drive archive → GitHub cleanup cycle.
---

# Infinity Video Studio Skill

This skill sets up your personal **Infinity Video Studio** remote player on **GitHub Pages (`<your-username>.github.io/Infinity-video/`)** backed by **Google Drive (`Infinity Video`)** so you can build, preview, scrub, and export Remotion videos from any remote conversation without relying on unreachable `localhost` Studio servers.

---

## Step 1 — Prerequisites (Required Before Any Setup)

Before running any `gdrive`, `gh`, or `git` setup commands, verify **both** plugins are connected:

1. **Google Drive (`gdrive`)**:
   - Check connected plugins. If `gdrive` is not connected, output:
     `<plugin-card catalog-id="gdrive"></plugin-card>`
   - Read `/opt/antigravity/plugins/gdrive/skills/gdrive/SKILL.md` and confirm login with `gdrive auth status` before running any Drive command.
2. **GitHub (`github`)**:
   - Check connected plugins. If `github` is not connected, output:
     `<plugin-card catalog-id="github"></plugin-card>`
   - Read `/opt/antigravity/plugins/github/skills/github/SKILL.md` and confirm login with `gh auth status`.
3. If either plugin was just requested, **stop and wait** for the user to connect both and send a new message.

---

## Step 2 — One-Time Setup: Clone Template, Enable GitHub Pages & Create Drive Folder

Once both Google Drive and GitHub are connected, perform this setup automatically:

### 2A. Google Drive `Infinity Video` Folder
1. Check if a folder named `Infinity Video` already exists in the user's Drive:
   ```bash
   gdrive readonly search --name-exact "Infinity Video" --json
   ```
2. If no folder is returned (`mimeType == "application/vnd.google-apps.folder"`), create it in Drive root:
   ```bash
   gdrive mutate mkdir "Infinity Video" --json
   ```
3. Record the `Infinity Video` folder ID for pulls and final project archives.

### 2B. Clone `Vedavyas-R/Infinity-video` into User's Own GitHub Account
1. Detect the signed-in user's GitHub username:
   ```bash
   GH_USER=$(gh api user --jq '.login')
   ```
2. Check if `https://github.com/${GH_USER}/Infinity-video` already exists (`gh repo view "${GH_USER}/Infinity-video"`).
3. If it does **not** exist yet:
   - Clone the upstream template repo:
     ```bash
     git clone https://github.com/Vedavyas-R/Infinity-video.git /home/antigravity/Infinity-video
     ```
   - Ensure the repo is a clean, empty reusable Studio shell (if `src/projects/registry.ts` has a previous project active, remove the old project source folders and media under `public/audio/*`, `public/images/*`, set `export const ACTIVE_PROJECT: StudioProjectConfig | null = null;` in `src/projects/registry.ts`, update `src/Root.tsx` cleanly, and verify `npm ci && npm run lint && npm run build:web` passes).
   - Create `Infinity-video` on the user's personal GitHub account (via `create_github_repository` with `name: "Infinity-video"`, `private: false`, or `gh repo create "${GH_USER}/Infinity-video" --public`) and push `main`:
     ```bash
     git -C /home/antigravity/Infinity-video remote set-url origin "https://github.com/${GH_USER}/Infinity-video.git"
     git -C /home/antigravity/Infinity-video push -u origin main
     ```

### 2C. Enable GitHub Pages (`<username>.github.io`) & Deploy Live
1. Enable GitHub Pages with GitHub Actions workflow deployment on `${GH_USER}/Infinity-video`:
   ```bash
   gh api --method POST "repos/${GH_USER}/Infinity-video/pages" -f build_type="workflow" || \
   gh api --method PUT "repos/${GH_USER}/Infinity-video/pages" -f build_type="workflow"
   ```
2. Trigger/ensure the `.github/workflows/deploy-pages.yml` workflow runs on `main`:
   ```bash
   gh workflow run deploy-pages.yml --repo "${GH_USER}/Infinity-video" || true
   ```
3. Wait for the `Deploy Remotion Player to GitHub Pages` run to complete (`conclusion == "success"`), and verify the live site returns HTTP 200 at:
   `https://${GH_USER}.github.io/Infinity-video/`
4. Bookmark `https://${GH_USER}.github.io/Infinity-video/` as a `UserFacing: true` URL artifact.

---

## Step 3 — First-Run Explanation & Prompt (Mandatory Right After Setup)

Immediately after deploying and verifying `https://${GH_USER}.github.io/Infinity-video/`, give the user their live **Infinity Studio** link and explain these details clearly before starting any video work:

1. **Why remote `localhost` Remotion Studio isn't used here:**
   - Because this agent runs inside a remote cloud VM rather than directly on your personal PC, running a traditional local `remotion studio` server (`localhost:3000`) has strict remote limitations—you cannot open a VM's `localhost` directly on your own computer, and interactive remote browser panes cannot act as your full local video editing workspace.
2. **What your personal GitHub Pages link (`https://${GH_USER}.github.io/Infinity-video/`) does instead:**
   - Instead of waiting for slow full MP4 renders and Drive uploads on every tiny edit, every video project you build is plugged straight into **your own Infinity Studio** on GitHub Pages (`github.io`).
   - You can open that URL from any browser or phone to **interact with your video in a Remotion-Studio-style interface**: browse compositions, click scene & beat markers, scrub the multi-track timeline (`V1`, `V2`, `A1`, `A2`), step frame-by-frame, toggle safe-area guides, change playback speed, loop ranges, and inspect fullscreen with hover controls.
3. **Static Viewer Limitation (Read-Only):**
   - Because GitHub Pages is a **static web host** (with no Node.js or FFmpeg backend server), you **cannot** add new clips, save code changes, or export/render MP4 files directly from buttons inside the web page.
   - Instead, you review & inspect on your GitHub Pages link, tell me any edits you want, and I update the code and push straight to `${GH_USER}/Infinity-video` so your live Studio updates automatically (~45–60 seconds per push).
4. **End with the prompt:**
   - Ask the user directly: **"Your personal Infinity Studio and Drive folder are ready—what video would you like to create first?"**

---

## Step 4 — Ongoing Production Cycle (Build → Preview → Archive → Clean)

Repeat this exact loop for every video project:

1. **Build & Preview Fast on GitHub Pages:**
   - Pull notes, voiceovers, music, or assets from Google Drive's `Infinity Video` folder if provided.
   - Place the active Remotion project under `src/projects/<projectSlug>/` (assets in `public/images/` and `public/audio/`), wire it into `src/projects/registry.ts` (`ACTIVE_PROJECT = ...`) and `src/Root.tsx`, run `npm run lint && npm run build:web`, and push to `${GH_USER}/Infinity-video` (`main`).
   - Do **not** render MP4s or dump code to Google Drive on intermediate drafts—use the live GitHub Pages Studio link (`https://${GH_USER}.github.io/Infinity-video/`) for rapid visual & audio review.
2. **Archive & Clean Only When Completed (Not Every Time):**
   - Once the user confirms the video is finished:
     1. Render the final MP4 (using chunked `.mkv` + FFmpeg `concat` for multi-minute timelines) and optional thumbnail.
     2. Create a dedicated subfolder `Infinity Video/<Project Name>` on Google Drive (`gdrive mutate mkdir`).
     3. Zip the complete project source (`src/`, `public/`, `.github/`, configs—excluding `node_modules`, `dist`, `out`) and upload the code zip + final MP4 + thumbnail into `Infinity Video/<Project Name>`.
     4. **Clean GitHub back to empty Studio shell:** delete the finished project's source files & `public/audio/*`, `public/images/*`, reset `src/projects/registry.ts` to `ACTIVE_PROJECT = null` and `src/Root.tsx` cleanly, verify `npm run lint && npm run build:web`, and push to `origin main`.
   - Your GitHub repository stays lightweight and clean, and `https://${GH_USER}.github.io/Infinity-video/` stays ready for the next video project.
