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


# Chapter 3: Git Internals

## 1. Understanding Git Internals

Git stores its data as objects inside the `.git/objects` directory.

A commit is itself a type of Git object. Git uses different types of objects to manage the repository and its history.

One important concept to understand is that Git stores snapshots of files rather than simply storing the changes made in each commit.

For example, if you modify a file and create a new commit, Git records the new snapshot. However, it does not unnecessarily duplicate identical file contents.

### 1.1 Git Storage Optimization

Git uses several optimization techniques to keep the `.git` directory efficient:

- **Compression and Packing:** Git compresses and packs objects to reduce storage requirements.
- **Deduplication:** If a file remains unchanged across multiple commits, Git reuses the same stored object instead of storing duplicate content.

These optimizations make Git efficient even when working with large repositories and long commit histories.

---

## 2. Git Config Get

The `get` subcommand retrieves a single configuration value.

### Syntax

```bash
git config get <key>
```

Configuration keys follow this format:

```text
<section>.<keyname>
```

Examples:

```text
user.name
user.email
webflyx.ceo
```

To retrieve your configured Git username:

```bash
git config get user.name
```

To retrieve your configured email:

```bash
git config get user.email
```

---

## 3. Git Config Unset

The `unset` subcommand removes a configuration value.

### Syntax

```bash
git config unset <key>
```

Example:

```bash
git config unset user.name
```

This removes the `user.name` configuration entry from the applicable configuration scope.

### 3.1 Removing Duplicate Configuration Values

Git configuration files can contain multiple entries for the same key.

If you want to remove all instances of a particular configuration key, use the `--all` flag.

```bash
git config unset --all example.key
```

**Note:**
- `git config unset <key>` removes a single matching value.
- `git config unset --all <key>` removes all matching values.

---

## 4. Removing a Configuration Section

Git allows you to organize configuration values into sections.

If you want to remove an entire section, use the `remove-section` subcommand.

### Syntax

```bash
git config remove-section <section>
```

Example:

```bash
git config remove-section webflyx
```

This removes the entire `webflyx` section and all its configuration values.

**Important:** Be careful when removing configuration sections because all settings inside that section will be deleted.

---

## 5. Git Configuration Locations

Git configuration can be stored at different levels.

From the most general to the most specific, the configuration locations are:

| Level | Location | Description |
|---|---|---|
| System | `/etc/gitconfig` | Applies to all users on the system |
| Global | `~/.gitconfig` | Applies to all repositories of the current user |
| Local | `.git/config` | Applies to a specific repository |
| Worktree | `.git/config.worktree` | Applies to a specific worktree |

### 5.1 System Configuration

The system configuration applies to every user on the machine.

```bash
git config --system <key> <value>
```

### 5.2 Global Configuration

The global configuration applies to all repositories belonging to the current user.

```bash
git config --global <key> <value>
```

This is commonly used to configure your username and email.

### 5.3 Local Configuration

The local configuration applies only to the current repository.

```bash
git config --local <key> <value>
```

This is useful when a particular project requires a different username or email address.

### 5.4 Worktree Configuration

Worktree configuration applies to an individual Git worktree.

It is useful when working with multiple working directories associated with the same repository.

### 5.5 Configuration Priority

When the same configuration key exists at multiple levels, the more specific configuration overrides the more general one.

The priority is:

```text
System < Global < Local < Worktree
```

For example, if `user.name` is configured globally as `Ritu` but locally as `Developer`, the local configuration takes precedence in that repository.

**Practical Tip:**

Most of the time, you will use:

- `--global` for general user settings.
- `--local` for project-specific settings.
- `--system` and `--worktree` only when required.

---


# Chapter 4: Branching

## 1. Understanding Git Branches

A Git branch allows you to work on different changes independently without affecting the primary development branch.

A branch is essentially a named pointer to a specific commit.

The commit currently pointed to by a branch is called the **tip of the branch**.

### Why Do We Need Branches?

Imagine you are working on a web application and want to experiment with a new color scheme.

Instead of making changes directly on the `master` branch, you can create a separate branch named `color_scheme`.

You can then:

1. Make changes inside the `color_scheme` branch.
2. Test your implementation.
3. Merge the branch into `master` if the changes are successful.
4. Delete the branch if you no longer need it.

This allows developers to work on multiple features independently.

---

## 2. Listing Branches

To see all local branches in your repository, run:

```bash
git branch
```

The currently active branch is marked with an asterisk (`*`).

Example:

```text
* master
  feature
  bug-fix
```

---

## 3. Renaming a Branch

To rename an existing branch, use:

```bash
git branch -m <oldname> <newname>
```

Example:

```bash
git branch -m master main
```

This renames the `master` branch to `main`.

---

## 4. Creating a New Branch

There are two common ways to create a branch.

### 4.1 Create a Branch Without Switching

```bash
git branch <branch_name>
```

Example:

```bash
git branch feature
```

This creates a new branch named `feature` but keeps you on your current branch.

### 4.2 Create and Switch to a New Branch

Usually, you want to create a branch and immediately start working on it.

Use:

```bash
git switch -c <branch_name>
```

Example:

```bash
git switch -c feature
```

The `-c` flag tells Git to create a new branch and switch to it.

A newly created branch starts from the commit currently checked out.

---

## 5. Switching Between Branches

To switch to an existing branch, use:

```bash
git switch <branch_name>
```

Example:

```bash
git switch main
```

The older command for switching branches is:

```bash
git checkout <branch_name>
```

Both commands can switch branches, but `git switch` is designed specifically for branch switching.

---

## 6. Git Log Flags

Git provides several options to customize the output of the commit history.

### 6.1 Decorate

The `--decorate` flag controls how references such as branch names and tags are displayed in the commit history.

Available options:

| Option | Description |
|---|---|
| `short` | Displays shortened reference names |
| `full` | Displays full reference names |
| `no` | Hides reference decorations |

Display full reference names:

```bash
git log --decorate=full
```

Hide branch names and other decorations:

```bash
git log --decorate=no
```

**Note:** Modern Git automatically enables short decoration when displaying logs in a terminal.

A reference (ref) is simply a pointer to a commit. Branches are references, but not all references are branches.

### 6.2 Oneline

The `--oneline` flag displays each commit in a compact format.

```bash
git log --oneline
```

This displays:

- Abbreviated commit hash.
- Commit message.

It is especially useful when you want to understand the commit history quickly.

---

## 7. Git References and Internal Files

Git stores its internal information inside the `.git` directory located at the root of the repository.

Branch references are stored inside:

```text
.git/refs/heads/
```

Each file inside this directory represents a branch and contains the commit hash to which that branch points.

For example, to inspect the `main` branch reference:

```bash
cat .git/refs/heads/main
```

The output will contain the commit hash associated with that branch.

# Chapter 5: Merging and Rebasing

## 1. Understanding Git Merge

Branches allow developers to work on different features independently.

Once a feature is complete, its changes can be integrated back into the main development branch using merging.

Imagine we have two branches with separate commits:

```text
A - B - C    main
     \
      D - E  other_branch
```

Here:

- `main` contains commits A, B, and C.
- `other_branch` contains commits D and E in addition to the shared history.

### 1.1 Merging Two Branches

To merge `other_branch` into `main`, first switch to the `main` branch:

```bash
git switch main
```

Then execute:

```bash
git merge other_branch
```

Git combines the changes from both branches.

### 1.2 Merge Commit

When Git creates a merge commit, it combines the histories of both branches.

The resulting history looks like this:

```text
A - B - C ----- F    main
     \         /
      D - E -------- other_branch
```

Here:

- A, B, and C belong to the original `main` history.
- D and E belong to the other branch.
- F is the merge commit.

A merge commit normally has two parents: C and E.

### 1.3 How Git Performs a Merge

For a typical three-way merge, Git:

1. Finds the common ancestor (merge base) of the two branches.
2. Compares the changes made on both branches since that ancestor.
3. Combines the changes.
4. Creates a merge commit when necessary.

If conflicting changes are found, Git requires you to resolve the merge conflicts before completing the merge.

---

## 2. Viewing Merge History

Git provides useful flags to visualize the commit history.

Run:

```bash
git log --oneline --graph --all
```

This displays the commit history in a compact graphical representation.

For additional information, use:

```bash
git log --oneline --decorate --graph --parents
```

### Understanding the Output

- `--oneline`: Displays each commit in a single line.
- `--decorate`: Displays branch names and references.
- `--graph`: Displays an ASCII representation of the commit history.
- `--parents`: Displays the parent commit hashes.
- `--all`: Shows commits reachable from all references.

Each asterisk (`*`) represents a commit.

Multiple commit hashes on a line indicate the commit and its parent commit or commits.

---

## 3. Fast-Forward Merge

A fast-forward merge happens when the target branch is directly behind the branch being merged.

Consider the following history:

```text
        C    feature_1
       /
A - B        main
```

Here, `feature_1` contains all commits from `main` plus an additional commit C.

Switch to `main`:

```bash
git switch main
```

Merge the feature branch:

```bash
git merge feature_1
```

Since `main` has no additional commits that are missing from `feature_1`, Git can simply move the `main` pointer forward.

The resulting history becomes:

```text
A - B - C    main
        ^
        feature_1
```

No additional merge commit is required.

### 3.1 Common Branching Workflow

A typical feature development workflow looks like this:

1. Create a new branch for a feature.
2. Make the required changes.
3. Test the changes.
4. Merge the feature branch into `main`.
5. Delete the feature branch.

Delete a merged branch using:

```bash
git branch -d feature_1
```

Repeat the process for the next feature.

---

## 4. Git Rebase

Rebase is another way to integrate changes from one branch into another.

Unlike a traditional merge, rebase replays commits on top of another branch.

Consider a situation where `main` receives new commits after you created your feature branch.

Instead of merging `main` into your feature branch, you can rebase your feature branch onto `main`.

### 4.1 Rebase Example

Suppose you are working on a branch named `jdsl`, and the `main` branch has received new changes.

While on the `jdsl` branch, run:

```bash
git rebase main
```

Git performs the following operations:

1. Finds the common ancestor between `jdsl` and `main`.
2. Identifies the commits that exist on `jdsl` but not on `main`.
3. Replays those commits, one at a time, on top of the latest `main` commit.
4. Updates the `jdsl` branch to point to the newly created commit history.

The `main` branch remains unchanged.

### 4.2 Merge vs Rebase

| Merge | Rebase |
|---|---|
| Combines branch histories | Replays commits on top of another branch |
| Can create merge commits | Usually creates a linear history |
| Preserves the original branch structure | Rewrites commit history |
| Useful when preserving merge history matters | Useful for maintaining a cleaner history |

### 4.3 When to Use Merge or Rebase

Both merge and rebase are useful tools.

**Advantages of Merge:**

- Preserves the actual history of branch integration.
- Shows when different branches were combined.
- Does not rewrite existing commits.

**Advantages of Rebase:**

- Maintains a linear commit history.
- Makes the history easier to read.
- Avoids unnecessary merge commits.

### Important: Never Rebase Shared Public Branches

Avoid rebasing branches such as `main` that other developers are already using.

Rebasing changes commit history and creates new commit hashes. This can cause synchronization problems for other developers.

Rebasing your own feature branch is generally safe, provided you understand the effects of rewriting history.


# Chapter 6: Git Reset

## 1. Understanding Git Reset

One of the major advantages of Git is the ability to undo changes.

The `git reset` command can be used to move the current branch to a previous commit and optionally modify the staging area and working directory.

Git provides three commonly used reset modes:

- `--soft`
- `--mixed` (default)
- `--hard`

---

## 2. Git Reset Soft

The `--soft` option moves the current branch pointer to a specified commit without modifying the staging area or working directory.

### Syntax

```bash
git reset --soft <commit_hash>
```

Example:

```bash
git reset --soft HEAD~1
```

This moves the current branch back by one commit.

The changes from the undone commit remain staged.

### When to Use Soft Reset

Use `--soft` when:

- You want to undo your last commit.
- You want to keep the changes.
- You want to make additional modifications before committing again.

---

## 3. Git Reset Mixed

The `--mixed` option is the default reset mode.

It moves the current branch pointer and resets the staging area, but it does not discard changes from the working directory.

### Syntax

```bash
git reset --mixed <commit_hash>
```

Example:

```bash
git reset --mixed HEAD~1
```

After this operation:

- The previous commit is undone.
- Changes are removed from the staging area.
- The actual file modifications remain in your working directory.

You can stage and commit these changes again whenever required.

---

## 4. Git Reset Hard

The `--hard` option resets the current branch, staging area, and working directory to match the specified commit.

### Syntax

```bash
git reset --hard <commit_hash>
```

Example:

```bash
git reset --hard HEAD~1
```

After this operation:

- The current branch points to the specified commit.
- Staged changes are discarded.
- Uncommitted working directory changes are discarded.

### Important: Be Careful with Hard Reset

`git reset --hard` is a potentially destructive command.

Changes that were not committed can be permanently lost.

Although committed objects may sometimes be recoverable through Git's reflog or object database, you should never depend on recovery being possible.

Always check your repository status before using this command.

---

## 5. Reset to a Specific Commit

You can reset your repository to any specific commit by providing its hash.

Example:

```bash
git reset --hard a1b2c3d
```

This moves the current branch to the specified commit and makes the staging area and working directory match it.

Changes after that commit will no longer be part of the current branch history.

---

## 6. Quick Comparison of Reset Modes

| Reset Mode | Branch | Staging Area | Working Directory |
|---|---|---|---|
| `--soft` | Reset | Unchanged | Unchanged |
| `--mixed` | Reset | Reset | Unchanged |
| `--hard` | Reset | Reset | Reset |

### Quick Reference

```bash
# Undo the last commit but keep changes staged
git reset --soft HEAD~1

# Undo the last commit and unstage changes
git reset --mixed HEAD~1

# Undo the last commit and discard local changes
git reset --hard HEAD~1
```

---

# Chapter 7: Git Remote

## 1. Understanding Git Remotes

Git is a distributed version control system.

This means developers can maintain their own local repositories while sharing changes with other repositories.

A **remote** is a reference to another Git repository, usually hosted on a remote server.

For example:

- Your local repository exists on your computer.
- A remote repository may exist on GitHub.
- Other developers can maintain their own local copies.

Git does not require a central repository. However, teams often use GitHub as the shared source of truth for their projects.

---

## 2. Adding a Remote

Another repository connected to your local repository is called a remote.

The most common remote name is `origin`.

This is a naming convention, not a special Git keyword.

### Syntax

```bash
git remote add <name> <uri>
```

Example:

```bash
git remote add origin https://github.com/username/webflyx.git
```

Here:

- `origin` is the remote name.
- The URL points to the remote repository.

### 2.1 View Configured Remotes

To list all configured remotes:

```bash
git remote
```

To display remote names and their URLs:

```bash
git remote -v
```

---

## 3. Git Fetch

Adding a remote does not automatically download its repository information.

To retrieve information from the remote repository, use `git fetch`.

```bash
git fetch
```

To fetch from a specific remote:

```bash
git fetch origin
```

### What Does Fetch Do?

`git fetch` downloads new commits and references from the remote repository.

However, it does not automatically merge those changes into your current local branch.

It updates remote-tracking references such as:

```text
origin/main
origin/feature
```

**Important:** Fetching updates repository metadata and objects, but it does not automatically update the files in your working directory.

---

## 4. Viewing Remote Commit History

You can inspect the commit history of a remote-tracking branch using `git log`.

### Syntax

```bash
git log <remote>/<branch>
```

Example:

```bash
git log origin/main
```

To view the commits of a branch named `primeagen` on the `origin` remote:

```bash
git log origin/primeagen
```

---

## 5. Merging Remote Changes

Just as you can merge branches within a local repository, you can merge remote-tracking branches into your local branches.

### Syntax

```bash
git merge <remote>/<branch>
```

Example:

```bash
git switch main
git merge origin/primeagen
```

This merges the commits from `origin/primeagen` into your local `main` branch.

**Note:** Make sure you are on the intended target branch before running the merge command.

# Chapter 8: GitHub and Collaboration

## 1. Understanding GitHub

GitHub is one of the most popular platforms for hosting Git repositories online.

It provides a place to store, share, and collaborate on code.

### Why Use GitHub?

GitHub serves several important purposes:

- **Backup:** Keeps a remote copy of your code in case something happens to your computer.
- **Collaboration:** Allows developers to work together on the same project.
- **Portfolio:** Provides a public platform to showcase your coding projects.
- **Code Review:** Allows developers to review and discuss proposed changes.

---

## 2. Git and GitHub Are Different

Git and GitHub are not the same thing.

| Git | GitHub |
|---|---|
| Version control system | Hosting and collaboration platform |
| Runs locally on your computer | Primarily accessed through the internet |
| Tracks changes and commit history | Hosts remote Git repositories |
| Works without GitHub | Uses Git to manage repositories |

GitHub makes it easy to host remote repositories, but Git itself does not depend on GitHub.

---

## 3. Git Push

The `git push` command sends local commits to a remote repository.

For example, to push your local `main` branch to the `main` branch on the `origin` remote:

```bash id="h8v5jz"
git push origin main
```

Here:

- `origin` is the remote repository.
- `main` is the local branch being pushed.

### 3.1 Push to a Different Remote Branch

You can push a local branch to a remote branch with a different name.

**Syntax:**

```bash id="1b7x3c"
git push <remote> <local_branch>:<remote_branch>
```

Example:

```bash id="x9n2kv"
git push origin feature:development
```

This pushes your local `feature` branch to the remote `development` branch.

### 3.2 Delete a Remote Branch

To delete a remote branch, use:

```bash id="f3m8qz"
git push origin --delete <branch_name>
```

Example:

```bash id="k5w2jd"
git push origin --delete feature
```

The older equivalent syntax is:

```bash id="v6p1nx"
git push origin :feature
```

---

## 4. Git Pull

Fetching retrieves remote commits and references, but it does not automatically integrate those changes into your current branch.

To fetch and integrate remote changes, use `git pull`.

**Syntax:**

```bash id="c4y7mw"
git pull [<remote> <branch>]
```

Example:

```bash id="q8r3fz"
git pull origin main
```

This fetches changes from the remote `main` branch and integrates them into your current branch.

If no remote and branch are provided, Git uses the configured upstream branch when available.

**Note:** Depending on your configuration, `git pull` can integrate changes using merge or rebase.

---

## 5. Pull Requests

Imagine a team where every developer directly pushes their changes to the `main` branch.

This can quickly become difficult to manage because unreviewed changes may introduce bugs or break existing functionality.

To solve this problem, developers use **Pull Requests (PRs)**.

### What Is a Pull Request?

A pull request is a way to propose changes from one branch into another branch.

It allows team members and maintainers to:

- Review proposed code changes.
- Discuss implementation details.
- Suggest improvements.
- Identify bugs.
- Approve changes before merging.

Once approved, the pull request can be merged into the target branch.

---

## 6. Git Workflow

Most everyday Git operations involve a relatively small set of commands.

### 6.1 Solo Development Workflow

When working independently, you may use a single branch such as `main`.

A typical workflow:

1. Make changes to your project files.
2. Stage the changes.
3. Commit the changes.
4. Push the commits to GitHub.

Commands:

```bash id="z2c6vt"
git add .
git commit -m "Describe the changes"
git push origin main
```

You can use `git add <files>` instead of `git add .` when you only want to stage specific files.

Keeping your projects on GitHub also provides a remote backup and makes it easier to continue working from another computer.

### 6.2 Configure Rebase on Pull

If you prefer maintaining a linear commit history, you can configure Git to rebase by default when pulling.

```bash id="m7x4qp"
git config set --global pull.rebase true
```

This setting applies to your repositories globally unless overridden by a repository-specific configuration.

### 6.3 Team Development Workflow

When working with a team, using feature branches and pull requests is a common approach.

**Step 1: Update Your Local Main Branch**

```bash id="n5j8wd"
git switch main
git pull origin main
```

**Step 2: Create a New Feature Branch**

```bash id="p3v6yk"
git switch -c <branch_name>
```

**Step 3: Make Your Changes**

Modify the required project files.

**Step 4: Stage Your Changes**

```bash id="w8q2fz"
git add .
```

**Step 5: Commit Your Changes**

```bash id="a4m9rx"
git commit -m "Describe the changes"
```

**Step 6: Push Your Feature Branch**

```bash id="j6t3kp"
git push -u origin <branch_name>
```

The `-u` flag sets the upstream branch, making future pushes and pulls easier.

**Step 7: Create a Pull Request**

Open GitHub and create a pull request from your feature branch into `main`.

**Step 8: Request a Code Review**

Ask a team member to review your changes.

**Step 9: Merge the Pull Request**

Once approved, merge the pull request into `main`.

**Step 10: Delete the Feature Branch**

After merging, delete the feature branch if it is no longer required.

Repeat the process for your next feature.


# Chapter 9: Gitignore

## 1. Understanding .gitignore

Sometimes a project contains files that you do not want Git to track.

For example:

- Environment files containing private keys.
- Dependency directories.
- Generated files.
- Local editor configuration.
- Temporary files.

A `.gitignore` file tells Git which untracked files and directories to ignore.

### 1.1 Create a .gitignore File

Create a file named `.gitignore` in the root directory of your repository.

```bash
touch .gitignore
```

Add the following patterns:

```gitignore
node_modules/
.env
```

In this example:

- `node_modules/` ignores the Node.js dependency directory.
- `.env` ignores environment configuration files.

**Important:** `.gitignore` prevents matching untracked files from being added to Git. It does not automatically stop tracking files that have already been committed.

---

## 2. Nested .gitignore Files

A `.gitignore` file does not necessarily need to be located at the root of your project.

You can have multiple `.gitignore` files in different directories.

A nested `.gitignore` file applies to the directory containing it and its subdirectories.

Consider the following project structure:

```text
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

### 2.1 Nested .gitignore Contents

Inside `src/assets/.gitignore`:

```gitignore
onlydevs.png
main.py
```

Inside the root `.gitignore`:

```gitignore
venv/bin/activate
```

The nested `.gitignore` controls matching paths within `src/assets/`, while the root `.gitignore` applies to the repository.

**Note:** A pattern in a nested `.gitignore` is interpreted relative to that `.gitignore` file.

---

## 3. Gitignore Patterns

Gitignore supports different patterns, making it possible to ignore files based on their names, extensions, and locations.

### 3.1 Wildcards

The `*` character matches any number of characters except a slash (`/`).

For example, to ignore all `.txt` files:

```gitignore
*.txt
```

This ignores files such as:

```text
princess_diaries.txt
contacts/your_mom.txt
```

### 3.2 Rooted Patterns

Patterns starting with `/` are anchored to the directory containing the `.gitignore` file.

Example:

```gitignore
/main.py
```

This ignores:

```text
/main.py
```

But does not ignore:

```text
/src/main.py
```

### 3.3 Negation

You can exclude a file from an ignore pattern by prefixing its name with `!`.

For example:

```gitignore
*.txt
!/important.txt
```

This ignores all `.txt` files except the root-level `important.txt`.

The following files would behave differently:

```text
important.txt                   Not ignored
self_affirmations/important.txt Ignored
```

**Note:** Git cannot re-include a file if its parent directory is excluded by an ignore rule, unless the relevant parent directories are also re-included.

### 3.4 Comments

You can add comments to `.gitignore` by starting a line with `#`.

Example:

```gitignore
# Ignore all text files
*.txt

# Ignore dependency directories
node_modules/
```

Comments are useful when working with complex ignore rules or collaborating with other developers.

### 3.5 Order Matters

The order of patterns can affect which rules apply.

Example:

```gitignore
temp/*
!temp/instructions.md
```

This ignores everything inside the `temp/` directory except `instructions.md`.

---

## 4. What Should You Ignore?

Here are some general rules for deciding which files should be excluded from Git tracking:

- **Generated Files:** Compiled code, build output, and minified files.
- **Dependencies:** Directories such as `node_modules/`, `venv/`, and other package directories.
- **Personal Settings:** Local editor configurations and personal development settings.
- **Sensitive Information:** `.env` files, passwords, API keys, and private credentials.
- **Temporary Files:** Logs, caches, and temporary files.

### 4.1 Stop Tracking an Already Tracked File

Adding a file to `.gitignore` does not remove it from Git if it is already tracked.

For example, if `advert.html` has already been staged or committed, adding it to `.gitignore` will not automatically stop Git from tracking it.

To remove it from Git tracking while keeping the local file, run:

```bash
git rm --cached advert.html
```

Then commit the change:

```bash
git add .gitignore
git commit -m "Stop tracking advert.html"
```

The file will remain on your computer but will no longer be tracked by Git.

---

## 5. Useful Git Commands

### 5.1 Amend the Last Commit

```bash
git commit --amend
```

Opens the commit message editor so you can modify the most recent commit message.

You can also directly provide a new message:

```bash
git commit --amend -m "Updated commit message"
```

### 5.2 Undo the Last Commit Using Soft Reset

```bash
git reset --soft HEAD~1
```

This moves the current branch back by one commit while keeping the changes from that commit staged.

### 5.3 Rebase After Resolving Conflicts

During an interactive rebase or regular rebase, if a conflict occurs:

1. Resolve the conflicting files.
2. Stage the resolved files.
3. Continue the rebase.

```bash
git add .
git rebase --continue
```

**Important:** If you have already created an additional commit while resolving a rebase conflict, inspect your repository state before attempting a reset. The correct recovery command depends on the current rebase state.


# Chapter 10: Forking

## 1. Understanding Git Fork

A fork is a personal copy of another user's repository.

Forking allows you to experiment with changes and contribute to open-source projects without directly modifying the original repository.

For example, if you want to contribute to an open-source project, you can fork its repository into your own GitHub account.

You can then make changes independently and propose them to the original project through a pull request.

---

## 2. Fork and Clone a Repository

The typical process begins with forking a repository on GitHub.

After forking, clone your fork to your local computer.

### Syntax

```bash id="f1j7kx"
git clone <github_link>
```

Example:

```bash id="p5w3qn"
git clone https://github.com/your_username/project.git
```

This creates a local copy of your fork.

---

## 3. Creating a Pull Request from a Fork

When contributing to someone else's repository, the following workflow is commonly used.

### Step 1: Fork the Original Repository

Open the original GitHub repository and click the **Fork** option.

This creates a copy of the repository under your GitHub account.

### Step 2: Clone Your Fork

Clone your fork to your local machine:

```bash id="x6q9mr"
git clone <your_fork_url>
```

Navigate into the project:

```bash id="k4t2vz"
cd <repository_name>
```

### Step 3: Add the Original Repository as Upstream

When you clone your fork, the default remote is usually named `origin`.

You should add another remote named `upstream` that points to the original repository.

```bash id="m8y3jw"
git remote add upstream <original_repository_url>
```

Now you have two remotes:

| Remote | Purpose |
|---|---|
| `origin` | Your fork on GitHub |
| `upstream` | Original repository |

Verify the remotes:

```bash id="q2n5hc"
git remote -v
```

### Step 4: Create a Feature Branch

Create a new branch for your contribution:

```bash id="v7p4zx"
git switch -c your_feature
```

Avoid making your changes directly on the `main` branch.

### Step 5: Make Changes

Modify the required files and test your implementation.

### Step 6: Stage and Commit Changes

```bash id="b9w2fk"
git add .
git commit -m "Describe your changes"
```

### Step 7: Push Your Feature Branch

Push the feature branch to your fork:

```bash id="j3r6ym"
git push -u origin your_feature
```

### Step 8: Create a Pull Request

Open your fork on GitHub and create a pull request.

The pull request should have:

```text id="c5z8nw"
Base repository: original_owner/repository
Base branch:     main

Head repository: your_username/repository
Compare branch:  your_feature
```

This proposes merging your changes into the original repository.

---

## 4. Keeping Your Fork Updated

The original repository may receive new commits while you are working on your contribution.

Since you added the original repository as `upstream`, you can fetch its latest changes.

```bash id="h7k2qp"
git fetch upstream
```

To update your local `main` branch with the latest upstream changes:

```bash id="n4v9sx"
git switch main
git merge upstream/main
```

Alternatively, you can use rebase:

```bash id="w6m3yr"
git switch main
git rebase upstream/main
```

After updating your local branch, push the changes to your fork:

```bash id="a8t5jc"
git push origin main
```

This keeps your fork synchronized with the original repository.

---

## 5. Deleting a Local Feature Branch

After your pull request has been merged, you generally no longer need the feature branch.

First, switch to another branch:

```bash id="z2p7mv"
git switch main
```

Delete your local feature branch:

```bash id="r5k9wd"
git branch -d your_feature
```

If Git refuses to delete the branch because it has unmerged changes, and you are certain you no longer need those changes, you can force-delete it:

```bash id="t3x6qn"
git branch -D your_feature
```

The `-D` flag is shorthand for `--delete --force`.

**Important:** Force deletion can discard commits that are not merged into another branch. Make sure you no longer need them before using it.

---

## 6. Complete Open-Source Contribution Workflow

Here is a quick overview of the complete process:

1. Fork the original repository on GitHub.
2. Clone your fork to your local machine.
3. Add the original repository as `upstream`.
4. Create a new feature branch.
5. Make the required changes.
6. Stage and commit your changes.
7. Push the feature branch to your fork.
8. Open a pull request against the original repository.
9. Address review comments and make additional changes if required.
10. Wait for approval and merge.
11. Switch back to `main`.
12. Delete the local feature branch.

This is one of the most common workflows used when contributing to open-source projects.

---

# Git Commands: Quick Revision

| Command | Purpose |
|---|---|
| `git config get <key>` | Retrieve a configuration value |
| `git config unset <key>` | Remove a configuration value |
| `git config unset --all <key>` | Remove all matching configuration values |
| `git config remove-section <section>` | Remove a configuration section |
| `git branch` | List local branches |
| `git branch -m <old> <new>` | Rename a branch |
| `git switch -c <branch>` | Create and switch to a branch |
| `git switch <branch>` | Switch branches |
| `git merge <branch>` | Merge another branch |
| `git rebase <branch>` | Rebase current branch onto another branch |
| `git log --graph --oneline --all` | Visualize commit history |
| `git reset --soft HEAD~1` | Undo the last commit and keep changes staged |
| `git reset --mixed HEAD~1` | Undo the last commit and unstage changes |
| `git reset --hard HEAD~1` | Reset and discard local changes |
| `git remote -v` | List remote repositories |
| `git remote add <name> <url>` | Add a remote repository |
| `git fetch` | Download remote updates |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Upload local commits |
| `git rm --cached <file>` | Stop tracking a file while keeping it locally |
| `git clone <url>` | Clone a repository |
| `git branch -d <branch>` | Delete a merged local branch |
| `git branch -D <branch>` | Force-delete a local branch |

---


# Chapter 11: HEAD

## 1. Understanding HEAD

In Git, `HEAD` is a special reference that points to the commit or branch you are currently working on.

Branches are references to commits, and `HEAD` normally points to the branch you are currently on.

For example, if you are working on the `main` branch, `HEAD` points to `main`, which in turn points to the latest commit on that branch.

You can manually check what `HEAD` is pointing to from the root of your repository:

```bash
cat .git/HEAD
```

You might see an output similar to:

```text
ref: refs/heads/main
```

This means that `HEAD` is pointing to the `main` branch.

When you switch to another branch, Git updates `HEAD` to point to that branch.

### Detached HEAD

Normally, `HEAD` points to a branch. However, you can also make it point directly to a commit.

This is called a **detached HEAD** state.

For example:

```bash
git checkout <commit-hash>
```

In this state, you are no longer working on a branch. If you make new commits, they will not automatically belong to a named branch.

To return to a branch:

```bash
git switch main
```

---

## 2. Reflog

The `git reflog` command stands for **reference log**.

It records changes to references such as `HEAD` and branch references over time.

Unlike `git log`, which displays the commit history reachable from a branch or reference, `git reflog` shows where references have pointed in the past.

This makes reflog especially useful when you accidentally:
- Delete a branch.
- Reset a branch to an earlier commit.
- Switch branches and lose track of a previous commit.
- Move a branch reference unintentionally.

Run:

```bash
git reflog
```

Example output:

```text
a1b2c3d HEAD@{0}: commit: Add login feature
e4f5g6h HEAD@{1}: checkout: moving from feature to main
i7j8k9l HEAD@{2}: commit: Fix authentication
```

### Understanding HEAD@{n}

Reflog uses a relative notation to identify previous positions of a reference.

| Reference | Meaning |
|---|---|
| `HEAD@{0}` | Where HEAD is now |
| `HEAD@{1}` | Where HEAD was one move ago |
| `HEAD@{2}` | Where HEAD was two moves ago |
| `HEAD@{3}` | Where HEAD was three moves ago |

You can also inspect a particular reflog entry:

```bash
git show HEAD@{1}
```

**Important:** Reflog is local to your repository. It is not shared with remote repositories and its entries are subject to expiration and cleanup.

---

# Chapter 12: Recovering a Deleted Commit or Branch

## 1. Understanding the Problem

Imagine the following situation:

1. You shipped a bug to production through the `main` branch.
2. You created a new branch called `fix-bug`.
3. You fixed the bug and committed the changes.
4. You switched back to `main`.
5. You accidentally deleted the `fix-bug` branch.

The branch reference is gone, but does that mean the commit is permanently lost?

Not necessarily!

Remember that Git's reflog keeps track of where references have pointed over time.

Even if a branch is deleted, its commits may still be recoverable through the reflog, as long as they have not been removed by Git's cleanup process.

---

## 2. Find the Deleted Commit Using Reflog

First, inspect the reflog:

```bash
git reflog
```

Look for the commit that contained your bug fix.

Example:

```text
a1b2c3d HEAD@{0}: checkout: moving from fix-bug to main
e4f5g6h HEAD@{1}: commit: Fix production bug
i7j8k9l HEAD@{2}: checkout: moving from main to fix-bug
```

In this example, the commit `e4f5g6h` contains the bug fix.

You can inspect it using:

```bash
git show e4f5g6h
```

---

## 3. Recover the Deleted Branch

Once you have identified the correct commit, create a new branch pointing to it:

```bash
git switch -c fix-bug e4f5g6h
```

Alternatively, use:

```bash
git branch fix-bug e4f5g6h
git switch fix-bug
```

Your deleted branch has now been recreated, pointing to the recovered commit.

**Note:** Replace the example commit hash with the actual commit hash found in your reflog.

---

## 4. Using a Commitish

Git commands often accept an argument called a **commitish**.

A commitish is a reference or expression that identifies a commit.

Examples include:

- Branch names: `main`, `feature`
- Tags: `v1.0.0`
- Commit hashes: `a1b2c3d`
- HEAD references: `HEAD`, `HEAD~1`, `HEAD@{1}`

For example, the `git merge` command accepts a commitish:

```bash
git merge <commitish>
```

This means you can merge a previous reflog entry directly:

```bash
git merge HEAD@{1}
```

However, merging a previous commit and recovering a deleted branch are different operations.

If your goal is to recover the deleted branch, prefer creating a new branch from the recovered commit:

```bash
git switch -c fix-bug HEAD@{1}
```

Make sure `HEAD@{1}` identifies the intended commit before running the command.

---

**Key takeaway:** Deleting a branch does not immediately delete the commits it referenced. Git reflog can help you locate those commits and recover them by creating a new branch.


# Chapter 13: Merge Conflicts

## 1. Understanding Merge Conflicts

Working with Git is straightforward when developers modify different lines of code. However, things become complicated when two branches modify the same lines independently.

A **merge conflict** occurs when Git cannot automatically decide which changes to keep while merging two branches.

For example, consider the following commit history:

```text
      C  feature
     /
A -- B  main
```

The `main` branch contains:

```go
package main

func isNice(num int) bool {
    return num == 69 // Commit B changed this line
}
```

The `feature` branch contains:

```go
package main

func isNice(num int) bool {
    return num == 420 // Commit C changed this line
}
```

If we merge `feature` into `main`, Git detects that both branches independently modified the same line.

Since Git cannot determine which change is correct, it reports a merge conflict.

**Important:** A conflict generally occurs when two independent changes modify overlapping parts of a file. If one commit modifies a line and a later commit modifies that same line, Git can usually handle it automatically because the changes are part of the same history.

---

## 2. Resolving Merge Conflicts

Consider the following situation:

- Another developer adds new customer data to `main` (commit D).
- You are working on your own customer data in the `add_customers` branch (commit C).
- Both developers modify the same section of `customers/all.csv`.

Since the other developer's changes reached `main` first, you need to incorporate those changes into your branch and resolve the conflict.

### Step 1: Switch to Your Branch

```bash
git switch add_customers
```

### Step 2: Merge Main Into Your Branch

```bash
git merge main
```

Git may display an error similar to:

```text
Automatic merge failed; fix conflicts and then commit the result.
```

This means Git found conflicting changes that require manual resolution.

### Step 3: Check the Conflict Status

Run:

```bash
git status
```

You may see:

```text
You have unmerged paths.
  (fix conflicts and run "git commit")
```

Git identifies the files that contain conflicts.

### Step 4: Open the Conflicted File

Open `customers/all.csv` in your editor.

You may see something like:

```csv
first_name,last_name,company,title
<<<<<<< HEAD
karson,yummy,intercooler,ceo
=======
jayson,gross,htmz,contributor
>>>>>>> main
```

These are called **conflict markers**.

Understanding the markers:

- `<<<<<<< HEAD`: Beginning of the current branch's changes.
- `=======`: Separates the two conflicting versions.
- `>>>>>>> main`: End of the changes coming from the `main` branch.

In this example:

- The section between `<<<<<<< HEAD` and `=======` belongs to your current branch (`add_customers`).
- The section between `=======` and `>>>>>>> main` belongs to the branch being merged (`main`).

Your editor may highlight these sections automatically.

### Step 5: Manually Resolve the Conflict

In many situations, you may want to keep one change and discard the other.

However, in this example, we want to keep both customer records.

Remove the conflict markers and leave the file like this:

```csv
first_name,last_name,company,title
karson,yummy,intercooler,ceo
jayson,gross,htmz,contributor
```

Save the file.

### Step 6: Stage and Commit the Resolution

After resolving all conflicts, stage the changes:

```bash
git add .
```

Then create a commit:

```bash
git commit -m "D: resolve customer data conflict"
```

This tells Git that the conflicts have been resolved and completes the merge.

**Note:** You may have multiple conflicting files or multiple conflict sections within a single file. Make sure all conflicts are resolved before committing.

---

## 3. Resetting a Merge Commit

Suppose you realize that you were never supposed to add your customer record to `customers/all.csv`.

You want to undo the merge and resolve the conflict differently.

Since we are working on the `add_customers` branch, we can reset it to the previous commit (commit C).

Run:

```bash
git reset --hard HEAD~1
```

This moves the current branch back by one commit and resets the working directory and staging area.

**Warning:** `--hard` discards uncommitted changes. Use it only when you are sure you do not need those changes.

Now try merging `main` into `add_customers` again:

```bash
git merge main
```

This time, resolve the conflict by keeping only the changes from `main` and discarding the conflicting customer record from your branch.

Remember, we do not want to discard all changes from `add_customers`. The branch also contains the `orgs/partners.txt` file, which we want to keep.

After resolving the conflict:

```bash
git add .
git commit -m "E: resolve customer data conflict"
```

---

## 4. Understanding Ours and Theirs

During a merge conflict, Git uses two terms to identify the conflicting versions.

- **Ours:** The version from the branch you are currently on.
- **Theirs:** The version from the branch you are merging into your current branch.

For example:

```bash
# You are currently on the main branch
git merge feature
```

In this case:

- `ours` refers to `main`.
- `theirs` refers to `feature`.

This distinction is important when resolving conflicts using Git commands or your code editor.

---

## 5. Resolving Multiple Conflicts

So far, we have dealt with individual conflicts. In real-world projects, you may encounter multiple conflicts across several files.

Git provides commands to accept one side of a conflict for an entire file.

### Accept Ours

Keeps the version of the file from your current branch:

```bash
git checkout --ours path/to/file
```

### Accept Theirs

Keeps the version of the file from the branch being merged:

```bash
git checkout --theirs path/to/file
```

After choosing a version, stage the resolved file:

```bash
git add path/to/file
```

Repeat the process for other conflicted files.

**Important:** These commands replace the entire file with the selected version. If you need to preserve changes from both sides, resolve the conflict manually instead.

---

# Chapter 14: Rebase Conflicts

## 1. Understanding Rebase Conflicts

Rebasing can feel more complicated than merging because it rewrites Git history.

If you are not careful, you can lose changes or create problems for other developers working on the same branch.

However, understanding how rebase works makes conflict resolution much easier.

Consider a branch named `banned` that needs to be rebased onto `main`.

Switch to the branch:

```bash
git switch banned
```

Start the rebase:

```bash
git rebase main
```

This rewrites the history of `banned` by replaying its commits on top of `main`.

**Important:** Avoid rebasing shared branches such as `main` because rewriting their history can disrupt other developers' work.

---

## 2. Understanding HEAD During a Rebase Conflict

You may notice something unusual when a rebase conflict occurs.

During a merge, `HEAD` generally remains associated with the branch you started on.

However, during a rebase, Git checks out the branch you are rebasing onto (`main`) and then replays your branch's commits on top of it.

This is why the meaning of `ours` and `theirs` can feel reversed during a rebase.

For example:

```bash
git switch banned
git rebase main
```

During a conflict:

- `ours` refers to the branch you are rebasing onto (`main`).
- `theirs` refers to the commit from your branch (`banned`) that Git is currently replaying.

In other words, during a rebase, `theirs` usually represents your feature branch's changes.

---

## 3. Detached HEAD During Rebase

Run:

```bash
git branch
```

You may see output similar to:

```text
* (no branch, rebasing banned)
  banned
  main
```

This happens because Git temporarily enters a detached HEAD state while replaying commits.

Git is not currently pointing to a normal branch. It is applying commits one by one before updating the branch reference.

Your branch is not lost. This is a temporary state during the rebase process.

---

## 4. Resolving Rebase Conflicts

When a conflict occurs, open the affected file and resolve the conflict manually.

You can also use your code editor's conflict-resolution options:

- **Accept Current Change:** Equivalent to `git checkout --ours`.
- **Accept Incoming Change:** Equivalent to `git checkout --theirs`.

Remember:

| Operation | Ours | Theirs |
|---|---|---|
| Merge | Current branch | Branch being merged |
| Rebase | Branch being rebased onto | Commit being replayed |

After resolving the conflict, stage the file:

```bash
git add .
```

Unlike a merge, you do not create a separate commit to finish resolving a rebase conflict.

Instead, continue the rebase:

```bash
git rebase --continue
```

Git will continue replaying the remaining commits.

If another conflict occurs, repeat the resolution process.

### Other Useful Rebase Commands

Abort the rebase and return to the state before it started:

```bash
git rebase --abort
```

Skip the current commit being replayed:

```bash
git rebase --skip
```

Use `--skip` only when you intentionally want to omit the changes introduced by that commit.

---

## 5. Accidentally Committing During a Rebase

During a merge conflict, we resolve the conflict by staging and committing the changes.

During a rebase conflict, we stage the changes and run `git rebase --continue`.

Sometimes, you might accidentally commit the resolution instead of continuing the rebase.

If this happens, you can undo the accidental commit while keeping the changes:

```bash
git reset --soft HEAD~1
```

The `--soft` flag moves HEAD back by one commit but keeps the changes staged.

You can then continue the rebase:

```bash
git rebase --continue
```

---

## 6. Understanding Why a Commit Disappears During Rebase

You might notice that a commit disappears from the branch history after resolving a rebase conflict.

Why does this happen?

Consider the following situation:

1. We started rebasing `banned` onto `main`.
2. Git began replaying the commits from `banned` on top of `main`.
3. During conflict resolution, we chose to keep the changes from `main` and discarded the changes introduced by a particular commit.
4. We continued the rebase.

Git recognized that the commit no longer introduced any changes and skipped it.

This is expected behavior.

If the changes from the original commit had been partially preserved, Git might have retained the commit in the rewritten history.

### Cleaning Up Branches

After completing the rebase and verifying the result, switch back to `main`:

```bash
git switch main
```

Delete the `banned` branch if it is no longer needed:

```bash
git branch -d banned
```

---

## 7. Reusing Conflict Resolutions with RERERE

A common complaint about rebasing is that you sometimes need to resolve the same conflicts repeatedly.

This is especially common when:
- You have a long-running feature branch.
- Multiple feature branches are regularly rebased onto `main`.
- The same conflicting changes appear in different branches.

Git provides a feature called **RERERE** to solve this problem.

RERERE stands for **Reuse Recorded Resolution**.

It allows Git to remember how you resolved a conflict and automatically apply the same resolution when it encounters an identical conflict again.

RERERE works with both merging and rebasing.

### Step 1: Enable RERERE

Run the following command inside your repository:

```bash
git config set --local rerere.enabled true
```

This enables RERERE for the current repository.

### Step 2: Rebase the Favs Branch

Switch to the `favs` branch and rebase it onto `main`:

```bash
git switch favs
git rebase main
```

You may see output similar to:

```text
Auto-merging customers/favs.md
CONFLICT (add/add): Merge conflict in customers/favs.md
error: could not apply ad9b194... K
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
Recorded preimage for 'customers/favs.md'
Could not apply ad9b194... K
```

Notice the following message:

```text
Recorded preimage for 'customers/favs.md'
```

This indicates that RERERE has recorded the conflicted file so it can remember the resolution.

### Step 3: Resolve the Conflict

Accept both changes in `customers/favs.md`.

The resulting file should look like this:

```markdown
# Favorite Customers

- Jesse Pinkman, Heisenberg's Assistant
- Walter White, Heisenberg, Chemist
```

Stage the resolved file:

```bash
git add .
```

Continue the rebase:

```bash
git rebase --continue
```

Git may open an editor to confirm the commit message.

Leave the original commit message unchanged, save the file, and close the editor.

You may see output similar to:

```text
Recorded resolution for 'customers/favs.md'.
[detached HEAD cbf38e9] K: add favorite customers
1 file changed, 1 insertion(+)
Successfully rebased and updated refs/heads/favs.
```

Notice this message:

```text
Recorded resolution for 'customers/favs.md'.
```

Git has remembered how you resolved the conflict.

### Step 4: Rebase Another Branch

Now switch to the `favs2` branch and rebase it onto `main`:

```bash
git switch favs2
git rebase main
```

You may see output similar to:

```text
Auto-merging customers/favs.md
CONFLICT (add/add): Merge conflict in customers/favs.md
error: could not apply ad9b194... K
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
Resolved 'customers/favs.md' using previous resolution.
Could not apply ad9b194... K
```

Notice:

```text
Resolved 'customers/favs.md' using previous resolution.
```

RERERE has automatically applied the resolution you previously recorded.

You do not need to manually resolve the same conflict again.

Stage the changes and continue:

```bash
git add .
git rebase --continue
```

Leave the commit message unchanged.

### Step 5: Clear the RERERE Cache

If you want to remove the recorded conflict resolutions and repeat the process, you can clear the RERERE cache:

```bash
rm -rf .git/rr-cache
```

**Warning:** This permanently removes the locally recorded RERERE resolutions for the repository. Use it only when you intentionally want to clear them.

---

# Chapter 15: Squashing

## 1. Understanding Squashing

Every development team has different standards and preferences for managing Git history.

Some teams require every pull request (PR) to contain a single commit, while others prefer multiple small, focused commits.

If you join a team that prefers a single commit per pull request, you should understand how to **squash commits**.

Even when a team does not require a single commit, squashing can help maintain a clean and readable commit history.

**Squashing** means combining the changes from multiple commits into a single commit.

For example, consider the following history:

```text
A -- B -- C -- D
```

After squashing commits B, C, and D, the history becomes:

```text
A -- BCD
```

The individual commits are replaced by one commit containing their combined changes.

---

## 2. How to Squash Commits

Squashing is commonly performed using Git's interactive rebase command.

To squash the last `n` commits, follow these steps.

### Step 1: Start an Interactive Rebase

```bash
git rebase -i HEAD~n
```

Replace `n` with the number of commits you want to squash.

For example, to squash the last three commits:

```bash
git rebase -i HEAD~3
```

### Step 2: Understand the Interactive Rebase Editor

Git opens your default text editor with a list of commits.

You will see something similar to:

```text
pick a1b2c3d Commit J
pick e4f5g6h Commit L
pick i7j8k9l Commit K
```

Change `pick` to `squash` for every commit except the first one:

```text
pick a1b2c3d Commit J
squash e4f5g6h Commit L
squash i7j8k9l Commit K
```

- `pick`: Keep the commit as it is.
- `squash`: Combine the commit with the previous commit and allow its commit message to be combined.

### Step 3: Save and Close the Editor

After saving and closing the editor, Git combines the selected commits.

It will open another editor where you can edit the final commit message.

Save and close the editor to complete the squash operation.

**Important:** The first commit must remain `pick`. The following commits should use `squash` or `s` to combine them into the first commit.

---

## 3. Understanding HEAD~n

The `-i` flag stands for **interactive**. It allows you to modify commit history before Git applies the changes.

`HEAD~n` is used to reference an ancestor of the current commit.

- `HEAD`: The current commit.
- `HEAD~1`: The parent of the current commit.
- `HEAD~2`: Two commits before the current commit.
- `HEAD~3`: Three commits before the current commit.

For example:

```bash
git rebase -i HEAD~3
```

This opens an interactive rebase for the last three commits.

---

## 4. Why Does Rebase Squash?

Remember, rebase works by replaying commits on top of another commit.

During an interactive rebase, we can change how those commits are applied.

By changing `pick` to `squash`, we tell Git to combine the changes and commit messages of multiple commits into one commit.

The result is a rewritten commit history containing a single commit instead of several individual commits.

---

## 5. Squashing the Last Three Commits

Suppose your branch contains the following commits:

```text
A -- B -- J -- L -- K
```

You need to squash commits J, L, and K into one new commit with the message:

```text
J: redacted
```

Squashing rewrites history, so you decide to perform this operation on a temporary branch called `temp_main` before replacing `main`.

### Step 1: Switch to temp_main

```bash
git switch temp_main
```

### Step 2: Start Interactive Rebase

```bash
git rebase -i HEAD~3
```

### Step 3: Update the Commit Instructions

Change the editor contents to:

```text
pick <J-commit-hash> J: original message
squash <L-commit-hash> L: original message
squash <K-commit-hash> K: original message
```

Save and close the editor.

### Step 4: Update the Final Commit Message

Git opens another editor containing the combined commit messages.

Remove the existing messages and use only:

```text
J: redacted
```

Save and close the editor.

### Step 5: Verify the Result

Check the commit history:

```bash
git log --oneline
```

Also inspect the changed files to make sure the expected changes are present.

Your history should now contain a single commit representing the combined changes from J, L, and K.

---

## 6. Replacing the Main Branch

Now that `temp_main` contains the desired commit history, you need to replace the existing `main` branch with it.

### Step 1: Delete the Main Branch

First, switch to another branch so that you are not currently using `main`.

```bash
git switch temp_main
```

Delete the old `main` branch:

```bash
git branch -D main
```

`-D` force-deletes the branch, even if Git considers it unmerged.

### Step 2: Rename temp_main to main

```bash
git branch -m main
```

This renames the current branch from `temp_main` to `main`.

### Step 3: Verify the Branches

```bash
git branch
```

Make sure:
- `main` exists.
- `temp_main` no longer exists.
- You are currently on `main`.

**Note:** Deleting and recreating a branch is not always necessary. In production repositories, prefer safer branch-management approaches and ensure you have a backup before rewriting important history.

---

## 7. Force Push

After squashing commits on `main`, your local history no longer matches the remote `main` branch on GitHub.

A normal push may be rejected because the remote branch contains commits that are no longer part of your rewritten local history.

Git provides the `--force` flag to overwrite the remote branch with your local branch.

```bash
git push origin main --force
```

This replaces the remote branch history with your local branch history.

### Safer Alternative: Force With Lease

Instead of using `--force`, prefer:

```bash
git push origin main --force-with-lease
```

`--force-with-lease` checks whether the remote branch has changed unexpectedly before overwriting it.

If another developer has pushed new commits since your last fetch, Git can reject the push rather than silently overwriting their work.

**Warning:** Force pushing a shared branch can disrupt other developers' work. Coordinate with your team before rewriting shared branch history.

---

## 8. Why Squashing Can Be Dangerous

Consider the following commit history:

```text
A -- B -- C -- D
```

After squashing:

```text
A -- ABCD
```

The individual commits B, C, and D are replaced by a single commit.

Although the combined changes are preserved, the individual checkpoints and their commit messages are no longer part of the rewritten branch history.

This means you lose the ability to inspect those individual commits through the normal history of that branch.

Therefore:
- Squash commits when you want a cleaner history.
- Avoid squashing commits that other developers are already using.
- Verify the final changes before force pushing.
- Keep a backup when rewriting important history.

---

## 9. Squashing Pull Requests

Squashing is commonly used when a team prefers one commit per pull request.

A typical workflow looks like this:

### Step 1: Create a Feature Branch

```bash
git switch main
git pull origin main
git switch -c feature/user-authentication
```

### Step 2: Work on the Feature

Make changes and create multiple commits as you work:

```bash
git add .
git commit -m "Add login form"

git add .
git commit -m "Add authentication validation"

git add .
git commit -m "Fix login error handling"
```

### Step 3: Squash the Commits

```bash
git rebase -i HEAD~3
```

Keep the first commit as `pick` and change the remaining commits to `squash`.

Save the editor and provide a meaningful final commit message.

### Step 4: Push the Feature Branch

```bash
git push -u origin feature/user-authentication
```

If you have already pushed the branch before squashing, use:

```bash
git push --force-with-lease
```

### Step 5: Create a Pull Request

Open a pull request from:

```text
feature/user-authentication → main
```

After the pull request is reviewed and approved, merge it into `main`.

**Note:** Some Git hosting platforms also provide a "Squash and merge" option. In that workflow, you can keep your individual commits on the feature branch and let the platform create a single commit when merging the pull request.

---

# Chapter 16: Stash

## 1. Understanding Git Stash

The `git stash` command temporarily saves changes from your working directory and staging area.

Think of it as a temporary storage space for unfinished work.

It allows you to save your current changes, return your working directory to the state of the latest commit, and work on something else without creating a commit.

For example:

- You are working on a feature.
- An urgent bug needs to be fixed.
- Your current changes are not ready to be committed.
- You can stash your changes, fix the bug, and restore your unfinished work later.

---

## 2. Stashing Changes

To stash your current changes:

```bash
git stash
```

Git saves your tracked changes and reverts your working directory to match the current `HEAD` commit.

You can now switch branches or work on another task.

**Note:** By default, `git stash` saves changes to tracked files. Untracked files are not included unless you use the appropriate option.

---

## 3. Listing Stashes

Git allows you to store multiple stashes.

To view all saved stashes:

```bash
git stash list
```

Example output:

```text
stash@{0}: WIP on main: a1b2c3d Add login form
stash@{1}: WIP on feature: e4f5g6h Update navbar
stash@{2}: WIP on main: i7j8k9l Fix validation
```

The most recent stash is stored at `stash@{0}`.

---

## 4. Restoring Stashed Changes

Git provides two main commands to restore stashed changes: `pop` and `apply`.

### Using git stash pop

```bash
git stash pop
```

The `pop` command:
1. Applies the most recent stash to your working directory.
2. Removes that stash from the stash list if the application succeeds.

It effectively restores your previously stashed work.

### Using git stash apply

```bash
git stash apply
```

The `apply` command restores the most recent stash but keeps it in the stash list.

You can also apply a specific stash:

```bash
git stash apply stash@{1}
```

Use `apply` when you want to restore the same stash multiple times or keep it as a backup.

---

## 5. Adding a Stash Message

You can provide a descriptive message when creating a stash.

```bash
git stash push -m "Work in progress: login feature"
```

This makes it easier to identify stashes later.

Check the stash list:

```bash
git stash list
```

Example:

```text
stash@{0}: On feature/auth: Work in progress: login feature
```

---

## 6. Removing Stashes

Git provides commands to remove saved stashes.

### Remove the Most Recent Stash

```bash
git stash drop
```

This removes the most recent stash without applying it.

### Remove a Specific Stash

```bash
git stash drop stash@{1}
```

### Remove All Stashes

```bash
git stash clear
```

**Warning:** `git stash clear` removes all stash entries. This operation can make your stashed work difficult to recover.

---

## 7. Stashing Untracked Files

By default, Git stash does not include untracked files.

To stash both tracked and untracked files:

```bash
git stash push -u -m "Save unfinished work"
```

The `-u` flag stands for `--include-untracked`.

To also include ignored files:

```bash
git stash push -a -m "Save all local work"
```

The `-a` flag stands for `--all`.

Be careful with `-a` because it also stashes ignored files, which may include build outputs or local configuration files.

---

## 8. Stash Workflow Example

Suppose you are working on a feature and suddenly need to fix an urgent bug.

### Step 1: Save Your Current Work

```bash
git stash push -m "WIP: user profile feature"
```

### Step 2: Switch to Main

```bash
git switch main
```

### Step 3: Fix the Bug

Make the necessary changes and commit them:

```bash
git add .
git commit -m "Fix production bug"
```

### Step 4: Return to Your Feature Branch

```bash
git switch feature/profile
```

### Step 5: Restore Your Previous Work

```bash
git stash pop
```

Your unfinished changes are restored, allowing you to continue working.

**Important:** Applying a stash can result in merge conflicts if the same files have changed since the stash was created. Resolve those conflicts manually before continuing.

---

# Chapter 17: Revert

## 1. Understanding Git Revert

Where `git reset` is a sledgehammer, `git revert` is a scalpel.

Both commands can undo changes, but they work differently.

A **revert** creates a new commit that applies the opposite changes of an existing commit.

It does not remove the original commit from history.

For example, consider the following commit history:

```text
A -- B -- C
```

Suppose commit C introduced a bug.

If you reset to B, you move the branch reference backward and remove C from the current branch history.

However, if you revert C, Git creates a new commit that undoes the changes introduced by C.

The history becomes:

```text
A -- B -- C -- D
```

Here:
- C is the original commit.
- D is the new revert commit.
- D reverses the changes introduced by C.

This preserves the history of both the original change and its removal.

---

## 2. Using Git Revert

To revert a commit, you first need its commit hash.

You can find it using:

```bash
git log
```

Example output:

```text
commit a1b2c3d
Author: Developer
Date: ...

    Add user authentication

commit e4f5g6h
Author: Developer
Date: ...

    Add login validation
```

Suppose you want to undo the commit that added login validation.

Run:

```bash
git revert e4f5g6h
```

Git creates a new commit that reverses the changes introduced by the specified commit.

Your default editor may open so you can confirm or modify the revert commit message.

Save and close the editor to complete the operation.

---

## 3. Reverting Without Opening an Editor

You can provide the commit message automatically using `--no-edit`:

```bash
git revert --no-edit <commit-hash>
```

This creates the revert commit using Git's default revert message without opening the editor.

---

## 4. Reverting Multiple Commits

You can revert more than one commit.

For example:

```bash
git revert <oldest-commit>..<newest-commit>
```

This reverts commits after the oldest commit up to and including the newest commit in the specified range.

Be careful with commit ranges and their order. Review the commits before reverting them.

---

## 5. Handling Revert Conflicts

A revert can also produce conflicts.

This can happen when later commits have modified the same lines that the original commit changed.

If a conflict occurs:

### Step 1: Check the Status

```bash
git status
```

### Step 2: Resolve the Conflicts

Open the conflicted files and manually resolve the changes.

### Step 3: Stage the Resolved Files

```bash
git add .
```

### Step 4: Continue the Revert

```bash
git revert --continue
```

If you want to cancel the revert operation:

```bash
git revert --abort
```

---

## 6. Reset vs Revert

Understanding the difference between `git reset` and `git revert` is important when working with production repositories.

| Feature | Git Reset | Git Revert |
|---|---|---|
| Purpose | Moves the current branch reference | Creates a new commit to undo changes |
| Original commit | Can remove it from the current branch history | Preserves it in history |
| History | Rewrites the current branch history | Maintains existing history |
| Best suited for | Local, unpublished changes | Shared and published changes |
| Collaboration safety | Risky on shared branches | Generally safer for shared branches |

**Important:** For changes that have already been pushed to a shared branch such as `main`, prefer `git revert` instead of rewriting history with `git reset`.

This keeps the commit history intact and allows other developers to pull the changes safely.


# Chapter 18: Diff

## 1. Understanding Git Diff

The `git diff` command shows the differences between files, commits, the working directory, and the staging area.

It is especially useful when you want to review your changes before staging or committing them.

For example, you can use it to:
- Check which lines have been modified.
- Review unstaged changes.
- Compare staged changes.
- Compare two commits.
- Review changes before creating a commit.

---

## 2. Common Git Diff Commands

### Compare Working Directory and Staging Area

```bash
# Show unstaged changes
git diff
```

This compares your working directory with the staging area (index).

It displays changes that have not yet been staged.

### Compare HEAD and Working Directory

```bash
# Show changes since the previous commit
git diff HEAD
```

This displays all changes since the current commit, including both staged and unstaged changes.

You can also compare the previous commit with your current state:

```bash
git diff HEAD~1
```

This shows the differences between the parent of the current commit and your current working directory.

### Compare Two Commits

```bash
git diff <commit-hash-1> <commit-hash-2>
```

This displays the differences between two commits.

For example:

```bash
git diff a1b2c3d e4f5g6h
```

### Compare Staging Area and Last Commit

```bash
git diff --cached
```

This shows the changes that have been staged but not yet committed.

You can also use:

```bash
git diff --staged
```

Both commands perform the same operation.

---

## 3. Understanding Git Diff Output

Consider the following command:

```bash
git diff
```

Example output:

```diff
diff --git a/app.js b/app.js
index 1234567..abcdefg 100644
--- a/app.js
+++ b/app.js
@@ -10,7 +10,7 @@
 function login() {
-    return false;
+    return true;
 }
```

Understanding the output:

- `---`: Represents the original version of the file.
- `+++`: Represents the modified version of the file.
- Lines starting with `-`: Lines removed from the original version.
- Lines starting with `+`: Lines added in the modified version.
- `@@`: Indicates the line range containing the changes.

---

## 4. Comparing Specific Files

You can also compare changes in a particular file instead of the entire repository.

```bash
# Show unstaged changes in a specific file
git diff -- app.js

# Show staged changes in a specific file
git diff --cached -- app.js

# Compare a file between two commits
git diff <commit-1> <commit-2> -- app.js
```

The `--` separator indicates that the arguments following it are file paths.

---

## 5. Revert vs Reset

Both `git reset` and `git revert` are used to undo changes, but they work differently.

### Git Reset

`git reset` moves the current branch reference to an earlier commit.

Depending on the option used, it can preserve or discard changes.

```bash
# Undo commits but keep changes staged
git reset --soft HEAD~1

# Undo commits and keep changes unstaged
git reset --mixed HEAD~1

# Undo commits and discard changes
git reset --hard HEAD~1
```

### Git Revert

`git revert` creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert <commit-hash>
```

The original commit remains in the history.

---

## 6. When to Use Reset

If you are working on your own feature branch and want to undo commits that have not been shared with others, `git reset` is often the appropriate choice.

For example, suppose you have made several commits while developing a feature and want to clean up the history before opening a pull request.

You can use interactive rebase or reset depending on the changes you want to make.

Use:
- `--soft` when you want to undo commits but keep changes staged.
- `--mixed` when you want to undo commits and keep changes unstaged.
- `--hard` when you want to discard commits and their associated working-tree changes.

**Warning:** Avoid using `git reset` to rewrite the history of shared branches such as `main`.

---

## 7. When to Use Revert

If you want to undo a change that has already been pushed to a shared branch, especially an older commit, `git revert` is generally the safer option.

It does not rewrite existing history.

Instead, it creates a new commit that reverses the previous changes.

This allows other developers to pull the changes without having to deal with rewritten branch history.

---

# Chapter 19: Cherry Pick

## 1. Understanding Git Cherry Pick

There are situations when you want to take a specific commit from another branch without merging or rebasing the entire branch.

The `git cherry-pick` command solves this problem.

**Cherry-picking** means applying the changes introduced by a specific commit to your current branch.

For example, consider the following commit history:

```text
          C1 -- C2 -- C3  feature
         /
A -- B ------------------ main
```

Suppose you only need the changes introduced by `C2` on `main`.

You do not want to merge the entire `feature` branch because it also contains other commits.

You can cherry-pick `C2` onto `main`.

The resulting history will look conceptually like this:

```text
          C1 -- C2 -- C3  feature
         /
A -- B ------------------ C2'  main
```

Notice that `C2'` is a new commit.

It contains the changes introduced by `C2`, but it has a different commit hash because it is created on a different parent commit.

---

## 2. How to Cherry Pick

Before cherry-picking, make sure your working tree is clean.

This means you should not have uncommitted changes that could interfere with the operation.

### Step 1: Identify the Commit

Find the commit you want to apply.

You can inspect the commit history of the branch containing the changes:

```bash
git log --oneline feature
```

Example output:

```text
a1b2c3d Add user authentication
e4f5g6h Fix login validation
i7j8k9l Update navbar
```

Copy the hash of the commit you want.

### Step 2: Switch to the Target Branch

Switch to the branch where you want to apply the commit.

For example:

```bash
git switch main
```

### Step 3: Cherry Pick the Commit

Run:

```bash
git cherry-pick <commit-hash>
```

For example:

```bash
git cherry-pick e4f5g6h
```

Git applies the changes introduced by that commit to your current branch and creates a new commit.

---

## 3. Cherry-Picking Multiple Commits

You can cherry-pick multiple commits by providing their hashes:

```bash
git cherry-pick <commit-hash-1> <commit-hash-2>
```

Git applies the commits in the order specified.

You can also cherry-pick a range of commits:

```bash
git cherry-pick <oldest-commit>^..<newest-commit>
```

The `^` includes the oldest commit in the range.

---

## 4. Handling Cherry-Pick Conflicts

A cherry-pick can produce conflicts if the changes being applied overlap with changes already present in your current branch.

If a conflict occurs, Git pauses the operation.

### Step 1: Check the Status

```bash
git status
```

### Step 2: Resolve the Conflicts

Open the conflicted files and manually resolve the conflicting changes.

### Step 3: Stage the Resolved Files

```bash
git add .
```

### Step 4: Continue the Cherry-Pick

```bash
git cherry-pick --continue
```

If you want to cancel the operation and return to the state before the cherry-pick:

```bash
git cherry-pick --abort
```

If you want to skip the current commit during a multi-commit cherry-pick:

```bash
git cherry-pick --skip
```

---

## 5. Cherry Pick vs Merge vs Rebase

These commands all help integrate changes from different branches, but they serve different purposes.

| Command | Purpose |
|---|---|
| `git merge` | Integrates the changes from another branch |
| `git rebase` | Replays commits onto a different base commit |
| `git cherry-pick` | Applies specific commits to the current branch |

Use cherry-pick when you need only selected commits rather than the complete history of another branch.

**Important:** Cherry-picking creates new commits with new hashes. Avoid repeatedly cherry-picking the same changes across branches without understanding the resulting history, as this can make future merges more complicated.


# Chapter 20: Git Bisect

## 1. Understanding Git Bisect

We know how to fix problems in our code. We can either:

1. **Revert the commit:** Create a new commit that reverses the changes introduced by the buggy commit. This is common in larger teams.
2. **Fail forward:** Write a new commit that fixes the bug. This is common in smaller teams and during regular development.

But how do we find out which commit introduced the bug?

That's where `git bisect` comes in.

Instead of manually checking every commit, Git uses a **binary search algorithm** to identify the commit that introduced the bug.

- Linear search: O(n)
- Binary search: O(log n)

For example, if there are 100 commits between a known good state and a known bad state, binary search can identify the problematic commit in approximately 7 tests.

## 2. Manual Git Bisect

There are seven basic steps:

**Step 1: Start the bisect process**

```bash
git bisect start
```

**Step 2: Mark a known good commit**

A good commit is one where you're certain the bug was not present.

```bash
git bisect good <commitish>
```

**Step 3: Mark a known bad commit**

A bad commit is one where you're certain the bug is present.

```bash
git bisect bad <commitish>
```

For example, to mark the current commit as bad:

```bash
git bisect bad HEAD
```

**Step 4: Test the commit selected by Git**

Git checks out a commit somewhere between the good and bad commits.

Run your application or tests to determine whether the bug exists.

**Step 5: Report the result**

If the bug is absent:

```bash
git bisect good
```

If the bug is present:

```bash
git bisect bad
```

**Step 6: Repeat the process**

Git selects another commit based on your previous result.

Continue testing and marking commits as good or bad until Git identifies the first bad commit.

**Step 7: Exit bisect mode**

```bash
git bisect reset
```

This returns your repository to the branch and commit you were on before starting the bisect session.

> **Note:** You can use `git blame <file>` to inspect who last modified particular lines of a file and which commit introduced those changes.

## 3. Automating Git Bisect

Manually testing every selected commit can be time-consuming, especially when running automated tests or compiling large applications.

Git provides `git bisect run` to automate the process.

From the Git documentation:

```bash
git bisect run <script> [arguments]
```

The script must return specific exit codes:

| Exit Code | Meaning |
|---|---|
| `0` | Current commit is good |
| `1–124` | Current commit is bad |
| `125` | Current commit cannot be tested; skip it |
| `126–127` | Reserved for command execution errors |

Other non-zero exit codes outside the documented range may also cause Git to stop the bisect process.

## 4. Practical Example: Automated Bisect

Let's automate the previous example.

**Step 1: Create a script**

Create a file named `bisect.sh` inside the `scripts/` directory.

```bash
#!/bin/bash

if grep -q "SCANNING" "scripts/scan.sh"; then
    exit 1
else
    exit 0
fi
```

The script checks whether the word `SCANNING` exists in `scripts/scan.sh`.

- If found, it exits with `1` (bad).
- If not found, it exits with `0` (good).

**Step 2: Make the script executable**

```bash
chmod +x scripts/bisect.sh
```

**Step 3: Start the bisect process**

```bash
git bisect start
```

**Step 4: Mark the current commit as bad**

```bash
git bisect bad HEAD
```

**Step 5: Mark the first commit on main as good**

Replace `<hash>` with the hash of the first known-good commit.

```bash
git bisect good <hash>
```

**Step 6: Run automated bisect**

```bash
git bisect run ./scripts/bisect.sh
```

Git automatically checks out commits, executes the script, and uses its exit code to determine whether each commit is good or bad.

It continues until it identifies the commit that introduced the bug.

**Step 7: Exit bisect mode**

```bash
git bisect reset
```

You can now delete `scripts/bisect.sh`. There is no need to commit this temporary script.

## 5. Useful Bisect Commands

```bash
# Start bisect
git bisect start

# Mark a commit as good
git bisect good <commitish>

# Mark a commit as bad
git bisect bad <commitish>

# Skip a commit that cannot be tested
git bisect skip

# Automate the bisect process
git bisect run ./scripts/bisect.sh

# View bisect progress
git bisect log

# Exit bisect mode
git bisect reset
```

**Important:** Always choose reliable good and bad commits. If a commit cannot be tested because of missing dependencies or build failures, use `git bisect skip` or return exit code `125` from your automated script.

---

# Chapter 21: Git Worktrees

## 1. Understanding Worktrees

A worktree is a working directory associated with a Git repository.

It contains:

- **Tracked files:** Files that Git already knows about.
- **Untracked files:** Files that Git does not track yet.
- **Modified files:** Tracked files that have been changed since the last commit.

Normally, we work with one working directory for a repository.

However, Git allows us to create multiple working directories associated with the same repository. These are called **linked worktrees**.

This is useful when you need to work on multiple branches simultaneously without repeatedly switching branches or stashing changes.

### Example

Imagine you're working on a feature branch and suddenly need to fix a production bug.

Without worktrees, you might need to:

1. Stash your current changes.
2. Switch to the main branch.
3. Create a hotfix branch.
4. Fix and commit the bug.
5. Switch back to your feature branch.
6. Restore your stashed changes.

With worktrees, you can keep both branches checked out in separate directories.

## 2. Creating a Worktree

Use the following command:

```bash
git worktree add <path> <branch>
```

For example:

```bash
git worktree add ../hotfix main
```

This creates a new working directory named `hotfix` next to the current repository and checks out the `main` branch there.

To create a new branch and worktree together:

```bash
git worktree add -b <new-branch> <path> <start-point>
```

Example:

```bash
git worktree add -b hotfix/login ../hotfix main
```

This creates a new branch named `hotfix/login`, starting from `main`, and checks it out in the `../hotfix` directory.

**Note:** A branch can normally be checked out in only one worktree at a time. If the branch is already checked out elsewhere, Git will prevent you from checking it out again.

## 3. Listing Worktrees

Git provides the `git worktree` command to manage worktrees.

To list all worktrees associated with the repository:

```bash
git worktree list
```

Example output:

```text
/path/to/project        abc1234 [main]
/path/to/hotfix         def5678 [hotfix/login]
```

This shows the directory, current commit, and checked-out branch for each worktree.

## 4. How Git Tracks Worktrees

So, how does the main worktree know about its linked worktrees?

Git stores metadata about linked worktrees inside:

```text
.git/worktrees/
```

Each linked worktree has its own administrative information, while sharing the repository's underlying Git object database.

This allows multiple working directories to use the same repository history without maintaining separate clones.

## 5. Removing Worktrees

Once you're finished working in a linked worktree, you can remove it.

```bash
git worktree remove <path>
```

Example:

```bash
git worktree remove ../hotfix
```

This removes the linked worktree directory and its associated metadata.

If the worktree contains uncommitted changes, Git generally refuses to remove it unless you explicitly force removal.

```bash
git worktree remove --force ../hotfix
```

**Warning:** Force removal can discard uncommitted work. Make sure you no longer need those changes.

## 6. Pruning Worktrees

Sometimes, you may manually delete a worktree directory instead of using `git worktree remove`.

In that case, Git may still have references to the deleted directory.

To clean up stale worktree references:

```bash
git worktree prune
```

You can also inspect which references would be removed without actually deleting them:

```bash
git worktree prune --dry-run
```

## 7. Useful Worktree Commands

```bash
# List all worktrees
git worktree list

# Create a worktree for an existing branch
git worktree add <path> <branch>

# Create a new branch and worktree
git worktree add -b <branch> <path> <start-point>

# Remove a worktree
git worktree remove <path>

# Force-remove a worktree
git worktree remove --force <path>

# Clean up stale worktree references
git worktree prune

# Preview stale references before pruning
git worktree prune --dry-run
```

**When to use worktrees:**

- Working on multiple features simultaneously.
- Handling urgent production hotfixes.
- Comparing different branches side by side.
- Running tests on one branch while developing on another.
- Avoiding unnecessary branch switching and stashing.

---

# Chapter 22: Git Tags

## 1. Understanding Git Tags

A tag is a reference to a specific commit.

Unlike a branch, which moves forward as new commits are added, a tag normally remains attached to the commit where it was created.

Tags are commonly used to mark important points in a repository's history, especially software releases.

For example:

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

Tags can be created and deleted, but they are not normally moved to different commits.

## 2. Listing Tags

To list all tags in the repository:

```bash
git tag
```

To search for tags matching a pattern:

```bash
git tag -l "v1.*"
```

## 3. Creating Tags

Git supports two main types of tags:

### Lightweight Tags

A lightweight tag is simply a reference to a commit. It does not store additional tag metadata.

```bash
git tag <tag-name>
```

Example:

```bash
git tag v1.0.0
```

This creates a tag on the current commit.

You can also tag a specific commit:

```bash
git tag v1.0.0 <commit-hash>
```

### Annotated Tags

An annotated tag stores additional metadata, including:

- Tagger name and email.
- Tag creation date.
- Tag message.
- Tag object information.

Annotated tags are generally preferred for release versions.

```bash
git tag -a <tag-name> -m "<tag-message>"
```

Example:

```bash
git tag -a v1.0.0 -m "First stable release"
```

To create an annotated tag on a specific commit:

```bash
git tag -a v1.0.0 <commit-hash> -m "First stable release"
```

## 4. Viewing Tag Information

To inspect a tag:

```bash
git show <tag-name>
```

Example:

```bash
git show v1.0.0
```

This displays the tag information and the commit it points to.

## 5. Deleting Tags

To delete a local tag:

```bash
git tag -d <tag-name>
```

Example:

```bash
git tag -d v1.0.0
```

To delete a tag from a remote repository:

```bash
git push origin --delete <tag-name>
```

Example:

```bash
git push origin --delete v1.0.0
```

Deleting a local tag does not automatically delete the remote tag, and vice versa.

## 6. Pushing Tags to Remote

Unlike commits and branches, tags are not automatically pushed when you run a regular `git push`.

To push a specific tag:

```bash
git push origin <tag-name>
```

Example:

```bash
git push origin v1.0.0
```

To push all local tags:

```bash
git push origin --tags
```

**Production tip:** Prefer pushing specific release tags rather than pushing every local tag. This helps avoid publishing temporary or unintended tags.

## 7. Semantic Versioning (SemVer)

Semantic Versioning, commonly called **SemVer**, is a versioning convention used by software projects.

A standard version follows this format:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
v3.12.5
```

Each part has a specific meaning.

### MAJOR

Increment the major version when introducing backward-incompatible changes.

Example:

```text
v1.0.0 -> v2.0.0
```

A major release may require existing users to change how they use the software.

### MINOR

Increment the minor version when adding new functionality in a backward-compatible manner.

Example:

```text
v1.2.0 -> v1.3.0
```

Existing functionality should continue working.

### PATCH

Increment the patch version when making backward-compatible bug fixes.

Example:

```text
v1.2.3 -> v1.2.4
```

### Version Comparison

To compare two versions, check the numbers from left to right:

1. Compare MAJOR versions.
2. If they are equal, compare MINOR versions.
3. If those are equal, compare PATCH versions.

For example:

```text
v2.0.0 > v1.99.99
v1.3.0 > v1.2.9
v1.2.5 > v1.2.4
```

A major version of `2` is greater than a major version of `1`, regardless of the minor and patch numbers.

### Special Case: Version 0

Versions beginning with `0` are generally used during initial development.

For example:

```text
v0.1.0
v0.5.0
v0.9.0
```

During this stage, the software may change frequently, and backward compatibility is not guaranteed.

## 8. Conventional Release Tags

Tags are commonly used to identify software releases.

A typical release workflow might look like this:

```bash
# Create an annotated release tag
git tag -a v1.0.0 -m "Initial stable release"

# Push the release tag to GitHub
git push origin v1.0.0
```

For a later bug-fix release:

```bash
git tag -a v1.0.1 -m "Fixed authentication bug"

git push origin v1.0.1
```

For a new backward-compatible feature:

```bash
git tag -a v1.1.0 -m "Added user profile feature"

git push origin v1.1.0
```

For a breaking change:

```bash
git tag -a v2.0.0 -m "Major API update"

git push origin v2.0.0
```

## 9. Useful Tag Commands

```bash
# List all tags
git tag

# List tags matching a pattern
git tag -l "v1.*"

# Create a lightweight tag
git tag v1.0.0

# Create an annotated tag
git tag -a v1.0.0 -m "First stable release"

# Tag a specific commit
git tag -a v1.0.0 <commit-hash> -m "First stable release"

# Show tag information
git show v1.0.0

# Delete a local tag
git tag -d v1.0.0

# Push a specific tag
git push origin v1.0.0

# Push all local tags
git push origin --tags

# Delete a remote tag
git push origin --delete v1.0.0

# Fetch tags from a remote
git fetch origin --tags
```
