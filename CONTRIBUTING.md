# Learner Guide: Contributing & Using This Repository

Welcome! Whether you are brand new to GitHub or comfortable with Git, this guide covers everything you need.

---

## 1. Getting Materials (No Account Needed)

- **Browse online:** Click any file or folder in this repository (or visit the pod webpage) to read slides, notebooks, and scripts.
- **Download everything:** Click the green **`<> Code`** button at the top of the repo → **Download ZIP**.
- **Clone with Git:**
  ```bash
  git clone https://github.com/reprorehab/<THIS-REPO>.git
  ```

---

## 2. Submitting Bootcamp Code, Slides, or Optional Assignments

Because learners do not push directly to the pod `main` branch, you will contribute via **Fork + Pull Request (PR)**—your TAs will review and merge it.

### Option A: Browser Only (No Git Installation Required)
1. Click **Fork** (top-right of this repository) → **Create fork**.
2. In **your fork**, open `bootcamp/` (or the target week folder).
3. Click **Add file → Upload files** (or **Create new file**).
   - **Important:** Put your files inside your own subfolder, e.g. `bootcamp/week03/jane-doe/my_script.R` (typing `/` in **Create new file** creates folders automatically).
4. Click **Commit changes**.
5. Click **Contribute → Open pull request** → fill out the short checklist → **Create pull request**.

### Option B: Git CLI / GitHub Desktop / RStudio
1. **Fork** this repository on GitHub, then **clone your fork** locally.
2. **Sync before starting new work:** Click **Sync fork** on your GitHub fork (or run `git pull upstream main`).
3. Create a branch (`git checkout -b week03-jane-doe`), add your files inside `bootcamp/weekXX/<your-name>/`, commit, and push to your fork.
4. Open a **Pull Request** on GitHub against `reprorehab/<THIS-REPO>` `main`.

---

## 3. Sharing Your Self-Guided Learning Project

Choose whichever option fits your project best:

- **Option A — Link your own repository (Recommended for full projects):**
  1. Create a public repository under **your own GitHub account** (you keep full ownership and portfolio credit).
  2. Open a Pull Request adding your row to the table in [`self-guided-projects/README.md`](self-guided-projects/README.md).
  - *Stuck on Pull Requests?* Open an Issue using the **[Project Submission template](.github/ISSUE_TEMPLATE/project-submission.md)** and a TA will add your project link for you.
- **Option B — Host files inside this pod repository (Great for smaller scripts/notebooks):**
  - Fork this repository and open a Pull Request adding your files under `self-guided-projects/<your-name>/`.

---

## 4. Three Quick Rules

1. **No Protected Health Information (PHI):** Never upload identifiable patient or human-subjects data. Use open, synthetic, or de-identified sample data only.
2. **Keep files under 25 MB:** For large datasets, upload them to OSF, OpenNeuro, Zenodo, or Google Drive and link to them instead.
3. **Use your own subfolder (`<your-name>/`):** Keeping your files in your own folder prevents merge conflicts with classmates.
