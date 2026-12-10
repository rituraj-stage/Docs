# Chapter 1: Git Setup and Configuration

## 1. Installing Git

Commands to install the latest stable version of Git on a fresh Ubuntu system.

```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git
```

Verify the installation:

```bash
git --version
```

## 2. Git Command Syntax

Throughout this documentation, commands follow this syntax:

```text
command <required_argument> [optional_argument]
```

## 3. Git Documentation and Help

To open the Git provided built-in documentation, run :

```bash
git help git
```

### Manual Navigation Shortcuts

The Git manual opens in a terminal-based pager. Use the following keyboard shortcuts to navigate:

| Shortcut | Description |
|---|---|
| `q` | Quit the manual |
| `j` | Move one line down |
| `k` | Move one line up |
| `d` | Move half a page down |
| `u` | Move half a page up |
| `/<term>` | Search for a specific term |
| `n` | Move to the next search result |
| `N` | Move to the previous search result |

## 4. Initial Git Configuration

Before using Git, you should configure your identity. Git uses this information to associate commits with their respective authors.

### 4.1 Check Existing Configuration

Check whether your username and email is already configured:

```bash
git config get user.name
```
```bash
git config get user.email
```

If these commands return no output, the corresponding configuration has not been set.

### 4.2 Set Username and Email

```bash
git config set --global user.name "github_username_here"

git config set --global user.email "email@example.com"
```

The `--global` flag applies these settings to all Git repositories belonging to your current system user.


**Note:** `git config set --global init.defaultBranch master` is used to configure the default branch name.

### 4.3 View Global Git Configuration

Git stores your global configuration in the `~/.gitconfig` file:

To view its contents, run:
```bash
cat ~/.gitconfig
```
This file contains your global Git settings, including your username, email address, and default branch configuration.

## 5. Verify Your Configuration

```bash
git config --global --list
```

Expected output (your values may differ):

```text
user.name=github_username_here
user.email=email@example.com
init.defaultbranch=master
```

Your Git installation and initial configuration are now complete.


# Chapter 2: Working with Git Repositories

## 1. Understanding a Git Repository

A repository (repo) is essentially a directory that contains all the files and folders related to a project.

What makes a regular directory different from a Git repository is the hidden `.git` directory.

The `.git` directory stores all the internal information Git needs to track changes, maintain version history, and manage the repository.

### 1.1 Create a Project Directory

Let's create a new directory named `webflyx` and navigate into it.

```bash
mkdir webflyx
cd webflyx
```

### 1.2 Initialize a Git Repository

Initialize a new Git repository inside the current directory:

```bash
git init
```

This command creates a hidden `.git` directory, allowing Git to track the project.

To verify that the repository has been initialized, list all files, including hidden ones:

```bash
ls -a
```

You should see something similar to:

```text
.  ..  .git
```

**Note:** The `.git` directory is essential. It contains the repository's metadata and version history. Do not manually modify or delete it unless you intend to remove the repository's Git tracking information.

---

## 2. Understanding Git Status

A file in a Git repository can exist in different states depending on whether Git is tracking it and whether its changes have been prepared for a commit.

Here are three important states:

- **Untracked:** A new file that Git is not tracking yet.
- **Staged:** A file whose changes have been added to the staging area and are ready to be committed.
- **Committed:** Changes that have been permanently recorded in the repository's history.

### 2.1 Check Repository Status

The `git status` command displays the current state of your repository.

```bash
git status
```

It tells you:

- Which files are untracked.
- Which files have been modified.
- Which changes are staged for the next commit.
- Whether your working directory is clean.

**Important:** Make it a habit to run `git status` frequently. It helps you understand exactly what is happening inside your repository.

---

## 3. Staging Changes

Before committing changes, you need to add them to the staging area (also known as the index).

The staging area acts as an intermediate step between modifying files and committing those changes.

Only the changes explicitly added to the staging area will be included in the next commit.

### 3.1 Add a File to the Staging Area

Use the following command:

```bash
git add <path-to-file>
```

Example:

```bash
git add index.html
```

This stages the `index.html` file.

### 3.2 Stage Multiple Files

You can stage multiple files by specifying their names:

```bash
git add index.html style.css script.js
```

To stage all changes in the current directory and its subdirectories, use:

```bash
git add .
```

### 3.3 Verify Staged Changes

After staging your files, check their status:

```bash
git status
```

Staged files will appear under:

```text
Changes to be committed:
```

**Note:** Staging does not save changes to the repository's permanent history. It only prepares them for the next commit.

---

## 4. Committing Changes

Once your changes are staged, you can commit them.

A **commit** is a snapshot of the staged changes at a particular point in time.

Each commit is stored in the repository's history and includes information such as:

- The changes included in the commit.
- The author who made the commit.
- The date and time of the commit.
- A unique commit identifier (hash).
- A commit message describing the changes.

### 4.1 Create a Commit

Use the following command:

```bash
git commit -m "your commit message"
```

Example:

```bash
git commit -m "Add initial project files"
```

The `-m` flag allows you to provide a commit message directly from the terminal.

### 4.2 Amend the Last Commit Message

If you make a mistake in your most recent commit message, you can update it using the `--amend` flag.

```bash
git commit --amend -m "Updated commit message"
```

Example:

```bash
git commit --amend -m "Add contents.md"
```

This replaces the previous commit with an updated commit.

**Important:** Amending a commit changes its commit hash. Avoid amending commits that have already been shared with others unless you understand the consequences of rewriting Git history.

---

## 5. Git Log and Commit History

A Git repository maintains a history of commits. Each commit represents a snapshot of the project at a particular point in time.

The `git log` command displays the commit history of your repository.

```bash
git log
```

It provides information such as:

- **Author:** Who created the commit.
- **Date:** When the commit was created.
- **Commit Hash:** The unique identifier of the commit.
- **Commit Message:** A description of the changes.

### 5.1 Understanding Commit Hashes

Every commit has a unique identifier called a **commit hash**.

A commit hash is generated using a cryptographic hash function and uniquely identifies a particular commit.

Example:

```text
5ba786fcc93e8092831c01e71444b9baa2228a4f
```

Writing the entire hash every time can be inconvenient.

Fortunately, Git allows you to reference a commit using an abbreviated version of its hash, usually the first seven characters.

For example:

```text
Full hash:       5ba786fcc93e8092831c01e71444b9baa2228a4f
Abbreviated hash: 5ba786f
```

Git can resolve the abbreviated hash as long as it uniquely identifies a commit in the repository.

### 5.2 View a Compact Commit History

If you want a shorter version of the commit history, use:

```bash
git log --oneline
```

Example output:

```text
5ba786f Add contents.md
a12bc34 Add initial project files
```

This displays each commit using its abbreviated hash and commit message.

---

## 6. Understanding the Basic Git Workflow

A typical Git workflow consists of three major steps:

1. **Working Directory:** Create or modify project files.
2. **Staging Area:** Select the changes you want to include in the next commit.
3. **Repository:** Commit the staged changes to save them in the project's history.

The overall workflow looks like this:

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Git Repository
```

### Quick Reference

| Command | Description |
|---|---|
| `git init` | Initialize a new Git repository |
| `git status` | Check the current repository status |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changes in the current directory |
| `git commit -m "message"` | Create a commit |
| `git commit --amend -m "message"` | Modify the last commit |
| `git log` | View commit history |
| `git log --oneline` | View compact commit history |

# Chapter 3: Internals

Git is made up of objects that are stored in the `.git/objects` directory. A commit is just a type of object.

Git stores an entire snapshot of files on a per-commit level. I always assumed each commit only stored the changes made in that commit.

Git does have some performance optimizations so that your .git directory doesn't get too unbearably large.
- Git compresses and packs files to store them more efficiently.
- Git deduplicates files that are the same across different commits. If a file doesn't change between commits, Git will only store it once.

## Get

 `get` subcommand is useful for getting a single value.

```git config get <key>```

Keys are in the format <section>.<keyname>. For example:
user.name
webflyx.ceo

## Unset

 `unset` subcommand is used to remove a configuration value. For example:

```git config unset <key>```

## Duplicates

The unset --all command is useful if you ever really want to purge all instances of a key from your configuration. Conversely, the unset subcommand by itself only works with a single instance of a key.

git config unset --all example.key

## Remove a Section

 While we can store any key/value pairs we want in our Git configuration, that doesn't mean we should.

The remove-section subcommand is used to remove an entire section from your Git configuration. For example:

git config remove-section <section>

## Locations

There are several locations where Git can be configured. From more general to more specific, they are:

system: /etc/gitconfig, a file that configures Git for all users on the system

global: ~/.gitconfig, a file that configures Git for all projects of a user

local: .git/config, a file that configures Git for a specific project

worktree: .git/config.worktree, a file that configures Git for one worktree (a separate checkout) of a project

In my experience, 90% of the time you will be using --global to set things like your username and email. The other 9% of the time you will be using --local to set project-specific configurations. The last 1% of the time you might need to futz with system and worktree configurations, but it's extremely rare.

### Overriding

If you set a configuration in a more specific location, it will override the same configuration in a more general location. For example, if you set user.name in the local configuration, it will override the user.name set in the global configuration.


# Chapter 4: Branching

A Git branch allows you to keep track of different changes separately. A branch is just a named pointer to a specific commit. When you create a branch, you are creating a new pointer to a specific commit. The commit that the branch points to is called the tip of the branch.

For example, let's say you have a big web project and you want to experiment with changing the color scheme. Instead of changing the entire project directly (as of right now, our master branch), you can create a new branch called color_scheme and work on that branch. When you're done, if you like the changes, you can merge the color_scheme branch back into the master branch to keep the changes. If you don't like the changes, you can simply delete the color_scheme branch and go back to the master branch.

Check which branch you're currently on by running:
```git branch```

## Rename a branch

```git branch -m oldname newname```

Two Ways to Create a Branch

```git branch my_new_branch```

This creates a new branch called my_new_branch. The thing is, I rarely use this command because usually I want to create a branch and switch to it immediately. So I use this command instead:

```git switch -c my_new_branch```

The switch command allows you to switch branches. Including the -c flag tells Git to create a new branch and switch to it.

When you create a new branch, it uses the current commit you are on as the branch base. 

To switch to a branch called new_branch:

``` bash
git switch new_branch

# or, the old way:
git checkout new_branch
```
## Log flags
There are a few flags to use from time to time to make the output easier to read.

The first is --decorate. It can be one of:
short (the default)
full (shows the full ref name)
no (no decoration)

--decorate is now automatically applied when git log prints to a terminal, as of version 2.13.0. Here are more options you should know:

Run git log --decorate=full. You should see that instead of just using your branch name, it will show the full ref name. A ref is just a pointer to a commit. All branches are refs, but not all refs are branches.

Run git log --decorate=no. You should see that the branch names are no longer shown at all.

The second is --oneline. This flag will show you a more compact view of the log. I use this one all the time, it just makes it so much easier to see what's going on.

``` bash
git log --oneline
```

## Git files

Git stores all its information in files in the .git subdirectory at the root of your project, even information about branches. The "heads" (or "tips") of branches are stored in the .git/refs/heads directory. If you cat one of the files in that directory, you should be able to see the commit hash that the branch points to.

# Chapter 5: Merge

Mutiple branches are used to safely make changes without affecting your primary branch. However, once you're happy with your changes, you'll want to merge them back into the main branch so that they make their way into the final product.

Let's say you're in a state where you have two branches, each with their own unique commits:
``` bash
A - B - C    main
   \
    D - E    other_branch
```

If you merge other_branch into main, Git combines both branches by creating a new commit that has both histories as parents. In the diagram below, F is a merge commit that has C and E as parents. F brings all the changes from D and E back into the main branch.
```bash
A - B - C - F    main
   \     /
    D - E        other_branch
```
A merge commit is the result of merging two branches together.
And we merge other_branch into main by running this while on main:
```bash
git switch main
git merge other_branch
```

The merge will:
- Find the "merge base" commit, or "best common ancestor" of the two branches. In this case, A.
- Replay the changes from main, starting from the best common ancestor, into a new commit.
- Replay the changes from feature_1 onto main, starting from the best common ancestor.
- Records the result as a new commit, in our case, F.
- F is special because it has two parents, C and E.

## Merge Log

Run ```git log --oneline --graph --all``` and you should see a nice ASCII art representation of your commit history
```git log --oneline --decorate --graph --parents```

Each asterisk `*` represents a commit in the repository. There are multiple commit hashes on each line because the --parents flag logs the parent hash(es) as well.

## Fast forward merge

```bash
      C     feature_1
     /
A - B       main
```
And we run this while on main:
```git merge feature_1```
Because feature_1 has all the commits that main has, Git automatically does a fast-forward merge. It just moves the pointer of the "base" branch to the tip of the "feature" branch:
```bash
            feature_1
A - B - C   main
```

This is a common workflow when working with Git on a team of developers:
- Create a branch for a new change
- Make the change
- Merge the branch back into main (or whatever branch your team dubs the "default" branch)
- Remove the branch ```git branch -d add_classics```
- Repeat

## Rebase
Say we have a branch, feature_1, that needs to be updated with the latest commit from main, C. Normally, we'd use merge to bring those changes into our branch
Merge created a new merge commit. 

If we use Rebase. No merge commit! It simply replays the commits from feature_1 on top of main for a clean history.

Say main was updated since we started working on our current branch (let's pretend we're on one called jdsl) and we want bring those changes over, it's usually best to rebase jdsl onto main. While on the jdsl branch, we'd run:
```bash
git rebase main
```
How this command rebases jdsl onto main:
- Gets the latest commit from main to use as the temporary new base during the rebase.
- Replays each commit from jdsl one at a time from oldest to newest onto this temporary location.
- Updates the jdsl branch to point to the last replayed commit in the temporary location, making this the new permanent jdsl.
- jdsl now includes all changes from main, but main is unaffected.

### When to rebase

`git rebase` and `git merge` are different tools.
An advantage of merge is that it preserves the true history of the project. It shows when branches were merged and where. One disadvantage is that it can create a lot of merge commits, which can make the history harder to read and understand.

A linear history is generally easier to read, understand, and work with. Some teams enforce the usage of one or the other on their main branch, but generally speaking, you'll be able to do whatever you want with your own branches.

Note: You should never rebase a public branch (like main) onto anything else. Other developers have it checked out, and if you change its history, you'll cause a lot of problems for them.
However, with your own branch, you can rebase onto other branches (including a public branch like main) as much as you want.

# Chapter 6: Reset
One of the major benefits of using Git is the ability to undo changes. There are a lot of different ways to do this:

## git reset soft
The git reset command can be used to undo the last commit(s) or any changes in the index (staged but not committed changes) and the worktree (unstaged and not committed changes).
```bash
git reset --soft COMMITISH
```
The --soft option is useful if you just want to go back to a previous commit, but keep all of your changes. Committed changes will be uncommitted and staged, while uncommitted changes will remain staged or unstaged as before.

## git reset hard
```bash
git reset --hard COMMITHASH
```
The --hard flag makes your working directory and staging area match the specified commit exactly, discarding any local changes. This is useful if you just want to go back to a previous commit and discard all the changes.

NOTE
I want to stress how dangerous this command can be. If you were to simply delete a committed file, it would be trivially easy to recover because it is tracked in Git. However, if you used git reset --hard to undo committing that file, it would be deleted for good.

Always be careful when using git reset --hard. It's a powerful tool, but it's also a dangerous one.

### Reset to a Specific Commit
If you want to reset back to a specific commit, you can use the git reset --hard command and provide a commit hash. For example:

```git reset --hard a1b2c3d```

This will reset your working directory and index to the state of that commit, and all the changes made after that commit are lost forever.

# Chapter 7: Remote
Often our frenemies (read: coworkers) make code changes that we need to begrudgingly accept into our pristine bug-free repos. /s

This is where the "distributed" in "distributed version control system" comes from. We can have "remotes," which are just external repos with mostly the same Git history as our local repo.

When it comes to Git (the CLI tool), there really isn't a "central" repo. GitHub is just someone else's repo. Only by convention and convenience have we, as developers, started to use GitHub as a "source of truth" for our code.

## Adding a remote
In Git, another repo is called a "remote." The standard convention is that when you're treating the remote as the "authoritative source of truth" (such as GitHub), you would name it the "origin."

By "authoritative source of truth" we mean that it's the one you and your team treat as the "true" repo. It's the one that contains the most up-to-date version of the accepted code.

```git remote add <name> <uri>```

## Fetch
Adding a remote to our Git repo does not mean that we automagically have all the contents of the remote. First, we need to fetch the contents.
Now, to bring the remote webflyx repo's info into our webflyx-local repo, we have to fetch it.
```git fetch```
Just because we fetched all of the metadata from the remote webflyx repo doesn't mean we have all of the files.

The git log command isn't only useful for your local repo. You can log the commits of a remote repo as well!
```git log <remote>/<branch>```

For example, if you wanted to see the commits of a branch named primeagen from a remote named origin you would run:
```git log origin/primeagen```

Just as we merged branches within a single local repo, we can also merge branches between local and remote repos.
```bash
git merge <remote>/<branch>
```
For example, if you wanted to merge the primeagen branch of the remote origin into your local main branch, you would run this inside the local repo while on the main branch:

```git merge origin/primeagen```

# Chapter 8: Repository

GitHub is the most popular website for Git repositories (projects) online. That is, for hosting "remotes" on a central website. GitHub serves several purposes:
- As a backup of all your code on the cloud in case something happens to your computer
- As a central place to share your code and collaborate on it with others
- As a public portfolio for your coding projects

## Git != GitHub

Just like we created a webflyx-local repo and used webflyx as a remote, GitHub makes it easy to create "remote" repos that are hosted on their servers.

## Git Push

The git push command pushes (sends) local changes to any "remote" - in our case, GitHub. For example, to push our local main branch's commits to the remote origin's main branch we would run:

```git push origin main```

### Alternative Options
You can also push a local branch to a remote with a different name:
```git push origin <localbranch>:<remotebranch>```

You can also delete a remote branch by pushing an empty branch to it:
```git push origin :<remotebranch>```

## Git Pull

Fetching is nice, but most of the time we want the actual file changes from a remote repo, not just the metadata.

```git pull [<remote> <branch>]```
The [...] syntax means that the bracketed remote and branch are optional. If you execute git pull without anything specified it will pull your current branch from the remote repo.

## Pull Request
Imagine a central (remote) GitHub repo with a team contributing code to it. Each one commits their work locally and pushes it directly to the GitHub repo's main branch. If it sounds like an easy way to have a broken mess of a codebase, it's because it is!

This is why developers merge branches on GitHub through pull requests.

On GitHub, a pull request is a way to propose changes, typically to the rest of your team, or to the maintainer of a project you're contributing to.

Pull requests allow team members to see what changes are being proposed and to discuss them before they are merged into the main codebase.

## Workflow

While on the topic of pull requests, I want to share a note on my simple workflow. 90% of the time, you're only using a handful of git commands to get your coding work done.

Keep Stuff on GitHub
I keep all my serious projects on GitHub. That way if my computer explodes, I have a backup, and if I'm ever on another computer, I can just clone the repo and get back to work.

Rebase vs. Merge
I've configured Git to rebase by default on pull, rather than merge so I keep a linear history. If you want to do the same, you can add this to your global Git config:
```git config set --global pull.rebase true```

-My Solo Workflow
When I'm working by myself, I usually stick to a single branch, main. I mostly use Git on solo projects to keep a backup remotely and to keep a history of my changes. I only rarely use separate branches.
Make changes to files
git add . (or git add <files> if I only want to add specific files)
git commit -m "a message describing the changes"
git push origin main
It really is that simple for most solo work. git log, git reset, and some others are, of course, useful from time to time, but the above is the core of what I do day-to-day.

- My Team Workflow
When you're working with a team, Git gets a bit more involved (and we'll cover more of this in part 2 of this course). Here's what I do:
Update my local main branch with git pull origin main
Checkout a new branch for the changes I want to make with git switch -c <branchname>
Make changes to files
git add .
git commit -m "a message describing the changes"
git push origin <branchname> (I push to the new branch name, not main)
Open a pull request on GitHub to merge my changes into main
Ask a team member to review my pull request
Once approved, click the "Merge" button on GitHub to merge my changes into main
Delete my feature branch, and repeat with a new branch for the next set of changes

# Chapter 9: Gitignore
A problem arises when we want to put files in our project's directory, but we don't want to track them with Git. A .gitignore file solves this
If you are building a server, you probably want to ignore .env files that might hold private keys.

Here's example contents of a .gitignore file, which exists at the root of a repo:

``` bash
node_modules
.env
```

## Nested gitignore
our .gitignore file does not necessarily need to be at the root of your project.

It's fairly common to have multiple .gitignore files in different directories throughout a project. A nested .gitignore file only applies to the directory it's in and its subdirectories.

Let's say you have the following setup:
``` bash
.
├── src/
│   └── assets/
│       ├── .gitignore
│       ├── cover_art.jpg
│       └── onlydevs.png
├── main.py
├── tests.py
├── venv/
│   └── bin/
│       ├── activate
│       └── python
└── .gitignore
```
Here are the contents of src/assets/.gitignore:
``` bash
onlydevs.png
main.py
```
Here are the contents of the root .gitignore:
```venv/bin/activate```

## Patterns
It would be rough if .gitignore files only accepted exact filepath section names. Luckily, they don't!

Let's go over some of the most common patterns.

Wildcards
The * character matches any number of characters except for a slash (/). For example, to ignore all .txt files, you could use the following pattern:

*.txt

This would ignore files like /princess_diaries.txt and /contacts/your_mom.txt since they're both .txt files.

Rooted Patterns
Patterns starting with a / are anchored to the directory containing the .gitignore file. For example, this would ignore a main.py in the root directory, but not in any subdirectories:

/main.py

This ignores /main.py but not /src/main.py since /src is a subdirectory.

Negation
You can negate a pattern by prefixing it with an exclamation mark (!). For example, to ignore all .txt files except for important.txt, you could use the following pattern:

``` bash
*.txt
!/important.txt
```

This would not ignore /important.txt, but would ignore /self_affirmations/important.txt.

Comments
You can add comments to your .gitignore file by starting a line with a #. For example:

``` bash
# Ignore all .txt files
*.txt
```

Comments are especially helpful when doing something unconventional or complex, especially when collaborating.

Order Matters
The order of patterns in a .gitignore file determines their effect, and patterns can override each other. For example:

temp/*
!temp/instructions.md

Everything in the temp/ directory would be ignored except for instructions.md. If the order were reversed, instructions.md would be ignored.

## What to ignore
What to Ignore
We've talked about how to ignore files, but the deeper question is what should you ignore? Here are some rules of thumb for coding projects:
- Ignore things that can be generated (e.g. compiled code, minified files, etc.)
- Ignore dependencies (e.g. node_modules, venv, packages, etc.)
- Ignore things that are personal or specific to how you like to work (e.g. editor settings)
- Ignore things that are sensitive or dangerous (e.g. .env files, passwords, API keys, etc.)

NOTE: 
If you accidentally staged or committed advert.html, adding it to the .gitignore file won't remove it from the repository. You'll need to remove it manually (at which point it will continue to be ignored going forward):

git rm --cached advert.html