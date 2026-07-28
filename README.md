# Auto Branch Deletion Workflow

Updated at 28 July 2026 16:19

A lightweight, automated GitHub Actions workflow that automatically cleans up merged feature branches and posts a confirmation comment on the Pull Request.

Keep your repository clean and clutter-free without manual intervention.

---

## 🚀 How It Works

This workflow triggers when a Pull Request is **closed** and **merged**. It performs the following steps:

1. **Checks Criteria**: Verifies that the pull request meets all deletion criteria (see conditions below).
2. **Deletes Branch**: Deletes the source (head) branch on the remote repository via the GitHub REST API.
3. **Comments on PR**: Posts a confirmation comment on the merged pull request.

### Deletion Conditions

To avoid deleting critical branches (like `main`, `test`, or `release` branches), the workflow only deletes the head branch if:

- The Pull Request was successfully **merged** (closed PRs without merging are ignored).
- The target (**base**) branch is either `main` or `test`.
- The source (**head**) branch starts with either `feat/` or `feature/`.

---

## 📦 Installation

To use this workflow in your repository, copy the workflow file into your project's `.github/workflows/` directory.

Create a file named [delete-feature-branch.yml](file:///home/sandip-das/Projects/auto-branch-deletion/.github/workflows/delete-feature-branch.yml) inside `.github/workflows/` with the following content:

```yaml
name: Delete Feature Branch After Merge

on:
  pull_request:
    types:
      - closed

permissions:
  contents: write
  pull-requests: write

jobs:
  delete-branch:
    if: >
      github.event.pull_request.merged == true &&
      (
        github.event.pull_request.base.ref == 'main' ||
        github.event.pull_request.base.ref == 'test'
      ) &&
      (
        startsWith(github.event.pull_request.head.ref, 'feat/') ||
        startsWith(github.event.pull_request.head.ref, 'feature/')
      )

    runs-on: ubuntu-latest

    steps:
      - name: Delete merged branch
        id: delete
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          BRANCH: ${{ github.event.pull_request.head.ref }}
        run: |
          gh api \
            -X DELETE \
            repos/${{ github.repository }}/git/refs/heads/$BRANCH

      - name: Comment on PR
        if: success()
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          gh pr comment ${{ github.event.pull_request.number }} \
            --body "🧹 This feature branch (\`${{ github.event.pull_request.head.ref }}\`) has been automatically deleted after the PR was merged into \`${{ github.event.pull_request.base.ref }}\`."
```

---

## ⚙️ Customization

You can customize this workflow to fit your branching model and conventions.

### 1. Target Branches (Base Branches)

If you want to run this workflow when merging into branches other than `main` and `test` (for example, `develop`), modify the base ref checks in the `if` condition:

```yaml
github.event.pull_request.base.ref == 'main' ||
github.event.pull_request.base.ref == 'develop'
```

### 2. Feature Branch Prefixes

By default, the workflow deletes branches starting with `feat/` or `feature/`. If you want to include other prefixes like `bugfix/` or `hotfix/`, extend the condition:

```yaml
startsWith(github.event.pull_request.head.ref, 'feat/') ||
startsWith(github.event.pull_request.head.ref, 'feature/') ||
startsWith(github.event.pull_request.head.ref, 'bugfix/') ||
startsWith(github.event.pull_request.head.ref, 'hotfix/')
```

### 3. Permissions

Ensure your repository's workflow permissions allow write actions. Under repository **Settings** -> **Actions** -> **General** -> **Workflow permissions**, verify write access or rely on the `permissions:` block configured in the workflow:

- `contents: write` (required to delete git references/branches)
- `pull-requests: write` (required to add comments on the pull request)
