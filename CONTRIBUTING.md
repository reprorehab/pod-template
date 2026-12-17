# Learner Guide: Contributing & Using This Repository

Welcome! Whether you are brand new to GitHub or comfortable with Git, this guide covers everything you need.

> **Code Only:** GitHub houses **code only** (scripts, notebooks, and Markdown documentation). Do not upload presentation slides, PDFs, recordings, or datasets—keep those in Google Drive (or OSF/OpenNeuro/Zenodo) and link to them instead.

---

## 1. Getting Materials (No Account Needed)

- **Browse online:** Click any file or folder in this repository (or visit the pod webpage) to read code, notebooks, and scripts.
- **Download everything:** Click the green **`<> Code`** button at the top of the repo → **Download ZIP**.
- **Clone with Git:**
  ```bash
  git clone https://github.com/reprorehab/<THIS-REPO>.git
  ```

---

## 2. Submitting Bootcamp Code, Notebooks, or Optional Coding Assignments

Because learners do not push directly to the pod `main` branch, you will contribute via **Fork + Pull Request (PR)**—your TAs will review and merge it.

### Option A: Browser Only (No Git Installation Required)
1. Click **Fork** (top-right of this repository) → **Create fork**.
2. In **your fork**, open `bootcamp/` (or the target week folder).
3. Click **Add file → Upload files** (or **Create new file**).
   - **Important:** Put your code files inside your own subfolder, e.g. `bootcamp/week03/jane-doe/my_script.R` (typing `/` in **Create new file** creates folders automatically).
4. Click **Commit changes**.
5. Click **Contribute → Open pull request** → fill out the short checklist → **Create pull request**.

### Option B: Git CLI / GitHub Desktop / RStudio
1. **Fork** this repository on GitHub, then **clone your fork** locally.
2. **Sync before starting new work:** Click **Sync fork** on your GitHub fork (or run `git pull upstream main`).
3. Create a branch (`git checkout -b week03-jane-doe`), add your code files inside `bootcamp/weekXX/<your-name>/`, commit, and push to your fork.
4. Open a **Pull Request** on GitHub against `reprorehab/<THIS-REPO>` `main`.

---

## 3. Sharing Your Self-Guided Learning Project

Choose whichever option fits your project best:

- **Option A — Link your own repository (Recommended for full projects):**
  1. Create a public repository under **your own GitHub account** (you keep full ownership and portfolio credit).
  2. Open a Pull Request adding your row to the table in [`self-guided-projects/README.md`](self-guided-projects/README.md).
  - *Stuck on Pull Requests?* Open an Issue using the **[Project Submission template](.github/ISSUE_TEMPLATE/project-submission.md)** and a TA will add your project link for you.
- **Option B — Host code inside this pod repository (Great for smaller scripts/notebooks):**
  - Fork this repository and open a Pull Request adding your code under `self-guided-projects/<your-name>/`.

---

## 4. Quick Rules

1. **Code and Markdown only:** Do not commit datasets, slides, PDFs, or recordings—host them in Google Drive, OSF, OpenNeuro, or Zenodo and link to them.
2. **No Protected Health Information (PHI):** Never commit identifiable patient or human-subjects data.
3. **Keep files lightweight:** Keep repository files small and link large external outputs instead.
4. **Use your own subfolder (`<your-name>/`):** Keeping your code in your own folder prevents merge conflicts with classmates.
