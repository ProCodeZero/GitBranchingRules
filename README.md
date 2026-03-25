# My Git Branching Rules

| Branch              | Name               | Notes                                                                    |
| :------------------ | :----------------- | :----------------------------------------------------------------------- |
| **Stable**          | `main`             | Accepts merges only from **Release** and **Hotfix** branches.            |
| **Development**     | `develop`          | Accepts merges from **Feature/Bugfix**, **Release**, and **Hotfix**.     |
| **Features/Bugfix** | `feat-*` / `bug-*` | Always branches from **Development**.                                    |
| **Hotfix**          | `hotfix-*`         | Always branches from **main**. Merge back into **main** and **develop**. |
| **Release**         | `release-*`        | Always branches from **Development**. Last-minute changes for release.   |

## Main Branches

There will always be two main branches in the main repository:
*   `main`
*   `develop`

### `origin/main`
*   Source of production-ready code.
*   The HEAD of this branch always represents the last code deployed to the production environment, tagged with a version number.
*   Only **Hotfix** branches are created from here.

### `develop`
*   The active development branch.
*   Your work as a developer will involve creating feature and bugfix branches from `develop`, working on fixes, and finally merging back into `develop`.
*   The HEAD for `origin/develop` will always be the latest development state intended for the next release.

## Supporting Branches for develop

Supporting branches are used for parallel development among team members, facilitating tracking of features/bugs, and for quick real-time problem resolution. Unlike main branches, these branches have a limited lifespan and will eventually be deleted.

**Types of Supporting Branches:**
*   Features/Bugfix Branches
*   Hotfix Branches
*   Release Branches

Each of these branches has a specific purpose and follows strict rules regarding which branches can be their source and which must be their merge targets.

> **Note:** When merging supporting branches, always use the `--no-ff` flag to create a new commit object during the merge. This preserves historical information from your feature/bugfix branch. Alternatively, use **Pull Requests** instead of simple merges to ensure discussion and code review.

---

## Features Branches

Feature branches are used when developing a new feature or improvement. At the start of development, the deployment location where this feature will be released may be unknown. Regardless of when the feature branch is completed, it will always be merged back into the `develop` branch.

Throughout the development process, the lead must monitor the `develop` branch (via network tools or GitHub branch tools) to see if commits have been made since the feature branched off.

Changes from `develop` must be merged into the **Feature** branch before merging back into `develop`. This can be done at various times during the feature branch's life or at the end, right before merging with `develop`. Time for handling merge conflicts must be accounted for, and these conflicts should be handled in the **Feature** branch before merging with `develop`.

**Summary:**
*   Must branch from: `develop`
*   Must merge back into: `develop`
*   Naming convention: `feat-issue-<id>`
*   Example: `feat-issue-27`

### Working with a Features Branch

If the branch does not exist yet (check with the lead), create the branch locally and then push it to GitHub. The features branch must always be "publicly" available. That is, development should never be carried out only in a single developer's local branch.

```bash
// create a local branch for the new feature
$ git checkout -b feature-branch develop

// push to remote and set local branch to track it
$ git push -u origin feature-branch
```

Periodically, changes made to `develop` (if any) must be merged back into your features branch.

```bash
// merges changes from develop into feature branch
$ git merge develop
```

For longer-lived feature branches, you should periodically commit changes to make them available to everyone. Commit at least at the end of each day.

```bash
// make sure you are on feature branch
$ git checkout feature-branch

// push to origin
$ git push
```

When feature development is completed, the [Lead] must merge the changes into `develop` and delete the feature branch.

```bash
// checkout the feature branch locally
$ git checkout --track origin/feature-branch

// change to the develop branch
$ git checkout develop

// merge, making sure to create a commit object during merge
$ git merge --no-ff feature-branch

// push merge changes
$ git push origin develop

// deletes the remote branch
$ git push origin :feature-branch
```

> **Alternative:** Instead of manual merging, the developer can create a **Pull Request** on GitHub to ensure discussion and code review before merging.

---

## Bugfix Branches

Bugfix branches differ from feature branches only semantically. Bugfix branches are created when there is a bug that needs to be fixed and included in the next deployment. For this reason, a bugfix branch usually does not last longer than one deployment cycle. Additionally, bugfix branches are used to explicitly track the difference between bug development and feature development. Regardless of when the bugfix branch is completed, it will always be merged back into `develop`.

**Summary:**
*   Must branch from: `develop`
*   Must merge back into: `develop`
*   Naming convention: `bug-issue-<id>`
*   Example: `bug-issue-34`

### Working with a Bugfix Branch
See **"Working with a Features Branch"** above. Bugfix and Feature branches work identically and differ only semantically.

---

## Hotfix Branches

A Hotfix branch arises from the need to act immediately in case of an unwanted state of the production version. Furthermore, due to urgency, the fix is not required to be installed during a scheduled deployment. Due to these requirements, a Hotfix branch is always a branch off the `main` branch. This is done for two reasons:

1.  Development on the `develop` branch can continue while the fix is being corrected.
2.  The tagged `main` branch still represents what is in production.

At the moment a fix is required, there may be several commits in `develop` that no longer represent the production version.

**Summary:**
*   Must branch from: `main`
*   Must merge back into: `main` and `develop`
*   Naming convention: `hotfix-issue-<id>`

### Working with a Hotfix Branch

If the branch does not exist yet (check with the lead), create the branch locally and then push it to GitHub. The hotfix branch must always be "publicly" available. That is, development should never be carried out only in a single developer's local branch.

```bash
// creates a local branch for the new hotfix
$ git checkout -b hotfix-branch main

// makes the new hotfix remotely available
$ git push -u origin hotfix-branch
```

When the fix development is completed, the [Lead] must merge the changes into `main` and then update the tag.

```bash
// Pull down hotfix branch
$ git checkout origin/hotfix-branch

// Change to main
$ git checkout main

// Ensure it is up to date
$ git pull

// Merge w/commit object
$ git merge --no-ff hotfix-branch

// tags the fix
$ git tag -a v0.0.0

// push changes w/tag
$ git push origin main --tags
```

Merge changes into `develop` so as not to lose the fix, then delete the Hotfix branch.

```bash
// change to develop branch
$ git checkout develop

// Ensure it is up to date
$ git pull

// Merge w/commit object
$ git merge --no-ff hotfix-branch

// push merge changes
$ git push origin develop

// delete the remote branch
$ git push origin :hotfix-branch
```

---

## Release Branches

Release branches are short-lived branches used exclusively for release preparation. A Release branch should be created when all Feature and Bugfix branches scheduled for that release are merged into `develop` and it is almost ready for release. Use the Release branch to change the version number and perform any last-minute maintenance work.

Once the release branch is ready, merge it into `main` and tag it, then merge back into `develop` so your working copy is updated to the latest version. Version numbering must comply with **Semantic Versioning**:

Given a version number **MAJOR.MINOR.PATCH**, increment the:
1.  **MAJOR** version when you make incompatible API changes.
2.  **MINOR** version when you add functionality in a backwards compatible manner.
3.  **PATCH** version when you make backwards compatible bug fixes.

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

**Summary:**
*   Must branch from: `develop`
*   Must merge back into: `main` and `develop`
*   Naming convention: `release-<semver>`
*   Example: `release-1.0.0`

### Working with a Release Branch

If the branch does not exist yet (check with the lead), create the branch locally and then push it to GitHub. The release branch must always be "publicly" available. That is, development should never be carried out only in a single developer's local branch.

```bash
// creates a local branch for the new release
$ git checkout -b release-branch develop

// makes the new release remotely available
$ git push -u origin release-branch
```

When final changes in the release branch are completed, the [Lead] must merge the changes into `main` and tag the release.

```bash
// pull down release branch
$ git checkout origin/release-<semver>

// change to main
$ git checkout main

// ensure it is up to date
$ git pull

// merge w/commit object
$ git merge --no-ff release-branch

// tag the release
$ git tag -a v1.0.0

// push changes w/tag
$ git push origin main --tags
```

*(Note: Similar to Hotfix, changes should also be merged back into `develop` after tagging main to keep development up to date.)*

---

## Workflow Scheme
<img width="572" height="495" alt="Screenshot 2026-03-25 162236" src="https://github.com/user-attachments/assets/f8ca4207-18ac-42b3-8f40-f87411e48d09" />

# References

