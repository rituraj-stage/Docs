
# Chapter 1: Git Setup and Configuration

## 1. Installing Git

The following commands are sufficient to install the latest stable version of Git on a fresh Ubuntu 22.04 or 24.04 system.

```bash
sudo apt update

# Install software-properties-common to enable add-apt-repository
sudo apt install software-properties-common

# Add the official Git PPA
sudo add-apt-repository ppa:git-core/ppa

# Update package lists
sudo apt update

# Install Git
sudo apt install git
```

Verify the installation:

```bash
git --version
```

## 2. Understanding Git Command Syntax

Throughout this documentation, commands follow this syntax:

```text
command <required_argument> [optional_argument]
```

- `<required_argument>`: A mandatory argument that must be provided.
- `[optional_argument]`: An optional argument that can be omitted.

**Note:** These symbols are used to explain command syntax. Do not include them when executing commands unless explicitly required.

Run the commands in your terminal.

## 3. Git Documentation and Help

Git provides built-in documentation to help you understand its commands and features.

To open the Git manual, run:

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

**Practice:** Search for the term `AUTHORS` (in uppercase) in the Git manual and find the answer to the following question:

*Who are the authors of Git?*

## 4. Initial Git Configuration

Before using Git, you should configure your identity. Git uses this information to associate commits with their respective authors.

### 4.1 Check Existing Configuration

Check whether your username is already configured:

```bash
git config get user.name
```

Check your email address:

```bash
git config get user.email
```

If these commands return no output, the corresponding configuration has not been set.

### 4.2 Set Username and Email

Configure your Git username and email address globally.

I recommend using your GitHub username and the email address associated with your GitHub account.

```bash
git config set --global user.name "github_username_here"

git config set --global user.email "email@example.com"
```

The `--global` flag applies these settings to all Git repositories belonging to your current system user.

### 4.3 Set the Default Branch Name

Whenever you initialize a new Git repository, Git creates an initial branch.

You can configure its default name using:

```bash
git config set --global init.defaultBranch master
```

This ensures that newly initialized repositories use `master` as their default branch.

**Note:** `main` is also a widely used default branch name. You can use either `main` or `master` depending on your preference and project conventions.

### 4.4 View Global Git Configuration

Git stores your global configuration in the following file:

```text
~/.gitconfig
```

To view its contents, run:

```bash
cat ~/.gitconfig
```

This file contains your global Git settings, including your username, email address, and default branch configuration.

## 5. Verify Your Configuration

Finally, verify that your Git configuration has been applied correctly.

Run:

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
