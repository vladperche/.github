# Contributing Guide

Thank you for taking the time to contribute! Any help is greatly appreciated, whether you are fixing bugs, suggesting new features, or improving documentation.

## Code of Conduct

By participating in this project, you are expected to maintain a respectful, collaborative, and welcoming environment for everyone. If a `CODE_OF_CONDUCT.md` file exists in the repository, please read it before interacting.

## How Can You Contribute?

### 1. Reporting Bugs
Before opening an *Issue* about a bug, please check if it has already been reported by someone else. If it is a new problem, open an *Issue* including:
* A clear and descriptive title.
* Exact steps to reproduce the error.
* Expected behavior versus actual behavior.
* Screenshots, logs, or environment/browser versions (if applicable).

### 2. Suggesting Enhancements
Ideas for new features are great! Open an *Issue* describing:
* The problem or need the feature solves.
* How you envision it working.
* Any alternative solutions you have considered.

### 3. Submitting Code Changes (Pull Requests)

Follow the workflow below to submit your contributions:

1. **Fork** the repository to your account.
2. **Clone** your fork locally:
    ```bash
    git clone [https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git)
    ```
3. **Create a new branch** from the main branch (`main`):
    ```bash
    git checkout -b type/short-description
    ```
    Examples:
    - `feat/new-filter`
    - `fix/calculation-bug`
    - `doc/update-readme`
4. **Make your changes**, keeping the code clean and following the existing project conventions.
5. **Test your changes** locally (if the repository has automated tests, make sure they all pass).
6. **Commit your changes** with clear, objective messages:
    ```bash
    git commit -m "feat: add new feature"
    ```
7. **Push** your branch to your fork (use the same name in previous step):
    ```bash
    git push origin type/short-description
    ```
8. **Open a Pull Request (PR)** clearly explaining what was changed and, if applicable, referencing the related _Issue_ (e.g. `Closes #12`)

## Commit Convention (Recommended)
To keep the history organized, it is recommended to follow the Conventional Commits standard:
- `feat: New feature`
- `fix: Bug fix`
- `docs: Documentation changes only`
- `style: Formatting, semicolons, whitespace (no logic changes)`
- `refactor: Code refactoring that neither fixes a bug nor adds a feature`
- `test: Adding or updating tests`
- `chore: Maintenance tasks, dependency updates, or build changes`

## Questions?
If you have any questions about setting up the environment for a specific project, please check the `README.md` in that repository or open an Issue with your question.
