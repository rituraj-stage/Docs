
# Git and GitHub: Quick Revision & Production-Level Practices

# Part 1: Quick Revision

## 1. Basic Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a Git repository |
| `git clone <url>` | Clone an existing repository |
| `git status` | Check the current repository status |
| `git status --short` | Display a compact status |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage changes in the current directory |
| `git commit -m "message"` | Create a commit |
| `git log` | View commit history |
| `git log --oneline` | Display compact commit history |
| `git show <commit>` | Inspect a commit |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git diff HEAD` | Compare working tree with HEAD |
| `git blame <file>` | Inspect who last modified each line |

## 2. Branching Commands

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git branch -r` | List remote-tracking branches |
| `git branch <name>` | Create a branch |
| `git switch <branch>` | Switch branches |
| `git switch -c <branch>` | Create and switch to a branch |
| `git branch -m <new-name>` | Rename the current branch |
| `git branch -d <branch>` | Delete a merged branch |
| `git branch -D <branch>` | Force-delete a branch |
| `git merge <branch>` | Merge another branch into the current branch |
| `git rebase <branch>` | Rebase the current branch onto another branch |
| `git rebase -i HEAD~n` | Interactively edit recent commits |

## 3. Remote Repository Commands

| Command | Purpose |
|---|---|
| `git remote -v` | List remote repositories and URLs |
| `git remote add <name> <url>` | Add a remote |
| `git remote remove <name>` | Remove a remote |
| `git fetch origin` | Download remote updates |
| `git pull origin main` | Fetch and integrate remote changes |
| `git push origin main` | Push local commits |
| `git push -u origin <branch>` | Push and set upstream tracking |
| `git push origin --delete <branch>` | Delete a remote branch |
| `git fetch --prune` | Remove stale remote-tracking references |

## 4. Undo and Recovery Commands

| Command | Purpose |
|---|---|
| `git restore <file>` | Discard unstaged changes in a file |
| `git restore --staged <file>` | Unstage a file |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --mixed HEAD~1` | Undo last commit, keep changes unstaged |
| `git reset --hard HEAD~1` | Undo last commit and discard local changes |
| `git revert <commit>` | Create a new commit that reverses another commit |
| `git reflog` | View recent reference movements |
| `git cherry-pick <commit>` | Apply a commit to the current branch |
| `git stash` | Temporarily save working changes |
| `git stash pop` | Restore and remove the latest stash |
| `git stash apply` | Restore changes while keeping the stash |

## 5. Advanced Git Commands

| Command | Purpose |
|---|---|
| `git bisect start` | Start binary-search debugging |
| `git bisect good <commit>` | Mark a commit as good |
| `git bisect bad <commit>` | Mark a commit as bad |
| `git bisect run <script>` | Automate bisect testing |
| `git bisect reset` | Exit bisect mode |
| `git worktree list` | List working trees |
| `git worktree add <path> <branch>` | Create a linked worktree |
| `git worktree remove <path>` | Remove a linked worktree |
| `git tag` | List tags |
| `git tag -a <tag> -m "message"` | Create an annotated tag |
| `git push origin <tag>` | Push a specific tag |
| `git push origin --tags` | Push all local tags |

---

# Part 2: Essential Concepts to Remember

## 1. Git Working Areas

Git has three primary areas:

1. **Working Directory:** Where you modify files.
2. **Staging Area (Index):** Where you prepare changes for a commit.
3. **Repository:** Where Git stores committed history.

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository
```

## 2. Git HEAD

`HEAD` represents your current checkout position.

Usually, HEAD points to the current branch, which points to a commit.

```bash
git log --oneline
cat .git/HEAD
```

Important references:

- `HEAD`: Current checkout position.
- `HEAD~1`: First parent of HEAD.
- `HEAD~2`: Two first-parent steps behind HEAD.
- `HEAD^`: First parent of HEAD.
- `HEAD@{1}`: Previous position of HEAD according to the reflog.

## 3. Merge vs Rebase

| Merge | Rebase |
|---|---|
| Combines branch histories | Replays commits on another base |
| May create a merge commit | Creates new commit hashes |
| Preserves branch integration history | Produces a more linear history |
| Does not rewrite existing commits | Rewrites the commits being replayed |

**Production rule:** Never rebase a shared branch unless the team has explicitly agreed to rewrite its history.

## 4. Reset vs Revert

| Reset | Revert |
|---|---|
| Moves a branch reference | Creates a new commit |
| Can rewrite local history | Preserves existing history |
| Useful for local corrections | Useful for shared branch corrections |
| Can discard uncommitted changes | Normally does not discard unrelated changes |

**Production rule:** Prefer `git revert` when undoing changes already pushed to a shared branch.

## 5. Fetch vs Pull

- `git fetch`: Downloads remote commits and updates remote-tracking references without integrating them into your current branch.
- `git pull`: Fetches remote changes and integrates them using the configured merge or rebase behavior.

Use `git fetch` when you want to inspect remote changes before integrating them.

## 6. Merge Conflict vs Rebase Conflict

| Operation | Resolution |
|---|---|
| Merge conflict | Resolve files, stage changes, create the merge commit |
| Rebase conflict | Resolve files, stage changes, run `git rebase --continue` |

Useful commands:

```bash
# Abort a merge
git merge --abort

# Abort a rebase
git rebase --abort

# Continue a rebase
git rebase --continue

# Skip the current commit during a rebase
git rebase --skip
```

Remember:

- During a merge, `ours` generally refers to the current branch.
- During a rebase, `ours` refers to the branch being rebased onto, while `theirs` refers to the commit being replayed.

## 7. Local Branch vs Remote-Tracking Branch

A local branch is a branch you work on directly.

A remote-tracking branch represents the state of a branch last observed on a remote.

Example:

```text
main          Local branch
origin/main   Remote-tracking branch
```

To update remote-tracking references:

```bash
git fetch origin
```

To inspect differences:

```bash
git log main..origin/main --oneline
```

This displays commits reachable from `origin/main` that are not reachable from your local `main`.

---

# Part 3: Production-Level Git Practices

## 1. Follow a Consistent Branching Strategy

Most production repositories use some form of branch-based development.

A common structure:

```text
main
 |
 |---- feature/user-authentication
 |
 |---- feature/payment-integration
 |
 |---- bugfix/login-validation
 |
 |---- hotfix/payment-failure
```

Common branch naming conventions:

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality | `feature/user-auth` |
| `bugfix/` | Fix a bug | `bugfix/login-validation` |
| `hotfix/` | Urgent production fix | `hotfix/payment-failure` |
| `refactor/` | Code restructuring | `refactor/api-service` |
| `docs/` | Documentation changes | `docs/setup-guide` |
| `test/` | Test-related changes | `test/auth-service` |
| `chore/` | Maintenance tasks | `chore/update-dependencies` |

Branch naming conventions depend on the team's contribution guidelines.

**Important:** Always check the repository's contribution guide before creating a branch.

## 2. Write Meaningful Commit Messages

A commit message should clearly describe what changed.

Avoid vague messages:

```text
fix
update
changes
final
new changes
```

Prefer descriptive messages:

```text
Add user authentication API
Fix token expiration validation
Update database connection configuration
Refactor payment service
Add unit tests for login controller
```

### Conventional Commits

Many production repositories use the Conventional Commits format.

Syntax:

```text
<type>[optional scope]: <description>
```

Examples:

```text
feat(auth): add JWT authentication
fix(api): handle invalid request payloads
docs(readme): update installation instructions
refactor(user): simplify profile service
test(auth): add login validation tests
chore(deps): update package dependencies
```

Common types:

| Type | Purpose |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `refactor` | Code restructuring |
| `test` | Tests |
| `chore` | Maintenance |
| `perf` | Performance improvement |
| `ci` | CI/CD configuration |
| `build` | Build system or dependency changes |

A breaking change can be indicated with `!`:

```text
feat(api)!: change authentication response format
```

The exact commit message convention should follow the project's standards.

## 3. Inspect Changes Before Committing

Never blindly commit every modified file.

Before committing, inspect your repository:

```bash
# Check repository status
git status

# Inspect unstaged changes
git diff

# Inspect staged changes
git diff --staged

# Check whitespace errors
git diff --check

# Inspect the latest commit
git show HEAD
```

Stage only the files required for your task:

```bash
git add src/auth/login.ts
git add tests/auth.test.ts
```

Then verify:

```bash
git status
git diff --staged
```

This prevents accidental commits of unrelated files, temporary files, and sensitive information.

## 4. Understand Safe and Dangerous Commands

Some Git commands can permanently discard work or rewrite shared history.

| Command | Risk | Recommended Usage |
|---|---|---|
| `git status` | Safe | Use frequently |
| `git diff` | Safe | Inspect changes |
| `git fetch` | Safe | Update remote information |
| `git restore <file>` | Destructive to unstaged edits | Inspect before running |
| `git reset --hard` | Highly destructive | Use only when intentional |
| `git clean -fd` | Destructive to untracked files | Preview first |
| `git push --force` | Can overwrite remote history | Avoid on shared branches |
| `git rebase` | Rewrites commit history | Use carefully |

### Safely Clean Untracked Files

First, preview what Git would remove:

```bash
git clean -nd
```

If the output is correct, remove those untracked files:

```bash
git clean -fd
```

Ignored files are not included by default. The `-x` option also includes ignored files, so use it with extreme care.

### Safely Force Push

If you have rewritten your own feature branch and need to update the remote branch:

```bash
git push --force-with-lease
```

`--force-with-lease` checks that the remote branch has not moved unexpectedly before updating it.

It is safer than `--force`, but it can still overwrite commits. Coordinate with anyone sharing the branch.

## 5. Never Commit Secrets

Never commit sensitive information such as:

- API keys.
- Database passwords.
- Private SSH keys.
- Access tokens.
- Cloud credentials.
- Production environment variables.
- Certificates containing private keys.

Example `.gitignore` entries:

```gitignore
# Environment files
.env
.env.*
!.env.example

# Dependencies
node_modules/
venv/

# Build output
dist/
build/

# Logs
*.log

# Local configuration
.vscode/
.idea/

# Operating system files
.DS_Store
Thumbs.db
```

Keep a safe example configuration in the repository:

```text
.env.example
```

Example:

```env
DATABASE_URL=
JWT_SECRET=
API_KEY=
```

The example file should contain variable names and placeholder values, never actual credentials.

**Important:** `.gitignore` does not protect secrets that have already been committed. If a secret is exposed:

1. Revoke or rotate the exposed credential immediately.
2. Investigate whether it was accessed or used.
3. Remove the secret from the repository as appropriate.
4. Coordinate history cleanup with the team if required.

Deleting the file in a later commit does not remove the secret from previous commits.

## 6. Understand Pull Request Reviews

A Pull Request (PR) is a proposed change that should be reviewed before merging into a shared branch.

A production-level PR should generally include:

- Clear title and description.
- Reason for the change.
- Related issue or ticket.
- Summary of implementation.
- Screenshots or logs when relevant.
- Tests added or updated.
- Any deployment or configuration considerations.

### Before Creating a Pull Request

Run:

```bash
# Check the current branch
git branch --show-current

# Check repository status
git status

# Inspect changes against the target branch
git diff origin/main...HEAD

# Run the project's tests
npm test

# Run linting if configured
npm run lint

# Run the production build if configured
npm run build
```

Replace the example test, lint, and build commands with the scripts defined by the project.

### During Code Review

Be prepared to:

1. Understand reviewer comments.
2. Make requested changes.
3. Add or update tests.
4. Push additional commits to the same PR branch.
5. Resolve merge conflicts.
6. Verify that CI checks pass again.

A PR should be merged only after satisfying the repository's review and validation requirements.

## 7. Protected Branches

Production repositories commonly protect important branches such as `main` and `release`.

Branch protection rules may require:

- Pull requests instead of direct pushes.
- One or more approvals.
- Passing automated tests.
- Successful CI/CD checks.
- Resolved review conversations.
- Restricted force pushes.
- Restricted branch deletion.

These settings are generally configured on GitHub or another Git hosting platform, not through ordinary local Git commands.

## 8. Understand CI/CD Integration

Modern production repositories commonly integrate Git with Continuous Integration and Continuous Delivery pipelines.

A typical workflow:

```text
Developer
    |
    v
Create Feature Branch
    |
    v
Make Code Changes
    |
    v
Commit and Push
    |
    v
Create Pull Request
    |
    v
CI Pipeline
    |
    |---- Lint
    |---- Unit Tests
    |---- Integration Tests
    |---- Build
    |---- Security Checks
    |
    v
Code Review
    |
    v
Merge into Main
    |
    v
Deployment Pipeline
    |
    v
Production
```

Common CI/CD platforms include:

- GitHub Actions.
- GitLab CI/CD.
- Jenkins.
- Azure DevOps.
- CircleCI.

Before merging a PR, understand which checks must pass and what happens after merging.

## 9. Understand .gitattributes

The `.gitattributes` file defines how Git handles particular files.

It is useful for:

- Managing line endings.
- Defining text and binary files.
- Configuring merge behavior.
- Managing diff behavior.
- Configuring Git LFS.

Example:

```gitattributes
# Normalize text files
* text=auto

# Use LF line endings
*.sh text eol=lf

# Use CRLF line endings
*.bat text eol=crlf
```

This helps maintain consistent file formatting across Windows, Linux, and macOS development environments.

## 10. Understand Git Hooks

Git hooks are scripts that Git executes at specific points during repository operations.

They can be used to automate checks before or after certain Git actions.

Common hooks:

| Hook | Purpose |
|---|---|
| `pre-commit` | Runs before creating a commit |
| `prepare-commit-msg` | Modifies or prepares the commit message |
| `commit-msg` | Validates the commit message |
| `post-commit` | Runs after a commit |
| `pre-push` | Runs before pushing commits |

Hooks are stored inside:

```text
.git/hooks/
```

Example use cases:

- Run linting before commits.
- Prevent commits containing secrets.
- Validate commit message formats.
- Run selected tests before pushing.

**Important:** Local Git hooks are not automatically shared through normal repository commits. Teams often use tools such as Husky or CI checks to distribute and enforce project rules.

## 11. Understand Git Large File Storage (LFS)

Git is designed primarily for tracking source code and other text-based project files.

Large binary files such as videos, design files, and large datasets can make a repository grow significantly.

Git LFS (Large File Storage) helps manage these files by storing pointer files in Git while keeping the actual large file content in LFS storage.

Example:

```bash
# Install Git LFS
git lfs install

# Track large file types
git lfs track "*.psd"
git lfs track "*.mp4"

# Stage the attributes file and large files
git add .gitattributes
git add file.psd

# Commit the changes
git commit -m "Add large design asset"
```

Git LFS must also be supported and configured by the remote hosting service.

## 12. Understand Submodules

A Git submodule allows one Git repository to include another Git repository at a specific commit.

This is useful when a project depends on another repository that needs to maintain its own history.

Add a submodule:

```bash
git submodule add <repository-url> <path>
```

Clone a repository with its submodules:

```bash
git clone --recurse-submodules <repository-url>
```

Initialize and update submodules in an existing clone:

```bash
git submodule update --init --recursive
```

A submodule records a specific commit of the external repository, not simply a floating branch reference.

---

# Part 4: Production Development Workflow

## 1. Starting a New Task

Always begin by checking your repository state.

```bash
git status
```

Switch to the main branch:

```bash
git switch main
```

Fetch the latest remote information:

```bash
git fetch origin
```

Update your local main branch:

```bash
git pull --ff-only origin main
```

The `--ff-only` option prevents Git from creating an unexpected merge commit when updating the branch.

Create a feature branch:

```bash
git switch -c feature/user-authentication
```

## 2. Developing the Feature

Make the required changes.

Inspect your modifications:

```bash
git status
git diff
```

Stage only relevant files:

```bash
git add src/auth tests/auth
```

Inspect staged changes:

```bash
git diff --staged
```

Commit:

```bash
git commit -m "feat(auth): add user authentication"
```

## 3. Pushing Your Feature Branch

Push the branch and configure upstream tracking:

```bash
git push -u origin feature/user-authentication
```

After the first push, you can generally use:

```bash
git push
```

## 4. Updating Your Feature Branch

If the main branch receives new changes while you're working, fetch the latest updates:

```bash
git fetch origin
```

Rebase your feature branch onto the latest main:

```bash
git rebase origin/main
```

If conflicts occur:

```bash
# Resolve conflicts in the affected files
git status

# Stage resolved files
git add <resolved-files>

# Continue the rebase
git rebase --continue
```

If you need to cancel:

```bash
git rebase --abort
```

If your feature branch has already been pushed and you rewrote its history, coordinate with the team before updating it:

```bash
git push --force-with-lease
```

## 5. Creating and Merging a Pull Request

1. Open a PR from your feature branch into `main`.
2. Provide a clear description.
3. Link the relevant issue or ticket.
4. Wait for automated CI checks.
5. Request code review.
6. Address review comments.
7. Ensure all required checks pass.
8. Merge using the repository's approved merge strategy.

After merging, update your local main branch:

```bash
git switch main
git pull --ff-only origin main
```

Delete your local feature branch:

```bash
git branch -d feature/user-authentication
```

Delete the remote branch if it was not automatically deleted by the hosting platform:

```bash
git push origin --delete feature/user-authentication
```

---

# Part 5: Important Production-Level Checklist

Before pushing code:

- [ ] Confirm that you're working on the correct branch.
- [ ] Check `git status`.
- [ ] Review unstaged changes using `git diff`.
- [ ] Review staged changes using `git diff --staged`.
- [ ] Make sure no secrets or credentials are included.
- [ ] Remove unnecessary debugging code and temporary files.
- [ ] Run relevant tests.
- [ ] Run linting and build checks.
- [ ] Write a meaningful commit message.
- [ ] Push to your feature branch, not directly to `main`.

Before merging a PR:

- [ ] Confirm the correct base and target branches.
- [ ] Review the complete diff.
- [ ] Ensure CI checks pass.
- [ ] Address review comments.
- [ ] Check for unintended changes.
- [ ] Confirm database migrations and configuration changes where applicable.
- [ ] Follow the team's approval and merge requirements.

After merging:

- [ ] Verify that the PR was merged successfully.
- [ ] Update the local main branch.
- [ ] Delete obsolete feature branches.
- [ ] Check deployment and CI/CD status.
- [ ] Verify application health after deployment when responsible for it.

---

# Part 6: Additional Topics to Learn

The following topics are worth learning after completing Git fundamentals. They are especially useful when working in large repositories and DevOps environments.

| Topic | Why It Matters |
|---|---|
| GitHub Actions / GitLab CI | Automating builds, tests, and deployments |
| Branch Protection Rules | Protecting production branches |
| CODEOWNERS | Automatically assigning code reviewers |
| Signed Commits | Verifying commit authenticity |
| Secret Scanning | Detecting exposed credentials |
| Git LFS | Managing large files |
| Git Submodules | Managing external repositories |
| Sparse Checkout | Working with selected parts of large repositories |
| Monorepo Workflows | Managing multiple applications in one repository |
| Release Management | Managing versions and production releases |
| Git Hooks | Automating local development checks |
| Git Maintenance | Keeping large repositories efficient |

---

# Final Production Rules

1. Never commit secrets, passwords, or private keys.
2. Avoid pushing directly to protected production branches.
3. Always inspect changes before committing.
4. Use feature branches and pull requests for team development.
5. Write meaningful and descriptive commit messages.
6. Prefer `git revert` for undoing changes already shared with a team.
7. Avoid rewriting shared branch history.
8. Use `git push --force-with-lease` instead of `git push --force` when rewriting your own published feature branch is necessary.
9. Keep your feature branch synchronized with the target branch.
10. Never merge code without the required tests and CI checks passing.
11. Understand the impact of destructive commands before executing them.
12. Follow the repository's contribution guidelines instead of assuming every project uses the same workflow.

**The most important habit:** Before executing an unfamiliar Git command, understand which parts of your repository it will modify: the working directory, staging area, local history, or remote history.
