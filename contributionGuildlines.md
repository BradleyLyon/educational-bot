# Contributing to the Project 
## Git Commit Guidelines

To ensure a clear and consistent commit history, we follow these guidelines for commit messages:

### General Rules for Branches
The `main` branch is should only contain stable, production-ready code. All development should be done on `dev` branch, where collaborators work on new features and commits changes. When a feature is ready for production, the `dev` branch should be merged into `main` via a pull request.  
Generally, the branches should look like the following:

```python 
- main branch
- dev branch
    - collab1 branch
    - collab2 branch
    - etc.
```

### Commit Message Format

Each commit message should consist of a **type** and a **subject**:

```
<type>: <subject>
```

- **Type**: Indicates the purpose of the commit. Must be one of the following:
  - `feat`: Adds a new feature or modifies an existing one.
  - `fix`: Fixes a bug or issue.
  - `docs`: Updates or adds documentation.
  - `style`: Changes that do not affect the meaning of the code (formatting, white-space, etc.).
  - `refactor`: Code changes that neither fix a bug nor add a feature.
  - `perf`: Improves performance.
  - `test`: Adds or updates tests.
  - `chore`: Changes to the build process or auxiliary tools.
  - `revert`: Reverts a previous commit.

- **Subject**: A brief description of the change. Should be in imperative mood (e.g., "Add", "Fix", "Update") and not end with a period.

### Examples

- `feat: Add login functionality`
- `fix: Resolve database connection issue`
- `docs: Update installation instructions`
- `style: Fix code formatting`
- `refactor: Simplify string manipulation logic`
- `perf: Optimize data retrieval`
- `test: Add unit tests for user registration`
- `chore: Update project dependencies`
- `revert: Revert "Add login functionality"`

## Linting

CI runs `flake8 src/` as a **blocking** step in both workflows. The rules it
enforces live in [`.flake8`](.flake8) at the repo root, so local runs and CI
always use the same rules.

**What is enforced:** flake8's full default rule set (pyflakes `F` checks for
bugs and dead code, plus pycodestyle `E`/`W` style checks) with a
**120-character** line limit. A few narrow, commented exceptions are listed in
`per-file-ignores` (imports after `sys.path` setup, and LLM prompt text whose
exact formatting is sent to the model).

**Before opening a PR**, run from the repo root with your venv active:

```bash
pip install flake8==7.4.1
flake8 src/
```

Most style problems can be fixed automatically:

```bash
pip install autopep8
autopep8 --in-place --recursive --max-line-length 120 src/
```

Review the result with `git diff` before committing.

**Exceptions:** fix the code when you can. If one line genuinely needs an
exception, add `# noqa: <CODE>` to that line. Add a `per-file-ignores` entry
in `.flake8` only with a comment explaining why.
