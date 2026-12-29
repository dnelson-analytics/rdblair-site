# R. D. Blair website

This is the author site for R. D. Blair. It is live at
**https://dnelson-analytics.github.io/rdblair-site/**.

The whole site is one file, `index.html`. You can change it by telling
[Claude Code](https://code.claude.com/docs/en/overview) what you want in plain English.
You don't need to know how to code.

## Set up your computer (once)

You need a [GitHub](https://github.com) account and a Claude account that includes Claude Code
(see [which plans do](https://code.claude.com/docs/en/quickstart#before-you-begin)).
If you have never used a terminal, start with this [short terminal guide](https://code.claude.com/docs/en/terminal-guide).

1. **Get permission to publish.** Send your GitHub username to the person who manages this
   repository and ask to be added as a collaborator. Accept the invitation GitHub sends you.
   You can download and try changes without this, but you can't publish them.

2. **Install the tools.**
   - Git: [Windows](https://git-scm.com/install/windows), [Mac](https://git-scm.com/install/mac) or [Linux](https://git-scm.com/install/linux)
   - [GitHub CLI](https://cli.github.com), which signs your computer in to GitHub
   - Claude Code. On Mac or Linux, run this in a terminal:

     ```bash
     curl -fsSL https://claude.ai/install.sh | bash
     ```

     On Windows, run this in PowerShell:

     ```powershell
     irm https://claude.ai/install.ps1 | iex
     ```

   Then close the terminal and open a new one.

3. **Sign in to GitHub.** Run this and follow the prompts. Choose GitHub.com, then HTTPS, and say
   yes when it offers to set up Git.

   ```bash
   gh auth login
   ```

4. **Download the site.**

   ```bash
   gh repo clone dnelson-analytics/rdblair-site
   cd rdblair-site
   ```

5. **Choose the name on your changes.** This repository is public, and every saved change shows a
   name and email address. To keep your own email private, copy the `noreply` address from your
   [GitHub email settings](https://github.com/settings/emails) and use it here:

   ```bash
   git config user.name "R. D. Blair"
   git config user.email "YOUR-NOREPLY-ADDRESS"
   ```

## Change the site

1. Open a terminal in the `rdblair-site` folder and start Claude Code. The first time, it asks you
   to sign in.

   ```bash
   claude
   ```

2. Ask it to get the latest version:

   > Pull the latest version of the site.

3. Say what you want. For example:

   > Change the text under "Slow-burn romance" to: ...

   > Add a section after Hunter 17 with this short excerpt: ...

   > Make the "What is coming" section announce a release date of ...

   > Show me three ways to reword the About paragraph before you change anything.

4. Look at it before it goes live:

   > Open the page in my browser so I can check it.

   You can also double-click `index.html`. Make the window narrow to see roughly how it looks on a phone.

5. When you're happy, publish it:

   > Commit this and push it to main.

**Pushing to `main` puts the change on the live site**, usually within a few minutes. If you still
see the old page, refresh it.

## If something goes wrong

- **You don't like a change you haven't published:** say "Undo the changes since the last commit."
- **You published something you don't want:** say "Revert the last commit and push it." The live page
  goes back to how it was, but the old text stays visible in the repository's public history. Don't
  commit anything that must stay private, including unfinished writing.
- **GitHub refuses the push:** check that you accepted the invitation from step 1 of the setup, then
  run `gh auth login` again.
- **The `claude` command isn't found:** see [Troubleshoot installation](https://code.claude.com/docs/en/troubleshoot-install).

## Good to know

- The page currently asks search engines not to list it. When you want people to find it by
  searching, say "Let search engines list the site."
- Claude Code reads [`CLAUDE.md`](CLAUDE.md) each time it starts. That file explains how the site is
  built. If you want Claude to always follow a preference, ask it to add that there.
