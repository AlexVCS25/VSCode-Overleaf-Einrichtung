# From Zero to Overleaf + GitHub + VS Code

Complete setup guide starting from no accounts and nothing installed.

---

## 1. Create Accounts

### GitHub
1. Go to [github.com](https://github.com) and click **Sign up**.
2. Choose a username, enter your email and a password, then verify your account.
3. Keep the browser tab open — you'll need it later.

### Overleaf
1. Go to [overleaf.com](https://overleaf.com) and click **Register**.
2. Sign up with your email (or use **Log in with Google** — your choice).
3. Once logged in, create a new project (e.g. **Blank Project**) or open an existing one.

> **Note:** GitHub sync requires an **Overleaf Premium (paid)** account. If you are at a university, check whether your institution provides a free premium subscription — many do.

---

## 2. Install Git

### macOS
Open **Terminal** (`Cmd + Space` → type `terminal`) and run:
```bash
git --version
```
If Git is not installed, macOS will prompt you to install **Xcode Command Line Tools** — click **Install** and wait for it to finish.

### Windows
Download and run the installer from [git-scm.com](https://git-scm.com/download/win). Accept all defaults.

### Linux (Debian/Ubuntu)
```bash
sudo apt update && sudo apt install git -y
```

Verify the install:
```bash
git --version
```

---

## 3. Configure Git (once, on your machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## 4. Install VS Code

1. Download from [code.visualstudio.com](https://code.visualstudio.com) and install it.
2. Open VS Code.

### Required: GitHub Extensions

Install these from the Extensions panel (`Cmd+Shift+X` on macOS / `Ctrl+Shift+X` on Windows/Linux):

| Extension | Publisher | Purpose |
|---|---|---|
| **GitHub Pull Requests** | GitHub | Review and manage PRs and issues from VS Code |
| **GitLens** | GitKraken | Inline blame, history, and branch visualisation |
| **GitHub Copilot** | GitHub | AI-powered code and text completions inline as you type |
| **GitHub Copilot Chat** | GitHub | Conversational AI assistant in a chat panel (ask questions, generate code) |

> **GitHub Pull Requests** is the most important one — it lets you sign in to GitHub directly from VS Code and integrates push/pull with your account.

#### Signing in to GitHub in VS Code
1. Open the **Accounts** icon in the bottom-left of VS Code (person icon).
2. Click **Sign in with GitHub**.
3. Complete the browser OAuth flow.

After signing in, VS Code can push/pull without you entering your password every time.

### Optional: LaTeX Extensions

Only needed if you want to compile `.tex` files locally in VS Code (otherwise Overleaf compiles for you):

- **LaTeX Workshop** by James Yu — syntax highlighting, live PDF preview, compilation.

> LaTeX Workshop requires a local LaTeX distribution to compile. If you only edit and push, you can skip this entirely and rely on Overleaf to compile.

### Optional: local LaTeX compiler

Only needed if you installed LaTeX Workshop and want local compilation:

- **macOS:** Install [MacTeX](https://www.tug.org/mactex/) (`brew install --cask mactex`)
- **Windows:** Install [MiKTeX](https://miktex.org/download)
- **Linux:** `sudo apt install texlive-full -y`

---

## 5. Create a GitHub Repository

1. On [github.com](https://github.com), click **+** → **New repository**.
2. Give it a name (e.g. `my-latex-project`), choose **Private** or **Public**.
3. Do **not** initialise with a README — leave it empty.
4. Click **Create repository** and copy the HTTPS URL shown (looks like `https://github.com/yourname/repo.git`).

---

## 6. Link Overleaf to GitHub

1. In Overleaf, open your project.
2. Click the **Menu** button (top-left hamburger icon).
3. Under **Sync**, click **GitHub**.
4. Click **Link to a GitHub Repository** and follow the OAuth flow to authorise Overleaf to access your GitHub account.
5. Select the repository you created in Step 5 (or let Overleaf create a new one).
6. Click **Push Overleaf changes to GitHub** to do the first sync.

From now on you can push/pull between Overleaf and GitHub from this same menu.

---

## 7. Clone the Repository Locally

Open a terminal and navigate to where you want to keep the project, then clone:

```bash
cd ~/Documents          # or any folder you prefer
git clone https://github.com/yourname/my-latex-project.git
cd my-latex-project
```

---

## 8. Open the Project in VS Code

```bash
code .
```

Or open VS Code manually and use **File → Open Folder** to select the cloned folder.

---

## 9. Daily Workflow

### Pull latest changes (always start here)
```bash
git pull origin main
```

### Edit files
Make changes to your `.tex` files in VS Code as normal.

### Commit and push to GitHub
```bash
git add -A
git commit -m "Describe what you changed"
git push origin main
```

### Sync GitHub → Overleaf
In Overleaf → **Menu** → **GitHub** → **Pull GitHub changes into Overleaf**.

### Sync Overleaf → GitHub
In Overleaf → **Menu** → **GitHub** → **Push Overleaf changes to GitHub**.

> Avoid editing the same file in both Overleaf and VS Code at the same time — always pull before you start to prevent merge conflicts.

---

## 10. Resolving Merge Conflicts (if they occur)

If `git pull` reports a conflict, open the conflicting file in VS Code. You will see markers like:

```
<<<<<<< HEAD
your local version
=======
the remote version
>>>>>>> origin/main
```

Edit the file to keep what you want, remove the markers, then:

```bash
git add <conflicting-file>
git commit -m "Resolve merge conflict"
git push origin main
```

---

## Quick Reference

| Action | Command |
|---|---|
| Pull latest | `git pull origin main` |
| Stage all changes | `git add -A` |
| Commit | `git commit -m "message"` |
| Push | `git push origin main` |
| Check status | `git status` |
| View history | `git log --oneline` |
