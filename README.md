# LabTeX

LabTeX is a self-hosted web app where your lab writes LaTeX and Quarto documents together in the browser. It runs on your own server, so your documents, accounts and data stay with you.

**What you can do with it**

- Edit the same document at the same time as your colleagues, with live cursors, tracked changes and comments.
- Compile LaTeX (pdfLaTeX, XeLaTeX, LuaLaTeX) and Quarto documents to PDF, and preview Quarto documents as web pages.
- Jump between the source and the PDF in both directions, for LaTeX and Quarto.
- Get errors explained in plain language, linked to the line that caused them.
- Run the Python cells of a Quarto document on your own computer, with your own Python and data, and share the results with the project.
- Convert documents between LaTeX and Quarto.
- Share projects with people in and outside the lab, using five permission levels.
- Assign tasks, @mention teammates, and get notified about what changed.
- Keep a shared lab bibliography and lab templates.
- Go back to any earlier version of a project.

## Contents

- [Getting started](#getting-started)
- [The Projects page](#the-projects-page)
- [Working in the editor](#working-in-the-editor)
- [Compiling, the PDF preview and errors](#compiling-the-pdf-preview-and-errors)
- [Writing in Quarto](#writing-in-quarto)
- [Running Python with the LabTeX Python helper](#running-python-with-the-labtex-python-helper)
- [Converting between LaTeX and Quarto](#converting-between-latex-and-quarto)
- [Working together](#working-together)
- [Bibliographies and templates](#bibliographies-and-templates)
- [Version history](#version-history)
- [For lab admins](#for-lab-admins)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Installing LabTeX on a server](#installing-labtex-on-a-server)
- [Configuration](#configuration)
- [Security model](#security-model)
- [How it works (for developers)](#how-it-works-for-developers)

---

## Getting started

### Creating an account

Open LabTeX in your browser and click **Sign up**. Enter your name, email and a password of at least 8 characters. If your lab uses a registration code, you'll need that too.

**The very first account created on a new server becomes the lab administrator.**

### Accounts and the lab team

Having an account and being on the **lab team** are two different things:

| | Anyone with an account | Lab-team members |
|---|---|---|
| Create their own projects | ✓ | ✓ |
| Open projects shared with them | ✓ | ✓ |
| See the Team directory | | ✓ |
| Use the lab bibliography (`lab.bib`) and lab templates | | ✓ |
| See projects shared with "everyone in the lab" | | ✓ |

So you can work with co-authors, students and collaborators from other groups without giving them access to the lab's shared material. A lab admin decides who joins the lab team (see [For lab admins](#for-lab-admins)).

### Your account menu

Click your name in the top bar to change your password, open the **Python helper** page, or sign out. The ☀ button next to it switches between **Light**, **Dark** and **Match system**.

---

## The Projects page

This is the first page after signing in.

- **+ New project** starts a project from a template: a blank article, a paper with BibTeX, a thesis, a Beamer presentation, a **Quarto article**, or any **lab template** your colleagues have published.
- **Import .zip** creates projects from `.zip` files of LaTeX or Quarto sources. You can pick several zips at once, or drag them onto the page, and each one becomes its own project. LabTeX finds the main document for you. For Quarto, that's the `.qmd` that includes the others, or `main.qmd`/`index.qmd`.
- **⇄ Convert files** converts `.tex` and `.qmd` files between LaTeX and Quarto without making a project first (see [Converting between LaTeX and Quarto](#converting-between-latex-and-quarto)).
- The tabs filter your projects: **All projects**, the ones you own, **Shared with me**, and the **Lab workspace** (projects shared with the whole lab).
- **My tasks** lists the tasks assigned to you or created by you, grouped into overdue, today, this week and later. Your open tasks also appear at the top of the Projects page.

Each project's ⋯ menu lets you rename it, make a copy, download it, or delete it (owners only).

---

## Working in the editor

### Layout

The top bar switches between **Editor**, **Split** and **PDF** views. On the left is the file list, in the middle the source editor, and on the right the PDF (or web-page) preview.

### Files and folders

- Use the buttons above the file list to create a **new file** (📄), a **new folder** (📁) or **upload files** (⤒). You can also drag files from your computer onto the file list, including images, data and `.bib` files.
- Each file's ⋯ menu lets you rename or move it, download it, delete it, convert it between LaTeX and Quarto, or **Set as main document**. The main document is marked with a ★, and it's the file that gets compiled.

### Editing

- Syntax highlighting for LaTeX, Markdown/Quarto (including the Python inside Quarto code cells), BibTeX and Python.
- **Autocomplete**:
  - LaTeX commands and environments; typing `\begin{…}` adds the matching `\end{…}`.
  - Citation keys in `\cite{}` from your `.bib` files and the lab bibliography.
  - Labels in `\ref{}`.
  - File names in `\input{}`, `\includegraphics{}` and similar.
  - In Quarto, typing `@` suggests citation keys and cross-reference labels (`@fig-…`, `@tbl-…`, `@eq-…`, `@sec-…`).
- Your browser's spell-check underlines misspelled words.
- Ctrl/⌘+B and Ctrl/⌘+I wrap the selection in bold or italic, and Ctrl/⌘+/ comments out the current line. Ctrl/⌘+F searches the current file.

### Searching the whole project

Click 🔍 above the file list, or press **Ctrl/⌘+Shift+F**, to search every text file in the project. If you've selected some text, the search starts with it.

- Use the three buttons next to the search box to **match case** (Aa), match **whole words** (ab), or use a **regular expression** (.*).
- Results are grouped by file and show the line number and the matching text. Click a file name to fold or unfold its results.
- Click a result to open that file with the match selected.
- Click ✕ to go back to the file list.

The search always uses the latest text, including what your colleagues are typing right now. It runs in your browser, so a slow regular expression can't slow down the server.

---

## Compiling, the PDF preview and errors

### Compiling

Click **Recompile**, or press **Ctrl/⌘+S** or **Ctrl/⌘+Enter**. The small ▾ next to Recompile offers:

- **Auto-compile while typing**: recompiles a moment after you stop typing.
- The **compiler**: pdflatex, xelatex or lualatex. Use XeLaTeX or LuaLaTeX for system fonts (`fontspec`) and documents with many Unicode characters (accents, symbols such as ∠ or ±, non-Latin scripts).

BibTeX, biber, glossaries, acronyms and nomenclature run automatically when your document needs them. Recompiles are incremental, so they're fast.

### Jumping between the source and the PDF (SyncTeX)

- **Source → PDF:** put your cursor on a line and click **Go to PDF →**. The PDF scrolls to that spot and highlights it.
- **PDF → source:** double-click anywhere in the PDF. The editor opens the right file at the right line, even if it's in another file.

This works for LaTeX projects and for the PDF of Quarto projects, including chapters pulled in with `{{< include >}}`. For Quarto, LabTeX finds the matching line by comparing words, because Quarto doesn't record where each line came from. A Quarto jump may land a line or two off, especially around equations and figures.

The PDF toolbar has zoom buttons, **Fit width**, a page counter, and a download button.

### Errors explained

When a compile fails, LabTeX shows a short description of each error instead of just "compilation failed". Each one says:

- what went wrong, in plain language (e.g. "`\textbff` isn't defined. Check the spelling, or add the `\usepackage{...}` that provides it.");
- the file and line it came from; click it to jump there;
- for common problems, how to fix it: missing packages, option clashes, missing figures, undefined references or citations, characters the compiler can't print, missing include files, and more.

Click **Logs** to see every error and warning, and the full raw log if you need it. For Quarto projects, the logs also list any settings LabTeX ignored for safety and notes such as adjusted figure paths.

### Downloading

- **☰ Menu → Download PDF** downloads the PDF.
- **☰ Menu → Download source (.zip)** downloads all project files.
- **☰ Menu → Make a copy** duplicates the project.

---

## Writing in Quarto

### Starting a Quarto project

- **New project → Quarto article** gives you a working `main.qmd` with a bibliography.
- Or import a `.zip` of Quarto files, or make any `.qmd` the main document (its ⋯ menu → **Set as main document**).

### PDF and HTML

Above the preview, the **PDF / HTML** switch chooses the output.

- **PDF** is made by Quarto through LaTeX. It uses the compiler from the project settings unless your document sets `pdf-engine` itself. Imported Quarto projects start with XeLaTeX, which handles Unicode symbols.
- **HTML** shows the document as a web page. Math uses the browser's built-in MathML, so it works without internet access. The preview runs in a sandboxed frame at a private link that expires after two hours.

### Documents with several chapters

LabTeX compiles one main document. To combine chapters, write a `main.qmd` that includes them:

```markdown
---
title: "Progress Report"
author: "Your Name"
bibliography: references.bib
number-sections: true
format:
  pdf:
    documentclass: report
---

# Introduction

{{< include sections/ch1_intro.qmd >}}

# Initial Testing

{{< include sections/ch4_initial_testing.qmd >}}
```

Things to know:

- **Include paths** are relative to the top folder of the project and are case-sensitive. If a file isn't found, the error names the missing file and suggests the right path when there's a file with the same name elsewhere in the project.
- **Settings blocks** (the `---` section at the top) in included files are ignored; only `main.qmd`'s settings apply. Put a chapter's title in `main.qmd` as a `#` heading instead, as above.
- **Headings:** with `documentclass: report` or `book`, `#` headings become chapters. If your chapter files start at `##`, add a `#` heading for each chapter in `main.qmd` (as above). Otherwise every `##` section becomes its own chapter.
- **Figure paths** in an included file may be written relative to that file (like `../figures/plot.svg`). LabTeX adjusts them automatically and notes this in the logs.
- **SVG figures** are converted to PDF automatically for the PDF output.

### Python cells

Python cells can run on your own computer with the LabTeX Python helper (next section). The server itself never runs code. Projects without a helper show code cells as code listings.

### What isn't supported

- Quarto extensions and custom formats (such as journal formats installed with `quarto add`).
- Filters and project scripts (`pre-render`/`post-render`).
- Mermaid diagrams. Export them as images instead.
- Quarto book or website projects (`_quarto.yml` with a chapter list). Use a `main.qmd` with includes as shown above.
- R, Julia and other languages. Their cells are shown as code.

Settings that could run programs or read files outside the project are ignored, and the logs list anything that was ignored.

---

## Running Python with the LabTeX Python helper

The helper is a small program you run on your own computer. When someone clicks **▶ Run Python** in a Quarto project, the helper runs the Python cells there, with the Python you chose and with your local data. It sends back the results (printed output, tables, plots). Results are saved with the project, so everyone sees them in the PDF and HTML preview, even without a helper of their own.

### 1. Set up the helper (once per computer)

1. Open **your name → Python helper** and download `labtex_helper.py`. It's a single file that needs Python 3.8 or newer and no extra packages.
2. Pair it with your account using the command and one-time code shown on that page:
   ```bash
   python labtex_helper.py pair <server address> <code>
   ```
3. Choose which Python to use, like choosing an interpreter in VS Code:
   ```bash
   python labtex_helper.py interpreters   # lists system Pythons, venvs, conda and pyenv environments
   python labtex_helper.py use 2          # pick one by its number
   ```
4. Start the helper and leave it running while you work:
   ```bash
   python labtex_helper.py
   ```

The Python helper page lists your paired computers. From there you can rename them or remove one.

### 2. Point projects to your data

Data stays on your computer and is never uploaded. A project names the datasets its code uses (**☰ Menu → Project settings → Python datasets**, e.g. `pv-measurements`). Each person links that name to their own copy of the folder:

```bash
python labtex_helper.py link pv-measurements ~/Drive/pv-data
```

In the code, read files through the name:

```python
import labtex
df = pd.read_csv(labtex.data("pv-measurements") / "run1.csv")
```

The same code then works on every teammate's computer, wherever their copy of the data lives.

### 3. Run

Click **▶ Run Python** in the project. The status next to the button shows "waiting for approval", progress, and the result. The PDF recompiles automatically when the run finishes.

### Approval

The helper asks before running code that someone else wrote, because a cell can do anything you can do on your computer.

- If only you changed the code since your computer last ran the project, it runs without asking.
- If anyone else changed it, or the code came from an upload, import, restore or conversion, the helper first shows you:
  - exactly what changed and who changed it;
  - which data folders the code can read.

  Then it asks before running.
- Answer **a** to trust that project from then on.
- `python labtex_helper.py ask always|changes|never` changes the default.

### Results

- Each cell's output is saved and tied to that cell's code. If the code changes later, the old output stays in the document marked **Outdated output** until someone runs Python again.
- **Logs → Python results** shows who ran it, on which computer, with which Python and package versions, and a fingerprint of the data folders. This makes results easy to trace.
- Only people with **Editor** access can run Python, and only on their own paired computers.
- Printed output and plots are visible to everyone in the project; data files are not.
- Cells run in order in one Python session from a temporary copy of the project, so files the code writes are not kept.
- The helper needs neither Quarto nor Jupyter on your computer. It connects to the same address you use in the browser, so it works from anywhere your browser does.

---

## Converting between LaTeX and Quarto

Open the converter from any of these places:

- in a project: **☰ Menu → Convert LaTeX ⇄ Quarto…**;
- a file's ⋯ menu;
- **⇄ Convert files** on the Projects page, without a project. You can upload `.tex` and `.qmd` files and whole project `.zip`s together.

You can convert one file or many at once. Results can be added to the project (Editors and above), saved as a new project, or downloaded as a `.zip`. **Your original files are never changed.**

Settings cover:
- cross-references, citations and line wrapping;
- figure conversion (PDF/EPS/SVG to PNG or JPEG, at a chosen resolution and quality);
- text encoding, line endings and `.zip` compression.

**LaTeX → Quarto**

- The result is saved as `<name>-quarto.qmd`, so it can never overwrite your `.tex`.
- The document class, packages, macros, page layout and fonts carry over. Some go into the `.qmd` settings block, and some into small files in `quarto-partials/`, which should stay next to the `.qmd`.
- Anything without a Markdown equivalent stays as raw LaTeX, so the PDF still matches the original. Examples: custom title pages, TikZ, complex tables.
- Cross-references become `@fig-…`, `@tbl-…`, `@eq-…` and `@sec-…`.
- In the results, click **Compile with Quarto** to try it right away.

**Quarto → LaTeX**

- Understands:
  - cross-references;
  - figure and subfigure layouts;
  - table captions and numbered equations;
  - callout boxes;
  - content shown only in PDF or only in HTML;
  - `{{< include >}}`, `{{< pagebreak >}}` and `{{< meta >}}`;
  - `format: pdf:` settings.
- Code cells become code listings. They aren't run, so their output isn't included.

**Round trips** (LaTeX → Quarto → LaTeX) were tested on thesis, proposal, report, conference-paper and syllabus templates. They compile with the same page count in almost all cases, with 91–100% of the text matching. Quarto writes "Figure 1" and "Equation 1" for references, so a LaTeX "Eq. (1)" comes back as "Equation 1".

---

## Working together

### Editing at the same time

Everyone with Editor access can type in the same file at once. You see each person's cursor and name in their color, and edits never conflict. The top bar shows who else is in the project. When someone compiles, everyone's PDF updates.

### Track changes and comments

Click **Review** above the editor to open the review panel.

- **Track changes:** turn it on, and from then on everyone's edits become suggestions. Insertions are highlighted and deletions struck through, colored by author. Accept or reject suggestions one at a time or all at once. The PDF is always built as if all suggestions were accepted. Ctrl/⌘+Z also undoes "marked as deleted" suggestions.
- **Comments:** select text and click **💬 Comment**, or press **Ctrl/⌘+Alt+M**. Comment threads can be replied to, resolved and reopened. Type `@` in a comment to mention a teammate; they get a notification.
- **✓ Task** on a comment thread turns it into a task.

### Sharing and roles

Click **👥 Share** in a project. Start typing a name or email, choose a role, and click **Share**.

| Role | Can |
|---|---|
| **Viewer** | Read, compile and download |
| **Commenter** | Everything a Viewer can, plus comment and create tasks |
| **Editor** | Everything a Commenter can, plus edit files, accept or reject suggestions, and run Python |
| **Admin** | Everything an Editor can, plus manage sharing and project settings |
| **Owner** | Everything an Admin can, plus delete the project or transfer ownership |

**Who the Share box suggests:**

- Lab-team members, for people on the lab team.
- After you type 3 letters of a name or email, any LabTeX account with a university email address (`pdx.edu` by default), even if that person isn't on the lab team. These suggestions are shown to lab members and to people who have a university address themselves. Matches start at the beginning of a first name, last name or email, and at most 8 are shown, so nobody can list everyone who has signed up.
- You can always type someone's full email to share with any LabTeX account. People without an account need to sign up first.

To change someone's role, use the menu next to their name. The same menu has **Remove access** and, for owners, **Make owner**. The server checks every change against the person's role, not just the buttons on screen.

### The lab workspace

In the Share dialog, **Lab workspace** gives everyone on the lab team access (view, comment or edit), including people who join later. These projects appear under the **Lab workspace** tab on the Projects page.

### The Team page

The **Team** page (lab-team members only) lists everyone in the lab with:
- their title;
- whether they're online now;
- how many projects and open tasks you share.

Open someone's profile to share one of your projects with them or assign them a task.

### Tasks

Open **✓ Tasks** in any project to create a task. A new task links to the line you're on.

- Each task has an assignee, a due date and a status (to do, in progress, done).
- Click a task to jump to its line.
- **My tasks** on the Projects page collects your tasks across all projects.

### Notifications

The 🔔 bell shows a live count of what's new:
- projects shared with you, and role changes;
- task assignments, completions and due-date reminders;
- comments on your projects and replies to your threads;
- @mentions;
- labelled versions;
- for admins, new sign-ups.

Clicking a notification opens the exact project, comment thread or task. You can also turn on desktop notifications for when LabTeX is in a background tab. LabTeX doesn't send email.

---

## Bibliographies and templates

- **The lab bibliography:** every lab-team member can edit a shared `lab.bib`. Any project can cite from it with `\bibliography{lab}` (BibTeX) or `\addbibresource{lab.bib}` (biblatex). Its keys appear in citation autocomplete.
- **Lab templates:** to offer a project as a starting point for everyone in the lab, tick **☰ Menu → Project settings → Lab template** and add a short description. It then appears in the **+ New project** dialog.

---

## Version history

Click **🕘 History** in a project.

- A snapshot is saved automatically after successful compiles, at most one every 2 minutes.
- Click **Save version** to keep a snapshot with a label, such as "Sent to advisor". Labelled versions notify the project's members.
- Select any version to see a line-by-line diff against the current files.
- **Restore** a single file or the whole project, or **download** any version as a `.zip`.

Before a restore, LabTeX saves a snapshot of the current state, so you can undo it.

---

## For lab admins

Lab admins manage people from the **Team** page.

- **New sign-ups:** choose who can join.
  - *Anyone can sign up; I add people to the lab team* (the default). New accounts can work on their own projects right away, and each admin gets a notification.
  - *Anyone can sign up and joins the lab team automatically.*
  - *Sign-up is off; only admins create accounts.*
- **Not on the lab team** lists accounts that aren't on the team. Click **Add to lab team**, or **Delete account**. A deleted user's projects are transferred to you.
- **+ Add member** creates an account directly.
- A member's ⋯ menu lets you reset their password, give or remove admin rights, or **Remove from lab team**. Removed members keep their account and their own projects.
- **Share suggestions by email domain:** under "When sharing, also suggest accounts with these email domains", list the domains to suggest in the Share dialog (e.g. `pdx.edu, ohsu.edu`). Leave it empty to turn this off. LabTeX doesn't verify email addresses, so a pdx.edu address is a hint, not proof of identity.
- Lab admins can open every project.

---

## Keyboard shortcuts

| Shortcut | Does |
|---|---|
| Ctrl/⌘+S or Ctrl/⌘+Enter | Compile |
| Ctrl/⌘+Shift+F | Search all files in the project |
| Ctrl/⌘+F | Search the current file |
| Ctrl/⌘+B / Ctrl/⌘+I | Bold / italic |
| Ctrl/⌘+/ | Comment or uncomment the line |
| Ctrl/⌘+Alt+M | Comment on the selected text |
| Ctrl/⌘+Z | Undo |
| Double-click in the PDF | Jump to the source line |

---

## Installing LabTeX on a server

### Quick start with Docker (recommended)

You need a Linux machine with Docker and Docker Compose, about 8 GB of free disk space (for TeX Live and Quarto), and at least 2 GB of RAM.

```bash
# 1. Copy the labtex folder to the server, then:
cd labtex

# 2. Edit docker-compose.yml:
#    - REGISTRATION_CODE: a secret people must enter to sign up,
#      or delete the line to let anyone sign up (an admin still decides who joins the lab team).

# 3. Build and start. The first build downloads TeX Live and Quarto and takes a while.
docker compose up -d --build

# 4. Open http://SERVER:3000 and create the first account: it becomes the administrator.
```

All data lives in `./labtex-data`, a single SQLite database with users, projects, files and history. **Back up this folder.** For example, as a nightly job in root's crontab:

```bash
0 3 * * *  cd /path/to/labtex && docker compose stop labtex && tar czf /backups/labtex-$(date +\%F).tgz labtex-data && docker compose start labtex
```

To update LabTeX, replace the folder's files (keep `labtex-data`) and run `docker compose up -d --build` again.

### HTTPS (strongly recommended beyond a trusted network)

Put a reverse proxy in front of LabTeX. With [Caddy](https://caddyserver.com), this is the whole `Caddyfile`:

```
latex.yourlab.org {
    reverse_proxy localhost:3000
}
```

Caddy gets certificates automatically and handles WebSockets. Then set `SECURE_COOKIES: "true"` and `TRUST_PROXY: "true"` in `docker-compose.yml`.

For nginx, include the WebSocket headers:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 1h;
    client_max_body_size 120m;
}
```

### Running without Docker

```bash
sudo apt install texlive-full latexmk nodejs npm                 # Node 20+ required
sudo apt install pandoc poppler-utils ghostscript librsvg2-bin   # conversion and figures (pandoc 3+)
# Install Quarto (https://quarto.org/docs/download/) to compile .qmd projects
npm ci
npm run build
DATA_DIR=/var/lib/labtex PORT=3000 npm start
```

> **Security note:** without Docker, TeX runs as the same user as the server. pdfLaTeX and XeLaTeX are restricted to the project folder, but **LuaLaTeX can read any file the server user can read, including the database**. If your users aren't fully trusted, use Docker. Or copy its setup: create a separate `texrunner` user, add the sudoers rule `labtex ALL=(texrunner) NOPASSWD: /usr/bin/env`, and set `COMPILE_USER=texrunner`, with `BUILD_DIR` set to a folder with mode `711`.

---

## Configuration

Set these in `docker-compose.yml` (or as environment variables without Docker).

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | HTTP port |
| `DATA_DIR` | `./data` | Where the SQLite database lives |
| `BUILD_DIR` | `$DATA_DIR/builds` | Compile working folders (a cache; safe to delete) |
| `ALLOW_REGISTRATION` | `true` | `false` turns sign-up off completely, whatever the Team page says (the first user can always register) |
| `REGISTRATION_CODE` | *(none)* | If set, sign-up requires this code |
| `SECURE_COOKIES` | `false` | Set to `true` when served over HTTPS |
| `TRUST_PROXY` | `false` | Set to `true` behind a reverse proxy |
| `COMPILE_USER` | *(none; `texrunner` in Docker)* | Run TeX as this user via sudo |
| `COMPILE_TIMEOUT_SECONDS` | `120` | Stop LaTeX compiles that run longer than this |
| `MAX_CONCURRENT_COMPILES` | `3` | LaTeX compiles that run at once; the rest wait in line |
| `MAX_UPLOAD_MB` | `50` | Upload limit per file |
| `ALLOWED_ORIGINS` | *(none)* | Extra origins allowed to open WebSockets (comma-separated) |
| `PANDOC_BIN` | `pandoc` | pandoc program used for conversion |
| `QUARTO_BIN` | `quarto` | Quarto program used to compile `.qmd` projects |
| `MAX_CONCURRENT_QUARTO` | `2` | Quarto renders that run at once. They wait in a separate line, so Quarto work never delays LaTeX compiles |
| `QUARTO_TIMEOUT_SECONDS` | `180` | Stop Quarto renders that run longer than this |
| `CONVERT_TIMEOUT_SECONDS` | `120` | Stop conversions that run longer than this |

The sign-up mode and the email domains for share suggestions are set by admins on the Team page, not here.

---

## Security model

- Passwords are hashed with bcrypt. Sessions use HttpOnly, SameSite=Lax cookies. Failed logins are rate-limited.
- **TeX:**
  - Only TeX Live's *restricted* shell escape is allowed. Trusted helpers such as `bibtex`, `makeindex`, `repstopdf` and `latexminted` can run, but arbitrary `\write18` commands can't.
  - TeX can only read and write inside the project's own folder.
  - `latexmkrc` files inside projects are ignored, because they are Perl code. LabTeX uses its own.
  - In Docker, TeX runs as a separate `texrunner` account that can't read the database, and compiles are stopped after the time limit.
- **Quarto:** code cells are never run on the server. Filters, extensions, project scripts, engine options and file paths that point outside the project are removed before rendering. The HTML preview runs in a sandboxed frame.
- **Python:** code runs only on users' own computers, through the helper, after the approval rules described above. Helper tokens are stored hashed and can be removed from the Python helper page.
- **Roles:** the server checks every edit, comment and setting change against the person's role, not just the buttons on screen.
- **Search** runs in the browser on files the person can already read.

---

## How it works (for developers)

```
browser ──HTTP──▶ Express API (auth, projects, files, compile, history, tasks)  ──▶ SQLite
        ──WS────▶ /ws/doc/<file>      Yjs sync + cursors (one room per open file)
        ──WS────▶ /ws/project/<id>    file-tree changes, presence, compile and task events
compile: files are written to a per-project build folder, then latexmk (LaTeX) or quarto
         (Quarto) runs there; the PDF, log and SyncTeX data are returned
helper:  labtex_helper.py long-polls /api/helper/next, runs cells locally, posts the outputs back
```

- `server/`:
  - `index.js`: REST API.
  - `collab.js`: Yjs WebSocket server.
  - `compile.js`: latexmk, queues, log parser.
  - `diagnose.js`: plain-language error explanations.
  - `quarto.js`: Quarto rendering and safety checks.
  - `qsync.js`: SyncTeX for Quarto.
  - `python.js`: Python helper API.
  - `convert/`: pandoc conversion with Lua filters.
  - `db.js`, `auth.js`, `templates.js`.
- `client/`: the single-page app (CodeMirror 6, y-codemirror, pdf.js), bundled by esbuild into `public/app.js`.
- `helper/labtex_helper.py`: the Python helper (standard library only).

To add built-in templates, edit `server/templates.js`. Usually it's easier to make a project and tick **☰ Menu → Project settings → Lab template**.
