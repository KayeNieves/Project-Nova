# Repository-5
## Activity 5
## JavaScript Authentication, Configuration, and Git Troubleshooting

## Overview

This repository documents my programming and version control activities, focusing on three main components: `authService.js`, `config.js`, and Git troubleshooting.

The activity involved implementing a basic credential validation function, defining payment gateway configuration settings, and identifying the appropriate Git commands for resolving common version control problems. These exercises helped me understand JavaScript fundamentals, code organization, and repository maintenance using Git.

---

## Activity 1: AuthService.js

### Objective
To create a function that validates username and password inputs before they are used in an authentication process.

### Implementation

The `authService.js` file contains the following function:

```javascript
export function validateCredentials(username, password) {
  return (
    typeof username === "string" &&
    username.trim().length > 0 &&
    typeof password === "string" &&
    password.length > 0
  );
}
```

### Description

The `validateCredentials()` function checks whether the supplied username and password meet basic input requirements.

The function verifies that:

- The username is a string.
- The username is not empty or composed entirely of whitespace.
- The password is a string.
- The password is not empty.

The function returns `true` if all conditions are satisfied; otherwise, it returns `false`.

### Key Concepts Learned

- JavaScript function creation and exports.
- Input validation using `typeof`.
- String methods such as `trim()` and `length`.
- Logical AND (`&&`) for combining multiple conditions.
- Returning Boolean values from a function.

**Note:** This function performs basic input validation only. It does not verify credentials against a database or authentication server.

---

## Activity 2: Config.js

### Objective
To define and organize the application's payment gateway configuration.

### Implementation

The `config.js` file contains the following configuration:

```javascript
module.exports = {
  paymentGateway: {
    provider: "NovaPay",
    enabled: false,
  },
};
```

### Description

The `config.js` file exports an object containing the application's payment gateway settings.

The configuration includes:

- **Provider:** `NovaPay` identifies the configured payment gateway provider.
- **Enabled:** `false` indicates that the payment gateway is currently disabled in this configuration.

By keeping these settings in a separate file, the application can access and manage its configuration in one place.

### Key Concepts Learned

- Creating and exporting JavaScript objects.
- Organizing application settings.
- Using nested objects to group related configuration values.
- Understanding Boolean configuration flags.
- Separating configuration from application logic.

**Note:** Setting `enabled` to `false` represents the configuration value. The application must check this setting for it to actually prevent payment gateway operations.

---

## Activity 3: CS223 Activity 5 — Git Troubleshooting

### Objective
To identify common Git problems and apply the appropriate commands to correct them while preserving the intended changes and commit history.

### Troubleshooting Solutions

#### 1. Wrong File Staged

**Problem:** The `.env` file was staged accidentally, but its local changes should be preserved.

**Command:**

```bash
git restore --staged .env
```

**Explanation:** Removes `.env` from the staging area without discarding its local modifications.

#### 2. Commit Message Typo

**Problem:** Correct the message of the latest commit that has not yet been pushed.

**Command:**

```bash
git commit --amend -m "Fixed authentication typo"
```

**Explanation:** Replaces the latest commit message with the corrected version.

#### 3. Forgot a File

**Problem:** Add `styles.css` to the previous commit without changing its message.

**Commands:**

```bash
git add styles.css
git commit --amend --no-edit
```

**Explanation:** Stages `styles.css` and amends the latest commit while retaining its existing message.

#### 4. Unwanted Changes

**Problem:** Restore `index.html` to its last committed version.

**Command:**

```bash
git restore index.html
```

**Explanation:** Discards uncommitted changes in `index.html` and restores its contents from the index. This can permanently remove those local edits.

#### 5. Wrong Branch

**Problem:** Preserve three unpushed commits on `new-feature`, then reset `main`.

**Commands:**

```bash
git branch new-feature
git reset HEAD~3 --hard
git checkout new-feature
```

**Explanation:** Creates `new-feature` at the current commit, resets the current branch to three commits earlier, and switches to `new-feature`.

**Important:** These commands assume the current branch is `main`. The hard reset discards tracked working-tree changes and moves the current branch pointer. The three commits remain reachable through `new-feature`.

#### 6. Detached HEAD

**Problem:** Create a branch at the current commit to preserve the work.

**Command:**

```bash
git switch -c recovery-branch
```

**Explanation:** Creates and switches to `recovery-branch` at the current commit, allowing new work to continue on a named branch.

#### 7. Undo a Pushed Mistake

**Problem:** Revert a buggy commit without rewriting shared history.

**Command:**

```bash
git revert <buggy-commit-hash>
```

**Explanation:** Creates a new commit that reverses the changes introduced by the specified commit. This is generally safer than rewriting history that has already been shared.

Replace `<buggy-commit-hash>` with the actual commit hash.

#### 8. Recover a Deleted Branch

**Problem:** Restore a deleted branch at its last known commit.

**Command:**

```bash
git branch <deleted-branch-name> <commit-hash>
```

**Explanation:** Creates a new branch pointer at the specified commit, recovering access to the commit history.

Replace the placeholders with the deleted branch's name and the correct commit hash.

#### 9. Ghost Files

**Problem:** Stage deletions of tracked files.

**Command:**

```bash
git add -u
```

**Explanation:** Stages modifications and deletions of tracked files without staging new, untracked files.

#### 10. Delete an Unwanted Remote Branch

**Problem:** Delete the remote branch named `testing-junk`.

**Command:**

```bash
git push origin --delete testing-junk
```

**Explanation:** Requests deletion of the `testing-junk` branch from the remote repository named `origin`. This does not delete the local branch with the same name.

---

## Summary of Learning

Through these activities, I practiced basic JavaScript development and learned how Git helps maintain a project's history and structure.

The authentication service demonstrated how to validate user inputs, while the configuration file showed how application settings can be organized separately from business logic. The troubleshooting activity strengthened my understanding of staging, amending commits, restoring files, managing branches, recovering commits, reverting mistakes, and deleting remote branches.
