# Start a new repository

> Turn a folder into a git repository, then put it on GitHub over HTTPS or SSH.

A repository is a folder that git keeps the history of. Every project starts by turning a folder into one, and most people then put a copy on GitHub so it is backed up and easy to share.

canopy desktop does both in one short setup: it creates the repository, adds the starter files you choose, makes the first commit, and can create the GitHub repository and push to it. Each step can be skipped.

## In canopy desktop

1. On the welcome screen, click **Start a new one…** and pick a folder. An empty folder or a folder full of files both work. If you use **Open a repository…** (<kbd>⌘O</kbd>, Ctrl+O on Windows and Linux) on a folder that is not a repository yet, the same setup starts.
2. Step 1 says "There's no git repository here yet" and shows the folder. Files already in it are left as they are. Click **Create a repository here**, or **Choose another folder**.
3. Step 2, "Set up", asks for:
   - **Branch name**: your git setting for new repositories, or `main` if you have none.
   - **Add a README.md**: a page that says what the project is. GitHub shows it on the project's front page. Ticked by default.
   - **.gitignore**: files git should leave alone, like build output. Choose No .gitignore, Rust, Node / JavaScript, Python, or macOS only (.DS_Store).
   - **Add an MIT license**: lets others use your code. Not ticked by default.
   - **Make the first commit ("Initial commit")**: ticked by default.

   Click **Create repository**.
4. Step 3, "Connect it to GitHub (optional)", has two tabs. **Create it on GitHub** only appears when you are signed in with the GitHub CLI. Give it a "Name on GitHub", choose Private or Public, and click **Create and push**. The other tab, **Use an existing repository**, is described next.
5. For an existing GitHub repository, make it on github.com first, without a README. Then type **Repository** as `owner/name` or paste its URL, choose how git connects (HTTPS or SSH, see below), check the "Address" line and click **Connect and push**.
6. To do this later, click **Skip for now**. The last screen says your folder is ready, lists what ran, and has an **Open it** button.

![The welcome screen with the buttons Open a repository… and Start a new one…](https://shankar-sachin.github.io/canopy/assets/desktop/welcome.png)

*The welcome screen. Start a new one… begins the setup.*

![The Set up step with a branch name, README, .gitignore choice, MIT license and first commit options](https://shankar-sachin.github.io/canopy/assets/desktop/setup.png)

*Step 2 chooses the starter files and the first commit.*

![The connect step with the Use an existing repository tab, an owner/name field and HTTPS and SSH choices](https://shankar-sachin.github.io/canopy/assets/desktop/connect.png)

*Step 3 connects the repository to GitHub, or you skip it.*

> **Already have a repository with no GitHub copy?** On Home, use the action **Connect to GitHub…**. It opens only step 3.

## What git runs

The last screen prints these lines so you can repeat them by hand next time. Files such as the README are only written if they are missing, and the commit is skipped when the folder is empty.

```
$ git init -b main
$ git add --all
$ git commit -m "Initial commit"
$ gh repo create my-project --private --source=. --remote origin --push
```

If you connect to an existing repository instead of creating one, the last line becomes:

```
$ git remote add origin <address>
$ git push --progress --set-upstream origin main
```

With an older git that lacks `init -b`, canopy runs `git init` and then names the branch. If a remote called `origin` already exists, its address is updated instead of added, so trying again is safe. `--push` and the push only happen when there is a commit.

## HTTPS or SSH

Both reach the same GitHub repository. They differ in how git proves who you are.

|  | HTTPS | SSH |
| --- | --- | --- |
| Address looks like | `https://github.com/owner/name.git` | `git@github.com:owner/name.git` |
| Sign-in | Through the GitHub CLI or your computer's saved credentials. | A key on your computer that GitHub knows. |
| Best when | You have signed in with `gh auth login`. | You already have an SSH key set up. |

> **Which one is suggested.** canopy marks one as "suggested". It follows your GitHub CLI setting, or picks SSH when it finds a key on your computer. The SSH choice says whether a key was found on this computer.

## If something goes wrong

- **"git doesn't know your name and email yet, so it can't commit."** Set them once in a terminal, then create the repository again: `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`.
- **"Added the remote, but the push didn't go through."** The GitHub repository probably does not exist yet. Create it (or use the **Create it on GitHub** tab), then push. Nothing is lost: your commit is safe on your computer.
- **"That doesn't look like a repository."** Type `owner/name` or paste the full URL.
- **There is no "Create it on GitHub" tab.** You are not signed in with the GitHub CLI. Run `gh auth login` in a terminal and start again, or use the other tab.
- **The push is refused or asks for a password.** Try the other connection type, HTTPS or SSH. See [Sync with a remote](Desktop-syncing).
- **The first commit has the wrong message.** See [Fix your last commit](Desktop-fix-last-commit).
- **A file you did not want was committed.** See [Ignore files with .gitignore](Desktop-ignore-files).

## Related pages

- [Git in ten minutes](Git-basics)
- [Your daily workflow](Desktop-daily-workflow)
- [Sync with a remote](Desktop-syncing)
- [Ignore files with .gitignore](Desktop-ignore-files)
- [Working with GitHub](Desktop-github-flow)

---

*This page is mirrored from [the canopy website](https://shankar-sachin.github.io/canopy/wiki/desktop/new-repo.html), where the screenshots and terminal screens live. To change it, open a pull request against `docs/wiki` in the repository.*
