# Suggesting improvements

Students are welcome to improve these tools: fix a mistake, make something clearer, or add a new
visualisation. You do not need to have used git or GitHub before. You will need a free
[GitHub account](https://github.com/signup).

The best contribution is working code: a fix or a new tool that other students will use. You do
not have to come up with the idea yourself. Fixing a problem that someone else has reported is
just as useful (see [Looking for something to do?](#looking-for-something-to-do) below).

There are three ways to contribute. The first two are quick; the third is where the real work
happens.

## 1. Just tell me (no code)

If you have spotted a bug or have an idea, open an **issue**:

1. Go to <https://github.com/jt496/math0043tools/issues> and click **New issue**.
2. Say which page it is about, what you saw, and what you expected.

That is a useful contribution already, and another student may pick it up and fix it. Better
still, have a go at fixing it yourself using one of the two routes below.

## 2. A small fix, in the browser

For a typo or a one-line change you can edit directly on GitHub:

1. Find the file on <https://github.com/jt496/math0043tools> and click the pencil icon.
2. GitHub will offer to **fork** the repository. This makes your own copy; accept.
3. Make your change, click **Commit changes**, then **Propose changes**.
4. Click **Create pull request** and describe what you changed.

A **pull request** (PR) is a request for me to copy your change into the real site. I will read
it, perhaps ask a question, and then merge it.

## 3. A bigger change, or a new tool

This needs the files on your own computer.

### Set up (once)

1. Install [git](https://git-scm.com/downloads) and [Python](https://www.python.org/downloads/).
2. On <https://github.com/jt496/math0043tools> click **Fork** (top right). You now have your own
   copy at `github.com/YOUR-USERNAME/math0043tools`.
3. Open a terminal and download your copy:

   ```bash
   git clone https://github.com/YOUR-USERNAME/math0043tools.git
   cd math0043tools
   ```

### Make your change

1. Start a **branch**, which is a named set of changes. Give it a short descriptive name:

   ```bash
   git checkout -b fix-cube-labels
   ```

2. Edit the files. To see the site while you work, run

   ```bash
   python3 -m http.server 8000
   ```

   and open <http://localhost:8000> in your browser. Refresh the page after each edit.

3. When it works, save your changes to git and send them to GitHub:

   ```bash
   git add .
   git commit -m "Cube page: label the permutation readout"
   git push -u origin fix-cube-labels
   ```

   The first push will ask you to sign in to GitHub.

4. Go to your fork on GitHub. A yellow banner will offer **Compare & pull request**. Click it,
   describe what you changed and why, and click **Create pull request**.

If I ask for changes, edit the files again and repeat step 3 (without `-u origin ...`; just
`git push`). The pull request updates by itself.

## Looking for something to do?

The [list of open issues](https://github.com/jt496/math0043tools/issues) is a list of things
waiting to be fixed, raised by me and by other students. Anyone may fix any of them.

1. Pick an issue. Those labelled **good first issue** are small and self-contained.
2. Leave a comment saying you are working on it, so that two people do not do the same job.
3. Make the fix using route 2 or 3 above.
4. In the description of your pull request write `Fixes #12` (with the issue's own number).
   GitHub then links the two and closes the issue when your fix is merged.

If you start on an issue and run out of time, say so in a comment so someone else can take over.
No one will mind.

## How the site is put together

It is plain HTML, CSS and JavaScript. There is nothing to install or build: each page is a file
you can open and read.

- `CoV/` holds the calculus of variations pages, `groups/` the group theory pages, and
  `representations/` the representation theory pages.
- Each tool has its own folder containing an `index.html` (and sometimes `script.js` and
  `style.css`).
- **To add a new tool**, copy the folder of an existing tool that looks similar, rename it, and
  change it. Then add a card linking to it on the landing page of its section (for example
  `CoV/index.html`), copying one of the cards already there.

## Using AI coding tools

You are welcome to use AI tools such as Claude, Gemini, ChatGPT or Copilot; much of this site was
built that way. They can also do the git steps above for you if you ask.

You are still responsible for what you submit, so before opening a pull request:

- **Check the maths yourself.** AI tools make confident mistakes. Compare what the page shows
  against the lecture notes, and try a case where you know the answer.
- **Try it in the browser.** Click every control you added or changed, including at the ends of
  each slider.
- **Keep it small.** One fix or one tool per pull request. If the AI has rewritten files you did
  not ask it to touch, undo those changes.
- **Say so.** Mention in the pull request which tool you used and what you checked by hand.

## What makes a pull request easy to accept

- It does one thing, and the description says what and why.
- It matches the look of the pages around it.
- For a new tool: it says which part of the course it supports.

By contributing you agree that your work is released under this repository's licence
([Apache 2.0](LICENSE)).

Questions are welcome: open an issue, or ask me after a lecture.
