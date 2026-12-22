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
- Assign tasks, @mention teammates, and get notified about what changed, in the app and by email.
- Keep a shared lab bibliography and lab templates.
- Go back to any earlier version of a project.
- Sync projects with GitHub repositories, both ways.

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
- [Syncing with GitHub](#syncing-with-github)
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

### Document outline

Below the file list, **Outline** shows the headings of your document as a tree: chapters, sections and subsections in LaTeX (plus the abstract and, in Beamer, the slide titles), or the `#` headings in Quarto. The section your cursor is in is highlighted and follows you as you move or type.

- **Click a heading** to jump to it, even if it's in another file.
- **The whole document:** when the open file is the main document or a file it includes (`\input`, `\include`, `\subfile`, `\import`, `{{< include >}}`), the outline covers the whole document across files and says "whole document". Other files show their own headings.
- Unnumbered headings (`\section*`, `{.unnumbered}`) are shown in italics. Commented-out headings and `#` lines inside code cells are ignored.
- Click ▾ next to a heading to fold its subsections. Click **Outline** to hide or show the panel, and drag its top edge to make it taller or shorter. LabTeX remembers both.

### Editing

- Syntax highlighting for LaTeX, Markdown/Quarto (including the Python inside Quarto code cells), BibTeX and Python.
- **Autocomplete**:
  - LaTeX commands and environments; typing `\begin{…}` adds the matching `\end{…}`.
  - Citation keys in `\cite{}` from your `.bib` files and the lab bibliography.
  - Labels in `\ref{}`.
  - File names in `\input{}`, `\includegraphics{}` and similar.
  - In Quarto, typing `@` suggests citation keys and cross-reference labels (`@fig-…`, `@tbl-…`, `@eq-…`, `@sec-…`).
- **Wrapping a selection:** select text and type `(`, `[`, `{` or `"` to put it in brackets or quotes. Type `$` to make it math: `x1` becomes `$x1$`, and a second `$` makes `$$x1$$`. In Quarto files, `*` and `` ` `` wrap it too (`*italic*`, `**bold**`, `` `code` ``). With nothing selected, these keys type a single character as usual. One Ctrl/⌘+Z removes the added characters.
- Your browser's spell-check underlines misspelled words.
- Ctrl/⌘+B and Ctrl/⌘+I wrap the selection in bold or italic (`\textbf`/`\textit` in LaTeX, `**`/`*` in Quarto), and Ctrl/⌘+/ comments out the current line. Ctrl/⌘+F searches the current file.

### The Insert ribbon

Above the editor, a row of buttons inserts common elements: LaTeX in `.tex` files and Quarto Markdown in `.qmd` and `.md` files. It appears for people with Editor access.

| Button | Inserts |
|---|---|
| **B** / *I* | Bold or italic (wraps the selected text) |
| **Heading ▾** | Chapter, section, subsection… (`\section{…}` with a `\label`, or `## … {#sec-…}`) |
| **List ▾** | Bulleted, numbered or description list. Selected lines become the items |
| **Figure** | Opens a dialog: pick an image from the project or upload one, write the caption, and set the label, width and (LaTeX) placement |
| **Table** | Opens a dialog: drag over the grid to choose rows and columns, then add a caption and label, choose a header row, alignment and (LaTeX) line style |
| **Equation ▾** | Inline math, numbered or unnumbered equation, aligned equations, cases, matrix, fraction, square root, sum |
| **Cite** / **Ref** | `\cite{}` / `\ref{}` (or `[@]` / `@` in Quarto) and opens the list of citation keys or labels |
| **Footnote** / **Link** | A footnote, or a link (the selected text becomes the link text; a selected URL becomes the link) |
| **Note ▾** (Quarto) | Callout boxes: Note, Tip, Important, Warning, Caution; a note without a title; a collapsed note (HTML); a margin note |
| **Code ▾** | Quarto: a Python cell (runs with ▶ Run Python), a Python cell that makes a figure, a code block that isn't run, inline code. LaTeX: a verbatim block or inline code |
| **⋯** | Quotation, page break, comment, include a file, and more (two columns, PDF-only content, bibliography…) |

After inserting, the first part to fill in is selected. Press **Tab** to jump to the next one, for example from table cell to table cell or from an equation to its label, and **Esc** to stop. The Figure and Table dialogs make a label from the caption (`fig:voltage-profile`, `#tbl-measured-voltages`) and tell you how to refer to it. Some options need a package in the preamble, and LabTeX reminds you when they do: *booktabs* for the professional table style, and *float* for "Exactly here" figure placement. In narrow windows, only the most used buttons keep their names; hover over any button to see what it does.

### Editor appearance: themes and color by meaning

Open **☰ Menu → Editor appearance…** in a project, or *your name → Editor appearance* on the Projects page. Everything here is per person: it's saved with your account, applies to all your projects, and doesn't change what collaborators see or the PDF.

**Themes.** Pick an editor theme for each mode of LabTeX: one for when LabTeX is light, one for when it's dark (the ☀ switch). The theme colors the editor's background, text, selection and line numbers, and the syntax colors; the rest of LabTeX keeps its own colors. Built in: **Dark+** and **Light+** (VS Code's defaults), **GitHub Light/Dark**, **One Dark**, **Dracula**, **Monokai**, **Solarized Light/Dark** and **Nord**. *LabTeX (default)* keeps the standard colors.

**Importing a VS Code theme.** Click **Import a VS Code theme…** and choose either:
- a theme's **`.json`** file (from the theme's GitHub page, or sites such as vscodethemes.com), or
- an extension's **`.vsix`** file (on the VS Code Marketplace, *Download Extension* on the theme's page). LabTeX adds every color theme inside it.

The imported theme is selected right away for its mode (dark themes for dark mode, light for light), and it appears in your list with a color swatch and a **Remove** button. Lab admins can tick **Add for everyone in the lab** to make a theme available to all lab members under *Lab themes*. Only colors are read from theme files; anything else in them is ignored. VS Code and LabTeX split text into slightly different pieces, so a few colors are matched to the closest kind of text: LaTeX commands, math, comments and Python look as in VS Code, and an occasional detail may get a neighboring color.

### Color by meaning

LaTeX and Quarto files are colored by token type: commands, arguments, math and comments. If you'd like the colors to show *what* things are, turn on **Color by meaning** in the same dialog. It's off by default.

- **Environments are colored by family:** math (`equation`, `align`, `$…$`, `\[…\]`), figures and tables, lists, code listings, theorems and proofs. `\begin` and `\end` share the color, so you can see where a block starts and stops.
- **Commands are colored by role:** headings, references and citations, labels, text formatting, file paths (`\includegraphics`, `\input`), and definitions (`\newcommand`, `\usepackage`). Inside math, commands such as `\frac` and `\alpha` are a different shade from the rest of the math.
- **In Quarto:** headings, cross-references (`@fig-…`), citations (`[@key]`), labels (`{#fig-…}`), image paths, `{{< … >}}` shortcodes, `$` math, callout notes (each kind in its own color), Python cells and their `#|` options.
- **Background behind blocks** (a separate switch): a faint tint with a thin bar on the left behind equations, figures and tables, code, and Quarto notes.

The dialog has a live preview for LaTeX and Quarto. With a theme selected, color by meaning takes its colors from the theme, so the two look like one. Names are recognized by pattern: standard environments get their family's color, and your own environments do too when their name says what they are (`myproof`, `keytheorem`). Others get a neutral color.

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

**Links in the PDF work in the preview.** With `hyperref` (and in every Quarto PDF), click a reference to an equation, figure, table or section, a citation, or a table-of-contents entry to jump there; the spot is briefly marked. **↩ Back** in the PDF toolbar (or Alt+←) returns to where you were, even after several jumps. Web links open in a new tab.

### Searching the PDF

Click 🔍 in the PDF toolbar, or press **Ctrl/⌘+F** while the PDF has focus (click it first; in the editor, Ctrl/⌘+F searches the source). Text selected in the PDF is searched right away.

- Every match is highlighted, the current one in orange. The bar shows "3 of 17"; **Enter** / **Shift+Enter** (or ↓ / ↑) go to the next / previous match.
- **Aa** matches case and **ab** whole words.
- **↗ Source** opens the current match in your `.tex` or `.qmd` file, like double-clicking it.
- The search covers all pages and stays open across recompiles and zoom changes. **Esc** or ✕ closes it.

Ligatures (ﬁ, ﬂ) and words hyphenated at the end of a line are found as normal words. Math can't be searched as you typed it (`x^2`), because a PDF stores it as positioned symbols.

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

### Mermaid diagrams

```` ```{mermaid} ```` diagrams (flowcharts, sequence diagrams…) work in both outputs. In the HTML preview the browser draws them; for the PDF, Quarto draws them with a headless Chromium on the server, which the Docker image includes. If Chromium can't start, the compile error says so and quotes the browser's own message (older versions showed only Quarto's bare `AssertionError`). LabTeX starts Chromium through a small launcher with container-friendly options (no `/dev/shm`, no crash reporter, a profile folder in the build's cache), which avoids the usual causes; the browser's messages for each render are kept in the build's `.labtex-cache/chromium.log`. A tall diagram can run past the bottom of a PDF page: give it a height in inches with a first line `%%| fig-height: 5.5` (or `fig-width`), or lay it out sideways with `flowchart LR`.

### Python cells

Python cells can run on your own computer with the LabTeX Python helper (next section). The server itself never runs code. Projects without a helper show code cells as code listings.

### What isn't supported

- Quarto extensions and custom formats (such as journal formats installed with `quarto add`).
- Filters and project scripts (`pre-render`/`post-render`).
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

A cell with `#| eval: false` is shown but never run, by Quarto or by LabTeX. If every cell has it, ▶ Run Python says so; change it to `#| eval: true` (or delete the line) in the cells you want to run.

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

Clicking a notification opens the exact project, comment thread or task. You can also turn on desktop notifications for when LabTeX is in a background tab.

### Email notifications

If the server has email set up (see [Setting up email](#setting-up-email)), LabTeX also sends an email when:

- **a project is shared with you**: who shared it, the project name, your role and what it lets you do, with an **Open the project** button;
- **a task is assigned to you**: the task, its due date and description, with an **Open the task** button.

If you aren't signed in, the buttons take you to the sign-in page first and then straight to the project or task. You never get an email about something you did yourself. To choose which emails you get, click your name → **Email notifications**. Both kinds are on until you turn them off. Everything also appears under 🔔 as before.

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

## Syncing with GitHub

A project can be linked to a GitHub repository (or one folder of it). **⟳ Sync** then brings in what changed on GitHub and sends what changed in LabTeX, so you can also work on the files on your own computer, or keep the paper next to its code.

### 1. Connect your GitHub account (once)

Click your name → **GitHub**, and paste a *fine-grained personal access token*. To create one:

1. On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token** ([direct link](https://github.com/settings/personal-access-tokens/new)).
2. Name it "LabTeX" and pick an expiration date.
3. **Repository access:** *Only select repositories*, and choose the ones you'll sync. For repositories of a lab organization, choose the organization as the *Resource owner* (the organization may need to approve the token).
4. **Permissions → Repository permissions → Contents:** *Read and write*.
5. Generate the token, copy it (it starts with `github_pat_`) and paste it into LabTeX.

LabTeX checks the token with GitHub, stores it encrypted, and never shows it again. Each person uses their own token, and syncs are committed under their own GitHub account (with GitHub's private no-reply email address, so no email is made public). When a token expires, paste a new one in the same place.

### 2. Link a project

In the project, **☰ Menu → GitHub sync…** (project admins and owners):

- **Repository:** `owner/name`, or paste its GitHub address.
- **Branch:** leave empty for the repository's default branch.
- **Folder in the repository (optional):** sync the project with one folder only, such as `paper/` in a code repository. The rest of the repository is never changed.

The repository can be empty (the first sync uploads the project), or already have files. To start from an existing repository, create an empty project and link it. A project made from a template also works: on the first sync, files that exist on only one side are kept on both, and a file that differs on the two sides (say, both have a `main.tex`) is shown to you to choose.

### 3. Sync

Once linked, **⟳ Sync** appears in the project's top bar for everyone with Editor access who has connected GitHub. Type an optional commit message and click **Sync now**. LabTeX then:

1. fetches the branch from GitHub;
2. commits LabTeX's changes since the last sync. People who edited since then are credited as co-authors when they've connected GitHub;
3. merges with what changed on GitHub, line by line, like git: changes to different parts of a file are combined automatically;
4. pushes the result and updates the project. People with the file open see the changes appear live, and anything typed during the sync is kept.

A version-history snapshot ("Before GitHub sync") is saved before anything in the project changes, so a sync can be undone from 🕘 History. The result lists the files that were added, updated or removed.

**Conflicts.** When the same lines changed in LabTeX and on GitHub, nothing is pushed or changed yet. LabTeX shows each such file with the conflicting parts (LabTeX's in blue, GitHub's in green), and you choose **Keep LabTeX's**, **Keep GitHub's**, or **Edit the merge…** to write the combined text yourself. *For all* applies one choice to every file. **Finish sync** completes the sync with your choices.

**Good to know**
- Only files in the project are synced. The PDF, logs and Python results aren't files of the project, so they never go to GitHub.
- Symbolic links and submodules in the repository are left alone and aren't brought into LabTeX. Files over the upload limit stay on GitHub only, and the result says so.
- Files that come from GitHub count as "written by someone else" for the Python helper, so it asks before running new or changed code from them.
- A protected branch can't be pushed to directly. Link the project to another branch and merge it with a pull request on GitHub.
- GitHub rejects files over 100 MB.
- Syncing happens when someone clicks Sync; there's no automatic sync.
- **Unlink** (in GitHub sync…) stops syncing. It doesn't delete anything, here or on GitHub.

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
- **Email:** the Team page shows whether email notifications are on and which address they're sent from. **Send me a test email** checks the setup and explains what's wrong if sending fails.
- Lab admins can open every project.

---

## Keyboard shortcuts

| Shortcut | Does |
|---|---|
| Ctrl/⌘+S or Ctrl/⌘+Enter | Compile |
| Ctrl/⌘+Shift+F | Search all files in the project |
| Ctrl/⌘+F | Search the current file (in the editor) or the PDF (when the PDF has focus) |
| Ctrl/⌘+B / Ctrl/⌘+I | Bold / italic |
| Tab / Shift+Tab | After an insert from the ribbon: next / previous part to fill in |
| Ctrl/⌘+/ | Comment or uncomment the line |
| Ctrl/⌘+Alt+M | Comment on the selected text |
| Ctrl/⌘+Z | Undo |
| Double-click in the PDF | Jump to the source line |
| Alt+← (in the PDF) | Back to where you were before following a link |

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

### Setting up email

LabTeX can email people when a project is shared with them or a task is assigned to them. It sends through an existing email account; a Gmail account works well for a lab, since a personal Gmail account can send up to 500 emails a day.

1. **Create an app password for the Gmail account.** Sign in to the account (e.g. psu.powerlab@gmail.com) and turn on **2-Step Verification** at [myaccount.google.com/security](https://myaccount.google.com/security). Then open [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords), enter a name such as "LabTeX", and click **Create**. Google shows a 16-letter password. Copy it; it's shown only once. Gmail doesn't accept the account's normal password from programs, only app passwords.
2. **Put it in a `.env` file** next to `docker-compose.yml`:
   ```bash
   cp .env.example .env
   chmod 600 .env        # only you can read it
   nano .env             # set SMTP_USER, SMTP_PASS (the app password) and PUBLIC_URL
   ```
   `PUBLIC_URL` is the address people use to open LabTeX, such as `https://latex.yourlab.org`. The buttons in emails link there. The password stays in `.env` only: it isn't in `docker-compose.yml`, isn't copied into the Docker image, and is never shown in LabTeX.
3. **Restart LabTeX:** `docker compose up -d`. The log (`docker compose logs labtex`) says "Email notifications on: sending as …".
4. **Test it:** open the Team page and click **Send me a test email**. If it fails, LabTeX says why, for example that Gmail needs an app password or that the server can't reach Gmail.

To use another mail server, such as a university mail relay, set `SMTP_HOST` and `SMTP_PORT` as well. To turn email off, empty `SMTP_USER` and `SMTP_PASS` and restart. If the mail server is down, LabTeX retries each email a few times over several minutes. Sharing and tasks never wait for email.

### Running without Docker

```bash
sudo apt install texlive-full latexmk nodejs npm                 # Node 20+ required
sudo apt install pandoc poppler-utils ghostscript librsvg2-bin git   # conversion, figures (pandoc 3+), GitHub sync (git 2.38+)
# Install Quarto (https://quarto.org/docs/download/) to compile .qmd projects,
# and chromium for Mermaid diagrams in Quarto PDFs (sudo apt install chromium)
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
| `QUARTO_CHROMIUM` | found automatically | Chrome/Chromium program Quarto uses to draw Mermaid diagrams in PDFs (the Docker image installs Chromium; build with `--build-arg WITH_CHROMIUM=false` to leave it out) |
| `QUARTO_TIMEOUT_SECONDS` | `180` | Stop Quarto renders that run longer than this |
| `CONVERT_TIMEOUT_SECONDS` | `120` | Stop conversions that run longer than this |
| `SMTP_USER` / `SMTP_PASS` | *(none)* | Email account and (app) password for notification emails. Empty = no emails. Best kept in `.env` |
| `SMTP_HOST` / `SMTP_PORT` | Gmail: `smtp.gmail.com` / `465` | Mail server, for accounts other than Gmail (port `587` uses STARTTLS) |
| `SMTP_SECURE` | `true` for port 465 | Force TLS on (`true`) or STARTTLS (`false`) |
| `MAIL_FROM` / `MAIL_FROM_NAME` | `SMTP_USER` / `LabTeX` | Sender address and name |
| `LABTEX_SECRET` | *(generated)* | Key that encrypts saved GitHub tokens. Without it, LabTeX creates `secret.key` in the data folder. If it changes, people must add their tokens again |
| `PUBLIC_URL` | *(none)* | The address people use to open LabTeX; used for links in emails |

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
- **GitHub:** tokens are encrypted with AES-256-GCM, sent to GitHub only in an HTTP header (never in a URL or on a command line), and used only for the person's own syncs. Repositories are handled as git objects in a bare mirror (`DATA_DIR/git/`), never checked out as files, so symlinks, hooks or huge files in a repository can't touch the server.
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
  - `notify.js`, `mail.js`: in-app notifications and notification emails.
  - `gitsync.js`: GitHub sync (tokens, bare mirrors, three-way merges with git plumbing).
  - `collab.js`: Yjs WebSocket server.
  - `compile.js`: latexmk, queues, log parser.
  - `diagnose.js`: plain-language error explanations.
  - `quarto.js`: Quarto rendering and safety checks.
  - `qsync.js`: SyncTeX for Quarto.
  - `python.js`: Python helper API.
  - `convert/`: pandoc conversion with Lua filters.
  - `db.js`, `auth.js`, `templates.js`.
- `client/`: the single-page app (CodeMirror 6, y-codemirror, pdf.js), bundled by esbuild into `public/app.js`. `ribbon.js` is the Insert ribbon, `outline.js` the document outline, `semantic.js` color by meaning, `themes.js` editor themes, `pdfsearch.js` PDF search and `search.js` the project search. `server/vscode-theme.js` imports VS Code themes.
- `helper/labtex_helper.py`: the Python helper (standard library only).

To add built-in templates, edit `server/templates.js`. Usually it's easier to make a project and tick **☰ Menu → Project settings → Lab template**.
