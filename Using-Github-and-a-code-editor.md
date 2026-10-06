_Note: This tutorial builds on [Markdown basics](https://github.com/CTS-Guelph/markdown_practice/wiki/Markdown-basics). Complete that tutorial first. And keep the [Markdown Cheatsheet](https://www.markdownguide.org/cheat-sheet/) handy._

### Skill Level: Beginner to Intermediate

## Goals

This tutorial introduces you to how to use a code editor to interact with a code repository. By the end of this tutorial you will be able to:

* **clone** a repository to your own computer
* **upload** files (including images) to a repository
* **edit** a Markdown file in a code editor, catch errors, and preview your work
* **commit** your changes with clear messages, and compare versions
* **merge** your work into the repository through a reviewed pull request

You'll use all of these to complete the **Markdown Article Preparation and Publication** assignment, and you'll use them again when we produce the journal.

**An important note: The GitHub repo is public**. Anything you push, including images, is visible to anyone. Consider using pseudonyms (this will support double-blind peer review) and only posting images you have rights to.

## Contents

1. [Check GitHub setup and choose your path](#1-check-github-setup-and-choose-your-path)
2. [Set up VS Code and Git](#2-set-up-vs-code-and-git)
3. [Make a local folder and clone the repository](#3-make-a-local-folder-and-clone-the-repository)
4. [Create an issue and a branch](#4-create-an-issue-and-a-branch)
5. [Create your Markdown file](#5-create-your-markdown-file)
6. [Preview your page](#6-preview-your-page)
7. [Catch errors with the Problems view](#7-catch-errors-with-the-problems-view)
8. [Compare versions, stage and commit](#8-compare-versions-stage-and-commit)
9. [Push, open a pull request, and get it reviewed](#9-push-open-a-pull-request-and-get-it-reviewed)
10. [Keep working to enhance your file](#10-keep-working-to-enhance-your-file)
11. [Stay in sync as classmates add their work](#11-stay-in-sync-as-classmates-add-their-work)
12. [Finish and submit](#12-finish-and-submit)
13. [No VS Code? Using the web editor (github.dev)](#13-no-vs-code-using-the-web-editor-githubdev)
14. [Optional: Preview your page in Pelican (stretch goals)](#14-optional-preview-your-page-in-pelican-stretch-goals)
15. [Troubleshooting](#15-troubleshooting)

---

## 1. Check GitHub setup and choose your path

### 1a. Ensure you are set up in GitHub

Do this on the **GitHub** website.

* Go to [GitHub](https://github.com). Sign in.
* Make sure you've accepted the invitation to the **CTS-Guelph** organization (check your email or [github.com/orgs/CTS-Guelph](https://github.com/CTS-Guelph)). If you haven't done your homework and put your Github account in the shared [CTS4000_Accounts_and_Roles](https://uoguelphca-my.sharepoint.com/:x:/r/personal/sbrown_uoguelph_ca/Documents/CTS4000%20Onedrive/CTS4000_Digital_Publishing_Shared_Folder/CTS4000_Accounts_and_Roles.xlsx?d=w4c0033d8f2d04d439dfe3f98c51d4113&csf=1&web=1&e=3GA7IX) spreadsheet, you won't have an invitation. Without it, you can't do your assignment.

### 1b. Choose your path

The VSCode path is strongly recommended but not everyone may be able to follow it if their devices cannot support it.

| If you have... | Use | Sections |
|---|---|---|
| A Mac, Windows or Linux laptop | **VS Code** (preferred) | Work through 1–12 in order. Section 14 is optional, for if you tackle any stretch goals. |
| An iPad, Chromebook, or a computer where you can't install software | **github.dev**, the browser version of VS Code | 1, 4a–4b, then 13 (it replaces 2–3 and 4c, and changes how you commit and push). Use 5–12 for everything else. |
| Nothing else works | The GitHub website built-in editor (the ✏️ pencil icon) | See the end of 13 |

### 1c. How the steps fit together

| Stage | What you do | Where | Sections |
|---|---|---|---|
| **A. Set up** (once) | Check your GitHub access; install VS Code and Git; clone the repository | GitHub, then VS Code | 1–3 |
| **B. Start your assignment** | Create an issue and a branch; switch to your branch | GitHub, then VS Code | 4 |
| **C. First version** (started in class) | Create your file and metadata; preview; check for errors; commit; push; open a pull request; get a classmate's approval; merge | VS Code, then GitHub | 5–9 |
| **D. Enhance** | Add images, optional emojis and keywords, comments documenting your work, and any stretch goals. Commit as you go. | VS Code | 10 (repeating 6–8) |
| **E. Stay in sync** | Bring down changes before each work session; understand what classmates' work does to the repository | VS Code (and GitHub) | 11 |
| **F. Finish and submit** | Final pull request, approval and merge; submit in CourseLink | VS Code, GitHub, CourseLink | 12 |
| **Optional** | Build the journal locally to show stretch goals working | VS Code (terminal) | 14 |

**Some important definitions and distinctions before you start:**

* A **code repository** is a system for code storage. Online repositories such as GitHub support versioning of files and collaboration.
* A repository has a **main branch** which is the primary, stable code that has been approved. The best practice is to do your work in **other branches** to make changes or fixes to existing files, create or edit content, or develop new features and then **merge** your work into the main branch, ideally after having it reviewed by someone else.
* A **code editor** is software to help manage writing code, like a word processor. A code editor will typically create a local version of the code on your own computer.
* A **commit** is a saved snapshot of your file, with a message saying what changed. It's stored locally on *your* computer.
* A **push** sends your commits up to GitHub where they are saved on the cloud and can be **merged** into the main codebase.

You can commit many times before you push. When you push, *all* your commits go up in order, each with its own message and timestamp. That's how your repository shows the process of your work, and that process is a portion of your grade for the assignment.

---

## 2. Set up VS Code and Git

Do this in the **VS Code** program on your computer.

### 2a. Check that VS Code is installed

* Open **Visual Studio Code**. If you don't have it, download it from [code.visualstudio.com](https://code.visualstudio.com/) and install it.
* If you already have VS Code, check your version: **Code → About Visual Studio Code** (Mac) or **Help → About** (Windows). The current version of VS Code can be checked [here](https://code.visualstudio.com/updates). Make sure you're close or up-to-date.

### 2b. Check that Git is installed

VS Code uses a program called **Git** to talk to GitHub.

* In VS Code, open the terminal: **View → Terminal** (or <kbd>Ctrl</kbd>+<kbd>`</kbd>).
* Type this and press Enter:

```
git --version
```

* If you see a version number (e.g. `git version 2.4x.x`), you're set.
* **Mac:** if you're prompted to install "command line developer tools", click **Install**, wait, then run the command again.
* **Windows:** if you see "not recognized", install [Git for Windows](https://git-scm.com/download/win) (the default options are fine), then **quit and reopen VS Code**.

### 2c. Tell Git who you are (once per computer)

In the same terminal, run these two lines with your own name and email. Use **the email** (not the user name) that you use for GitHub, or your GitHub "noreply" address (GitHub → Settings → Emails) if you'd rather keep your email private.

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 2d. Sign in to GitHub from VS Code

* Click the **Accounts** icon (the person silhouette) at the bottom of the left-hand bar.
* Choose **Sign in with GitHub…** and follow the browser prompts.
* Make sure you've accepted the invitation to the **CTS-Guelph** organization (see 1a). Without it, you can't push.

### 2e. Install two helpful extensions

Click the **Extensions** icon in the left-hand bar (four squares), search for each, and click **Install**:

* **markdownlint** (by David Anson): flags Markdown errors in the Problems view (section 7).
* **Markdown Footnotes** (by Matt Bierner): makes footnotes display in VS Code's preview. VS Code's built-in preview doesn't show them otherwise.

Then turn on VS Code's Markdown checking, which catches broken image paths and links:

* Open Settings (**Code → Preferences → Settings** on Mac, **File → Preferences → Settings** on Windows).
* Search for `markdown validate` and tick **Markdown › Validate: Enabled**.

---

## 3. Make a local folder and clone the repository

**Cloning** makes a full copy of a GitHub repository on your computer, linked to the original so you can send changes back.

### 3a. Make a folder for your course work

Do this in **Finder** (Mac) or **File Explorer** (Windows).

* Make a folder somewhere easy to find, e.g. `Documents/CTS4000-MyMarkdownPractice`.
* **Avoid** cloud-synced folders such as OneDrive, iCloud Drive or Dropbox. Syncing can corrupt Git's hidden files. You back up your work by pushing it to GitHub. You can do this on an interim basis as you work, saving to your individual branch on GitHub and then merge at the end.

### 3b. Clone `markdown_practice`

Do this in **VS Code**.

* Open the **Command Palette**: <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (Mac) or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (Windows).
* Type `Git: Clone` and choose it, then **Clone from GitHub**.
* Type `CTS-Guelph/markdown_practice` and select it.
* When asked for a location, choose the local folder you made in 3a. VS Code creates a `markdown_practice` folder inside it.
* Click **Open** when prompted. If VS Code asks whether you trust the authors, click **Yes**.

You should now see the repository's files appear (sometimes after a short delay) in the **Explorer** panel on the left, including the `sandbox` and `submissions` folders.

---

## 4. Create an issue and a branch

### 4a. Create an issue in Github

Do this on the **GitHub** website.

An **issue** is a to-do item that tracks a piece of work.

* Go to [github.com/CTS-Guelph/markdown_practice](https://github.com/CTS-Guelph/markdown_practice) and click the **Issues** tab, then **New issue**.
* **Title:** e.g. `Markdown assignment: Yourname – Short Title`
* **Description:** one or two sentences on the piece of work you're preparing.
  * Keep it simple to begin with.
  * Later, you can get fancy here if you want and include in your issue a list of the things you want to do for your assignment (for instance, by modifying the assignment instructions to reflect what you're planning to do with your work).
  * Hint for formatting: GitHub issues use Markdown! (as well as the editor menu)
* In the right-hand sidebar, under **Assignees**, click **Assign yourself**.
* Click **Create** (or **Submit new issue**). Note the issue's number, as assigned by GitHub, e.g. **#12**.

### 4b. Create a branch from the issue

Continue on the **GitHub** website.

A **branch** is your own working line of the repository, so your changes don't affect anyone else's until they are reviewed and merged.

* In your issue's right-hand sidebar, under **Development**, click **Create a branch**.
* Keep the suggested name (it starts with the issue number, e.g. `12-markdown-assignment-yourname-short-title`) and click **Create branch**.

You can ignore the instructions from the GitHub interface on how to check out your branch, or run the commands from the Terminal window or the command line (and skip step 4c.) if you're comfortable with doing so.

### 4c. Switch to your branch in VS Code

Switch to **VS Code**.

* In VS Code, open the **Source Control** view (the branching icon in the left-hand bar, or <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>).
* Click the third-down **⋯** menu (next to the repository menu) at the top of the panel and choose **Fetch**, so VS Code learns about your new branch.
* Click **Checkout to** in the same menu and look for your branch, searching on the number if you do not see it in the dropdown list. *Or* click the **branch name** in the bottom-left corner of the VS Code window (it probably says `main`) and select your branch, searching on the number if you do not see it in the dropdown list.

The bottom-left corner should now show your branch name. **Check it every time you start work.** If it says `main`, you're on the wrong branch.

---

## 5. Create your Markdown file

Continue in **VS Code**.

### 5a. Create a new markdown file

* In the **Explorer** (page icons on top left; exposes the file menu), right-click the `submissions` folder → **New File**.
* Name it `lastname-short-title.md`: lower case, hyphens, **no spaces**, ending in `.md`.

### 5b. Create your metadata

* Start with your metadata, wrapped in lines of three hyphens, then a blank line. For example:

```
---
Title: Signal and Noise
Authors: Jordan Doe
Date: 2026-10-05
Citation: Doe, Jordan. "Signal and Noise." CTRL+ALT+DH, 2026.
Tags: sound, archives, remix
Abstract: A short essay on ...
Bio: Jordan is a fourth-year CTS student who ...
Status: hidden
---

# Listening to the Archive
```

* Dates use the format `YYYY-MM-DD`. This was different in the sample file in the Markdown workshop, so fix it if it's the other way around.
* If you copied a Template line from the Markdown workshop, remove it now.
* Don't include an `Issue:` line (like published journal articles do).
* The journal displays your **Title** as the page's main heading, so you would start your own headings at `##` if you were formatting for the journal.
  * Note: But preview in VSCode will not show the metadata Title as a heading, so you can use the top heading `#` for it if you would like to see it in your preview. Do it as you wish: you won't be marked down either way. (If you use `#`, markdownlint will show an MD025 warning in the Problems view. You can ignore that warning.)
* If a value contains a colon followed by a space (e.g. a citation with "Title: Subtitle"), put the whole value, i.e. the whole title, in quotation marks.
* For more on **Tags**, and the optional **Keywords** line, see 10c.

### 5c. Add some content and save

* Add a bit more content for your submission to your markdown file: for example, some of your plain text and a few headings.
* Save by using the menu or with <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>S</kbd>.

**Your first commit should be an early version.**

For example: your draft metadata, plain text, and a few headings. Don't wait until it's finished. In other words: put in some of your submission here and do a bit of work, but **commit sooner rather than later.** The next four sections take you through previewing, checking, committing and pushing that early version.

---

## 6. Preview your page

Continue in **VS Code**.

* **Preview beside your file:** use the dropdown menu at the top right of your file view, or click the preview icon (a page with a magnifying glass) at the top right of the editor, to open a second panel on the right showing the "Markdown Preview". Or use <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>K</kbd>, then <kbd>V</kbd>.
* **Preview in its own tab:** <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>.

The preview updates as you type. Footnotes appear at the bottom once the **Markdown Footnotes** extension (2e) is installed.

**What the preview won't show:**

* **Embedded media** (iframes, video players, TimelineJS) and inline `style="…"` styling may not appear, either in VS Code or on GitHub. GitHub removes them from what it displays for security, but your code stays in your file. To see them working, use a Pelican build (section 14).
* Your metadata won't look like the journal page. It's displayed differently once the journal is built.

**Footnote syntax check:** footnotes need a marker in the text with the note content on its own line, starting at the left margin, with a colon after the closing bracket:

```
As one historian of recorded sound argues, ...[^1]

[^1]: Firstname Lastname, *Title of Book* (City: Publisher, Year), 42.
```

---

## 7. Catch errors with the Problems view

Continue in **VS Code**.

VS Code checks your Markdown as you type.

* Errors and warnings are underlined with a **squiggly line**. Hover over one to see what's wrong.
* Open the full list with **View → Problems** (<kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>). The bottom-left of the window also shows a count of errors and warnings. Click it to open the list.
* Click any problem to jump to that line.
* Many markdownlint problems have an automatic fix: click the 💡 lightbulb, or press <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>.</kbd>.
* **Not every problem needs fixing.** A few warnings appear even when your Markdown is correct (see below).

**Common ones you'll see:**

| Code | What it means | Fix |
|---|---|---|
| MD001 | Heading levels skip (e.g. `##` then `####`) | Go down one level at a time |
| MD009 | Spaces at the end of a line | Delete them |
| MD022 | No blank line above or below a heading | Add blank lines |
| MD023 | Heading doesn't start at the beginning of the line | Remove the leading space before `#` |
| MD025 | More than one top-level `#` heading | Use `##` (the Title is your top heading). If it's only flagging the single `#` heading for your title, it's **safe to ignore** (see 5b). |
| MD034 | A bare URL | Turn it into a link: `[descriptive text](https://…)` |
| MD045 | An image with no alt text | Add a description in the `[ ]` |
| *link.no-such-file* | The image or file path doesn't exist | Check the path, spelling and capitals |
| MD041 | First line in a file should be a top-level heading | **Safe to ignore.** Your metadata comes first, as it should. (It disappears if your metadata is wrapped in `---` lines, as in 5b.) |
| *link.no-such-reference* | No link definition found: `'^1'` | **Safe to ignore.** VS Code's built-in checker doesn't recognize footnotes. Your footnote is fine if it has a matching `[^1]:` line. |

The repository includes a settings file (`.markdownlint.json`) that switches off warnings that don't matter for this assignment, such as line length and inline HTML.

**What to aim for:**

* Fix the problems that point to real mistakes: broken images or links, heading problems, missing alt text, stray spaces.
* Some warnings can't be fixed, or don't need to be, because your Markdown is correct. You **don't** need a clear Problems view. These are fine to leave:
  * **MD041** (first line should be a heading): caused by your metadata coming first.
  * **No link definition found: '^1'** (*link.no-such-reference*): caused by footnotes, which VS Code's built-in checker doesn't understand.
  * **MD025** (more than one top-level heading), if it's only flagging a single `#` heading for your title.
* If you're unsure whether a warning matters, check your preview (section 6). If the page looks as you'd expect it to there and on GitHub, it's fine.

---

## 8. Compare versions, stage and commit

Continue in **VS Code**.

### 8a. See what you've changed

* Open the **Source Control** view (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>G</kbd>). Changed files are listed under **Changes**.
* **Click a file** to see a side-by-side comparison: your last commit on the left, your current version on the right. Removed lines are red; added lines are green. (For a brand-new file, everything is green.)
* To compare with **older** versions, open the **Timeline** panel at the bottom of the Explorer while your file is open. Click any commit to compare it with the current version.

### 8b. Stage

**Staging** chooses which changes go into the next commit.

* Hover over each file under **Changes** and click **+**. Stage your `.md` file **and any new images**.
* Staged files move to **Staged Changes**.
* Only stage **your own** files. If a file you didn't mean to change appears under **Changes**, right-click it → **Discard Changes**.

### 8c. Write a commit message and commit

* In the message box at the top of the Source Control panel, describe what you did. Be specific:
  * ✅ `Add Chicago footnotes for sections 2 and 3`
  * ✅ `Convert figure 1 to web format, add alt text and caption`
  * Do not be vague, e.g.: ❌ `update` · ❌ `changes` · ❌ `stuff`
* Click **✓ Commit**. Use plain **Commit**, not *Commit & Push*, if you want to keep working before pushing.

### 8d. Commit often

Commit whenever you finish a meaningful step. For example:

1. Paste in your original text and add draft metadata → commit, then **push and open a pull request** (section 9). This is your required early version.
2. Add headings and structure → commit
3. Add emphasis, lists, a table or a blockquote → commit
4. Add images with alt text and captions → commit
5. Add links and Chicago footnotes → commit
6. Revise, proofread, add comments, finalize metadata → commit, push, open your final pull request

**A finished page uploaded in one commit, followed by a minimal change such as a typo fix, does not meet the assignment's requirements.** Your commits should show your page developing over time.

---

## 9. Push, open a pull request, and get it reviewed

### 9a. Push

Continue in **VS Code**.

* In the Source Control panel, click **Sync Changes**. The number beside it shows how many commits are waiting to go up.
* When asked whether to pull and push, click **OK**.

### 9b. Open a pull request

Switch to the **GitHub** website.

A **pull request** (PR) asks for your branch's changes to be merged into `main`.

* Go to the repository on github.com. A yellow banner should say your branch had recent pushes. Click **Compare & pull request**. (Or use the **Pull requests** tab → **New pull request**, with **base: main** and **compare:** your branch.)
* **Title:** e.g. `Yourname – Short Title: early version`
* **Description:** write `Part of #12` (your issue number) for your first PR. For your final PR, write `Closes #12`, which closes the issue automatically when the PR is merged.
* Under **Reviewers** (right-hand sidebar), choose a classmate (or the instructor, if you've arranged that).
* Click **Create pull request**.

### 9c. Review a classmate's pull request

Continue on the **GitHub** website.

`main` is protected: every pull request needs **one approval** before it can be merged.

* Open the classmate's PR and click the **Files changed** tab. Check that only their own file(s) changed.
* Click **Review changes** → check that the changes make sense, and if so choose **Approve** (add a friendly comment if you like) → **Submit review**. If the changes don't make sense check in with your classmate or the instructor.
* Click **Merge pull request** → **Confirm merge**. (Either of you can do this once it's approved.)
* **Don't** click "Delete branch" afterwards. Your classmate will keep working on it.

**Next:** once your own first pull request has been approved and merged, go back to **VS Code** and continue with section 10.

---

## 10. Keep working to enhance your file

Do this in **VS Code** unless a step says otherwise.

Keep working **on the same branch** (check the bottom-left corner). Before each work session, click **Sync Changes** (see section 11). As you add each enhancement, **preview** (section 6), **check for errors** (section 7) and **commit** (section 8). Push whenever you like; pushing backs up your work.

### 10a. Images (at least one required)

#### Ensure your image shows up

Your page only has access to files that are **inside the repository**. An image saved on your Desktop or in your Downloads folder exists only on your computer. GitHub (and everyone else) can't see it. So you need to:

1. prepare the image for the web,
2. put it in the repository, and
3. refer to it with a **relative path** (its location relative to your `.md` file) in the repository file structure.

#### Prepare the image

Do this in your **web browser** (or any image editor).

* **Format:** WebP for photos and screenshots; SVG for line drawings, logos and diagrams you made as vectors.
* **Size:** full-width figures and screenshots about **1200 px wide** (no more than 1300 px); smaller, square or portrait images **600–1000 px** on the longest side. Aim for **under 300 KB** per file, and never more than 1 MB.
* **Easy tool:** [Squoosh](https://squoosh.app/) runs in any browser (including on an iPad). Drop your image in, choose **WebP** in the right-hand panel, use **Resize** to set the width, then download.
* **Name:** start the file name with your name (e.g. your last name), using lower case and hyphens, e.g. `yourname-fig1.webp`. Many students share one images folder, so this avoids accidentally overwriting someone else's file. File names on GitHub are **case-sensitive**: `Yourname-Fig1.WEBP` and `yourname-fig1.webp` are different files.

#### Put it in the repository

* **VS Code:** drag your image file from Finder or File Explorer into the `submissions/images` folder in VS Code's Explorer panel (or copy it there in Finder/File Explorer).
* **GitHub website (any device):** go to the repository on github.com, **switch to your branch first** using the branch dropdown, open `submissions/images`, then choose **Add file → Upload files**. Commit it to *your branch*. Then, back in **VS Code**, **Sync** (see section 11) to bring it down to your computer.

Your image will be committed and pushed along with your Markdown file. **Remember to stage the image too** when you commit (section 8b).

#### Refer to it in your file

Your file is in `submissions/` and your image is in `submissions/images/`, so the path is:

```
![Waveform of a 1970s field recording, showing a burst of static](images/yourname-fig1.webp)
*Figure 1. Waveform of the recording, generated by the author.*
```

* The text in square brackets is the **alt text**: describe what the image shows, to ensure that your document is accessible for the visually impaired.
* The italic line directly below is the **caption**. Credit the source, and link to it, if it isn't your own.
* Tip: in VS Code, hold <kbd>Shift</kbd> while dragging an image from the Explorer into your file, and VS Code writes the path for you.

**Avoid** dragging an image into a GitHub issue or comment box to get a link. That link points outside the repository, so the image won't travel with your page into the journal.

### 10b. Emojis (optional)

Emojis are **optional**: use them only if they suit your piece.

* **Type or paste the emoji character itself** 🎉. It works in VS Code, on GitHub and in the journal.
  * Mac: <kbd>Ctrl</kbd>+<kbd>Cmd</kbd>+<kbd>Space</kbd> opens the emoji picker.
  * Windows: <kbd>Win</kbd>+<kbd>.</kbd> (period) opens the emoji picker.
  * iPad: use the emoji keyboard.
* **Avoid shortcodes** such as `:tada:`. GitHub turns them into emojis, but VS Code's preview and the journal show them as plain text.
* **Accessibility:** screen readers read each emoji aloud by its name (e.g. "party popper"). Use them sparingly, and don't use an emoji in place of words that carry meaning.

### 10c. Tags (required) and keywords

These go in your **metadata** at the top of your file.

**Tags (required).** You already have a `Tags:` line. In the journal, your tags are listed under **Tags** at the bottom of your article. Each tag is a link to a page listing every article with that tag, and all the tags are gathered on the journal's [Browse](https://cts-guelph.github.io/ctrl-alt-dh/tags.html) page. In other words, tags are for **navigation**: they connect your piece to others across all issues of the journal.

* Use 3–7 tags, separated by commas, with no comma after the last one.
* **Reuse existing tags** where they fit: check the Browse page first. A new tag that differs from an existing one only by a space, hyphen or spelling (`research creation` vs `research-creation`) splits the journal's content in two.
* Use lower case, and include both the **form** of your work (e.g. essay, game, podcast, infographic) and its **topics**.

**Keywords (optional).** You may also add a `Keywords:` line, as in scholarly journal articles: a few terms that describe what *your* piece is about, chosen by you as author. One past article uses both:

```
Tags: bike, bicycles, game, digital storytelling, sustainability, research-creation, choose-your-own-adventure
Keywords: Bike, Sustainability, Storytelling, Creative
```

At present, the journal's design **doesn't display or use keywords anywhere**: they stay in the file's metadata but don't appear on the published page. (Search engines also largely ignore keywords supplied by websites.) Include them if you'd like the practice. The class may decide how the journal should use them this year.

| | Tags | Keywords |
|---|---|---|
| Required? | Yes | No (optional) |
| Purpose | Navigation across the whole journal | Describing this piece's content |
| Vocabulary | Shared: reuse existing tags | Your own choice |
| Shown in the journal? | Yes, as links, plus the Browse page | Not currently |

### 10d. Document your work with comments (required)

**HTML comments** don't appear on the published page, but they're visible in your file's source code (on GitHub, click **Code** or **Raw**). Use them to show how your page meets the assignment's requirements, and what you corrected, extended or revised.

```
<!-- METADATA: all required fields plus Status: hidden; no Issue field. -->

![Waveform of a 1970s field recording, showing a burst of static](images/yourname-fig1.webp)
*Figure 1. Waveform of the recording, generated by the author.*
<!-- IMAGE: converted from PNG and resized; alt text; caption credits source. -->

<!-- REVISION: added this section to connect my project to this year's theme. -->
```

* Put comments **after** the metadata block, never inside it.
* Don't put comments inside a code block. They'll show up as visible text.
* Every `<!--` needs a closing `-->`. If one is missing, everything after it disappears from the page.
* If you used AI assistance, document it in a comment too, as the course AI policy requires.

### 10e. Stretch goals (optional)

Stretch goals use **HTML inside your Markdown file**. There's no step-by-step recipe here: explore the documentation below, look at how past issues of the journal did it, and experiment.

* **HTML in Markdown:** the Markdown Guide's section on [HTML](https://www.markdownguide.org/basic-syntax/#html).
* **Embedded video:** YouTube's help page on [embedding videos](https://support.google.com/youtube/answer/171780) gives you an `<iframe>` code to paste.
* **Timelines:** [TimelineJS](https://timeline.knightlab.com/) gives you an embed code once your timeline is published.
* **Inline styling:** MDN's guide to the [`style` attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/style).
* **The journal's ready-made styles:** add `class="youtube-frame"` (videos), `class="responsive-frame"` or `class="square-frame"` (games, Twine stories and other embeds) to an `<iframe>`. See past examples in the journal repository, e.g. a [YouTube embed](https://github.com/CTS-Guelph/ctrl-alt-dh/blob/main/content/posts/issue1-7.md?plain=1) and a [Twine game](https://github.com/CTS-Guelph/ctrl-alt-dh/blob/main/content/posts/issue2-9.md?plain=1).
* **Accessibility:** give every `<iframe>` a `title="…"` describing what it contains.

Remember that **GitHub and VS Code won't display most embeds**. To show your stretch goal working, build the journal locally (section 14) and include a screenshot in your CourseLink submission. Document what you did in a comment (10d), and consider making it a separate commit.

---

## 11. Stay in sync as classmates add their work

Do this in **VS Code** unless a step says otherwise.

Everyone in the class works in the **same repository**, each on their own branch and in their own file. Here's what that means for you:

* **When a classmate's pull request is merged, `main` changes on GitHub.** New files appear in `submissions/` and `submissions/images/`. Your branch and your computer **don't change automatically**, and that's fine: you don't need anyone else's files to do your work.
* **Before each work session**, check you're on your branch (bottom-left corner), then click **Sync Changes** (or **Source Control → ⋯ → Pull**). This brings down anything new on *your branch*, such as an image you uploaded on the website or your merged first pull request.
* **Your file's history stays yours.** On GitHub, the **History** of your file shows only commits that changed your file. The repository's overall history (the commit count on the main page) includes everyone's work.
* **"This branch is out-of-date with the base branch."** You may see this on your pull request on **GitHub** once classmates' work has been merged. It isn't an error. You can still merge. If you like, click **Update branch** to bring their files into your branch, then **Sync Changes** in VS Code to bring them down to your computer.
* **Don't edit other people's files**, or shared files such as the samples or the README. If you change one by accident, discard that change before you commit (8b). When you open a pull request, the **Files changed** tab should list only your own file(s).
* **Merge conflicts** happen only when two people change the same lines of the same file. If everyone sticks to their own files (and uniquely named images), you shouldn't see one. If you do, see Troubleshooting.

---

## 12. Finish and submit

* In **VS Code**: when you're finished, commit your last changes and push (section 9a).
* On the **GitHub** website: open a **new pull request** for your final version (section 9b), and get it approved and merged **before the deadline**.
* **Check your history** on the **GitHub** website: open your file and click **History**. This is what your instructor will see.
* **Submit in CourseLink**, at a minimum:
  1. the link to your file **on the main branch** (not a link to your branch, your pull request, or the repository's home page), e.g.
     `https://github.com/CTS-Guelph/markdown_practice/blob/main/submissions/lastname-short-title.md`
  2. links to any **AI chats** associated with the assignment;
  3. **screenshots** of any extended features you incorporated, other than footnotes (e.g. embedded media working in a Pelican build; see section 14).
  
---

## 13. No VS Code? Using the web editor (github.dev)

Do this in your **web browser**.

**github.dev** is VS Code running in your web browser. It works on iPads, Chromebooks and locked-down computers, with nothing to install. It reads and writes directly to GitHub, so there's no cloning (sections 2–3), and **every commit is pushed immediately**.

### 13a. Open issue, branch, and Github.dev

* Do sections **4a and 4b** (issue and branch) on github.com.
* Open the repository in github.dev:
  * on a keyboard, press <kbd>.</kbd> (the period key) while viewing the repository on github.com, **or**
  * change `github.com` to `github.dev` in the address bar: `https://github.dev/CTS-Guelph/markdown_practice`
* Sign in to GitHub if asked.

### 13b. Switch to your branch

* Click the **branch name** in the bottom-left corner and choose your branch. Check it every time.

### 13c. Work as in VS Code

* **Create your file:** right-click `submissions` → **New File** (section 5).
* **Preview:** click the preview icon at the top right of the editor, or <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>+<kbd>K</kbd> then <kbd>V</kbd> (section 6).
* **Problems:** markdownlint should also be installable from the Extensions panel here (section 7). If an extension won't install, check your page in GitHub's preview instead.
* **Compare and commit:** the **Source Control** panel works as in section 8: click a file to compare, **+** to stage, write a message, then **Commit & Push**. There's no separate push step (9a); go straight to opening your pull request on github.com (9b).
* **Images:** on a laptop, drag the image file into the `submissions/images` folder in the Explorer panel. On an **iPad**, upload it on github.com instead (section 10a, **GitHub website** option, on your branch). Then reload github.dev to see it.
* **Staying in sync:** github.dev always shows what's on GitHub, so there's nothing to sync. If you made changes on github.com in another tab, reload github.dev.

**Because each commit goes straight to GitHub, make each one a meaningful step** (see 8d).

### iPad tips

* A keyboard (even a Bluetooth one) makes github.dev much easier.
* Use Safari or Chrome in **desktop mode** if the page looks cramped (in Safari: **aA → Request Desktop Website**).
* Converting images: [Squoosh](https://squoosh.app/) works in Safari. Save the result to **Files**, then upload it on github.com.

### Last resort: the GitHub website editor

On github.com, **switch to your branch**, open your file, and click the ✏️ **pencil** icon to edit. Use the **Preview** tab to check formatting. Click **Commit changes…**, write a specific message, and make sure **Commit directly to your branch** is selected. You won't get the Problems view, so check your page carefully in GitHub's preview.

---

## 14. Optional: Preview your page in Pelican (stretch goals)

Do this in **VS Code** and its **terminal**.

GitHub and VS Code won't display embedded media (video, audio, TimelineJS) or inline styling. To see your stretch-goal HTML working, build the journal site on your own computer with **Pelican**, the static site generator *CTRL+ALT+DH* uses. Then take a screenshot for your CourseLink submission.

You'll be working with a **local copy** of the journal. **Don't commit or push anything** to the journal repository.

### 14a. Install Python and Pelican

* Check for Python in the VS Code terminal: `python3 --version` (Mac) or `py --version` (Windows). If it's missing, install it from [python.org](https://www.python.org/downloads/).
* Install Pelican:

```
python3 -m pip install "pelican[markdown]"
```

(On Windows, use `py -m pip install "pelican[markdown]"`. If you see an "externally-managed-environment" error, see Troubleshooting.)

### 14b. Clone the journal

* Clone `CTS-Guelph/ctrl-alt-dh` into your course folder, as in section 3b. Open it in VS Code (**File → Open Folder…**).

### 14c. Add a copy of your page

* Copy your `.md` file into `ctrl-alt-dh/content/posts/`.
* Make a folder `content/images/markdown-practice/` and copy your images into it.
* **In the copy only**, change each image path to use Pelican's `{static}` form:

```
![Alt text](images/yourname-fig1.webp)
```

becomes

```
![Alt text]({static}/images/markdown-practice/yourname-fig1.webp)
```

(This is how images are referenced in the journal itself.)

### 14d. Build and view

In VS Code's terminal (it should open in the `ctrl-alt-dh` folder), run:

```
pelican content
pelican --listen
```

* Open a browser to `http://localhost:8000/your-title.html`. The file name is your Title in lower case with hyphens. To check it, look in the `output` folder for a file with that name.
* Your page has `Status: hidden`, so it won't appear on the home page. You have to type its address.
* If you change your file, stop the server (<kbd>Ctrl</kbd>+<kbd>C</kbd> in the terminal), then run both commands again. Or use `pelican -lr`, which rebuilds automatically.
* If the `pelican` command isn't found, use `python3 -m pelican content` and `python3 -m pelican --listen` instead.

### 14e. Screenshot and upload

* Take a screenshot showing your embedded media working, with the address bar visible: <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>4</kbd> (Mac) or <kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> (Windows).
* Upload it with your CourseLink submission.

### 14f. Clean up

* In the journal repository's **Source Control** panel, click **⋯ → Discard All Changes**, and delete the files you copied in. Building the site changes many files in `output`, and none of these should be committed.

#### See the *CTRL+ALT+DH* repo wiki for more info and resources on building a Pelican site.

### No laptop?

If you only have an iPad, you can try **GitHub Codespaces**, a full VS Code with a terminal, running in the cloud. On the `ctrl-alt-dh` repository page, choose **Code → Codespaces → Create codespace**, then follow 14a and 14c–14d in its terminal. When Pelican starts, Codespaces offers to **Open in Browser**. Codespaces is free within a monthly allowance for personal accounts. **Delete the codespace afterwards** (github.com/codespaces) so it doesn't use up your allowance. Otherwise, a library computer may be the way to go.

---

## 15. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| `git` is "not recognized" / "command not found" | Git isn't installed (2b). Install it, then quit and reopen VS Code. |
| "Please tell me who you are" / "Author identity unknown" | Run the two `git config` lines in 2c. |
| Push fails with "permission denied" or 403 | Accept the CTS-Guelph organization invitation (1a), then sign in again in VS Code (2d). |
| Push rejected: "protected branch" | You're on `main`. Click the branch name (bottom left) → **Create new branch from…** (use your issue-number name). Your commits come with you. Push that branch instead. Ask for help if it's confusing. |
| I can't find my branch in VS Code | **Source Control → ⋯ → Fetch**, then click the branch name again (4c). |
| My image shows in VS Code but not on GitHub | You didn't stage and commit the image file; or the capitalization in the path doesn't match the file name; or the file name has spaces. |
| My image doesn't show anywhere | The path is wrong. Check the Problems view (section 7). From `submissions/your-file.md`, the path is `images/your-image.webp`. |
| Problems view says "No link definition found: '^1'" | Expected: VS Code's built-in checker doesn't recognize footnotes. Safe to ignore (section 7). |
| Footnotes don't display in VS Code | Install **Markdown Footnotes** (2e). Check the syntax: `[^1]` in the text, `[^1]: …` (with the colon) on its own line at the left margin. |
| My emoji shows as `:something:` | You used a shortcode. Insert the emoji character itself (10b). |
| My embed shows nothing on GitHub | Expected: GitHub doesn't display iframes. Your code is still in your file. See section 14 to test it. |
| PR says "Review required" / merging is blocked | Expected: ask a classmate to approve it (9c). |
| PR says "This branch is out-of-date with the base branch" | Expected once classmates' work is merged. You can still merge; or click **Update branch** (section 11). |
| Classmates' files have appeared in my Source Control **Changes** list | You changed them by accident. Right-click → **Discard Changes** before committing (8b). |
| "externally-managed-environment" when installing Pelican | Create a virtual environment in the `ctrl-alt-dh` folder: `python3 -m venv .venv`, then `source .venv/bin/activate` (Mac) or `.venv\Scripts\activate` (Windows), then run the pip install again. |
| Everything after a certain point vanished from my preview | You opened a comment with `<!--` and didn't close it with `-->`. |
| Merge conflict | Rare, since everyone has their own file. Don't panic: post in Slack or ask in class. |

**Still stuck?** Post in Slack with a screenshot of the error and a description of what you were trying to do. Chances are someone else has hit the same thing. Or search the Web for help, copying in the error message or describing your problem in detail. 

---

_For more on how GitHub works, see GitHub's [Hello World](https://docs.github.com/en/get-started/start-your-journey/hello-world) guide and VS Code's [Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview) documentation._