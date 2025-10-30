# Publishing Pipeline

### 1. Check the current branch

Before committing changes, make sure you know which branch you are on:

```bash
git status
```

To switch to a different branch:

```bash
git checkout <branch-name>
```

---

### 2. Stage changes

Prepare your changes for commit:

```bash
git add -A
```

---

### 3. Commit changes

Follow the commit message convention:

```bash
git commit -m "[<commit_type>]: <description_of_the_change>"
```

Example:

```bash
git commit -m "[FIX]: Corrected ... in UserService"
```

---

### 4. Push changes

Push the branch to the remote repository:

```bash
git push origin <branch-name>
```

---

# Branch Creation & Synchronization with `main`

### 1. Create a new branch per issue

Each issue should have its own dedicated branch.
Branch names have the following `<username>/<issue_number>/<milestone>_<goal>-<description of the issue>`

```bash
git checkout -b <username>/<issue_number>/<milestone>_<goal>_<description of the issue>
```

---

### 2. Keep your branch up to date(bring changes of main in your own branch)

Use **merge**:

**Be sure to not have un-tracked or uncommitted changes** 

```bash
git checkout main
git pull origin main

git checkout <branch-name>
git merge origin/main
```

---

### 3. Create a Pull Request (PR)

Once development for the issue is done:

1. Ensure all changes are committed and pushed.
2. Go to GitHub.com
3. Open a Pull Request from your branch into `main`.
4. The PR title **must** have the same format as the commits 
5. Clearly reference the issue in the PR description (e.g., “Closes #123”).
6. Add a detailed explanation of the changes.
7. Link the relative issue with the PR

**Rule of thumb:** *One branch = One issue = One PR*

---

# Commit Message Structure

To keep history clean and consistent, follow this format:

```
[<commit_type>]: <description_of_the_change>
```

### Commit Types:

* **[ADD]** → Added a new feature
* **[FIX]** → Fixed a bug
* **[IMP]** → Improved/refactored code or performance
* **[DOC]** → Documentation updates
* **[TEST]** → Added or updated tests

### Examples:

```
[ADD]: Implemented JWT authentication for users
[FIX]: Corrected error handling in login API
[IMP]: Optimized query performance in OrderService
[DOC]: Updated README with installation instructions
```

# Example Workflow: From Branch Creation to Pull Request

Suppose there is an `issue` **12** for the `milestone` **M1** for the `goal` **62.1** and the scope of your PR is to fix a bug in the download of the the data.

---

### 1. Make sure you’re on the latest `main`

```bash
git checkout main
git pull origin main
```

---

### 2. Create a new branch for the issue

Branch naming convention:
`<username>/<issue_number>/<milestone>_<goal>-<description of the issue>`

```bash
git checkout -b toita86/12/M1_62.1-fix_dl_data
```

---

### 3. Work on the code

Make your changes locally.

Check status of modified files:

```bash
git status
```

---

### 4. Stage and commit changes

```bash
git add -A
git commit -m "[FIX]: fix the download of the user data"
```

---

### 5. Sync with `main` (**optional** but recommended before pushing)

```bash
git fetch origin
git merge origin/main
```

---

### 6. Push the branch to the remote repository

```bash
git push origin toita86/12/M1_62.1-fix_dl_data
```

---

### 7. Open a Pull Request (PR)

Now go to your Git hosting service (e.g., GitHub) and:

1. You’ll see a banner suggesting you to create a PR for `toita86/12/M1_62.1-fix_dl_data`.
2. Open the PR with **base = main** and **compare = toita86/12/M1_62.1-fix_dl_data**.
3. Write a clear PR title and description. Example:

   **Title:**
   `[FIX] fix the download of the user data [Closes #12]`

   **Description:**

   ```
   This PR implements the fix for the download of the user data.

   - Using different API for the authentication end-point
   - restructure the generation of the JSON file

   Closes #12
   ```

---

**Summary of Commands Used**

```bash
git checkout main
git pull origin main
git checkout -b toita86/12/M1_62.1-fix_dl_data
# ... make changes ...
git add -A
git commit -m "[FIX]: fix the download of the user data"
git push origin toita86/12/M1_62.1-fix_dl_data
```

Then → Open PR on GitHub.