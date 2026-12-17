# Teaching Assistant (TA) Guide

This guide covers setting up your pod repository, adding code, and reviewing learner contributions. With **Maintain** access on your pod team, you can edit and merge directly on `main` without risk of breaking repository settings.

> **Code Only:** GitHub houses **code only** (scripts, notebooks, and Markdown documentation). Store presentation slides, handouts, recordings, and datasets in **Google Drive** (or OSF/OpenNeuro/Zenodo) and link to them in `README.md`.

---

## 1. Start-of-Year Setup (5 Minutes)

1. Edit [`README.md`](README.md) (click the **Edit** (pencil) icon in GitHub):
   - Fill in your **Pod Title / Focus**, **Teaching Assistants**, and **Resources & Links** (Syllabus, Slack, Google Drive, GitHub repo URL).
   - Fill in the **Phase 1: Bootcamp** weekly schedule table as dates/topics are confirmed.
2. Edit [`_config.yml`](_config.yml) to set `title` (e.g., `ReproRehab 2026 — Pod 1`) and `description`.
3. Visit your live pod webpage (`https://reprorehab.github.io/<THIS-REPO>/`)—any commit to `README.md` or `main` updates this site automatically within ~1 minute.
   *(If the page is not yet live, ask an Org Owner to toggle GitHub Pages on under **Settings → Pages → Deploy from branch `main` / `(root)`**.)*

---

## 2. How to Contribute as a TA

### Browser Only (Fastest for Weekly Updates)
- **Edit schedule or links:** Open [`README.md`](README.md) → click the **Edit** (pencil) icon → edit → **Commit changes** directly to `main`.
- **Add weekly code or notebooks:** Open `bootcamp/` → **Add file → Upload files** (or **Create new file**) → **Commit changes**. Store slides, handouts, recordings, and datasets in Google Drive and link them in `README.md`.
  - To create a weekly folder in the browser, click **Add file → Create new file** and type `bootcamp/week01/README.md`.
- **Share your TA Project:** Add your code to `ta-projects/<your-name>/` or add a summary and repo link to [`ta-projects/README.md`](ta-projects/README.md).

### Local Git / GitHub Desktop / RStudio / VS Code
1. Clone `https://github.com/reprorehab/<THIS-REPO>.git`.
2. **Always Pull before editing** (`git pull`) so you don't overwrite a co-TA's recent edits.
3. Add or update code/Markdown files, commit, and push to `main`.
   *(RStudio, Python, MATLAB, OS, and VS Code temp files are automatically ignored by `.gitignore`.)*

---

## 3. How to Review & Merge Learner Pull Requests

Learners contribute via **Fork + Pull Request**. Here is the 1-minute review workflow:

1. Click the **Pull requests** tab at the top of the repo and open the learner's PR.
2. Click the **Files changed** tab and run a quick 3-point check:
   - **Code only & No PHI:** Confirm the PR contains only code/Markdown—no datasets, slides, PDFs, recordings, or identifiable clinical/participant data.
   - **File size & hygiene:** No large files and no temp junk (`.DS_Store`, `.Rproj.user/`, `__pycache__/`, `*.asv`).
   - **Clean placement:** Files are inside the learner's own `<your-name>/` subfolder (or adding a row to `self-guided-projects/README.md`) without overwriting someone else's work.
3. **Request changes (if needed):** Click **Review changes → Request changes** (or comment on a specific line) explaining what to fix. The learner can push updates to their fork and the PR updates automatically.
4. **Accept & merge:** Return to the **Conversation** tab → click **Merge pull request → Confirm merge**.

### Handling "Project Submission" Issues
If a learner got stuck with Fork + PR and submitted their Self-Guided Learning project via an Issue:
1. Copy their name, project title, tools, and repo URL into the table in [`self-guided-projects/README.md`](self-guided-projects/README.md).
2. Commit to `main` and comment on the Issue with a quick thank-you, then click **Close issue**.

---

## 4. Optional: Upgrading to a Custom Quarto or Jupyter Book Site

By default, your pod site renders `README.md` directly via GitHub Pages—it requires zero build scripts and cannot break from browser edits. If your pod prefers a custom multi-page site:
- **Quarto:** Add `_quarto.yml`, `index.qmd`, and set `execute: freeze: auto` (commit `_freeze/` so GitHub Actions does not need to install R/Python packages), plus a `.github/workflows/publish.yml` Quarto deploy workflow.
- **Jupyter Book:** Add `_config.yml`, `_toc.yml`, and a GitHub Actions workflow deploying `_build/html` to `gh-pages`.
- Keep [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`TA_SETUP.md`](TA_SETUP.md) intact so learners and future TAs still know how to contribute.
