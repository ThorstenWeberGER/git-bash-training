# Git pre-commit hooks

These pre-commit hooks block a commit that contains secrets, invalid YAML, failing Python or SQL lint, a dbt model that does not parse, or a large data file. They cover Python, SQL, dbt, YAML, and Snowflake workflows.

This page covers installation, configuration and troubleshooting. See [GIT_PRECOMMIT_HOOKS.md](../GIT_PRECOMMIT_HOOKS.md) for:

- Complete hook descriptions
- Use case explanations
- Script breakdowns
- Configuration examples

## Quick start

### 1. Install the hooks

Run the interactive installer, `install-hooks.sh`, and choose your preferred mode:

```bash
bash hooks/install-hooks.sh
```

The script asks you to choose one of two modes:

| | Option 1: GLOBAL (recommended) | Option 2: LOCAL |
|---|---|---|
| Location | `~/.git-hooks/` | `.git/hooks/` |
| Scope | Install once, use in ALL repositories | Install only for this repository |
| Best for | Multiple repositories, consistent standards across all projects | Single repository, custom hooks, offline environments, repository-specific customization |
| What it does | Creates `~/.git-hooks/` in your home folder, copies all hooks there, and sets `git config --global core.hooksPath ~/.git-hooks`. Git then uses these hooks in every repository. | Copies hooks to `.git/hooks/` in this repository only. |
| Other benefits | Automatic for all new repos you clone. Easy to update in one place. Shared by all team members on the same machine. | Hooks checked into version control. Works in cloned repositories. |

After a global installation, verify the config:

```bash
# Verify global config
git config --global core.hooksPath
# Output: /home/user/.git-hooks
```

### 2. Install dependencies

After installation, install the dependencies:

```bash
pip install flake8 sqruff dbt-snowflake
```

To install them per tool:

```bash
# YAML validation (Python included with most systems)
python3 --version

# Python linting
pip install flake8 black pylint

# SQL linting
pip install sqruff

# dbt validation
pip install dbt-snowflake
```

The Dependencies section below lists what each hook needs.

### 3. Test the hooks

```bash
# Test all hooks
.git/hooks/pre-commit

# Make an empty commit to verify hooks run
git commit --allow-empty -m "test"
```

## What each hook checks

### Secrets detection (`pre-commit-secrets.sh`)

Detects passwords, API keys, credentials and tokens. It blocks the commit if any secret pattern is found. The patterns include:

- `password=`, `SNOWFLAKE_PASSWORD`, `SNOWFLAKE_ACCOUNT`
- `token=`, `api_key=`, `AWS_SECRET`
- Any sensitive credentials

### YAML validation (`pre-commit-yaml.sh`)

Validates dbt YAML files and config files: all `.yml` and `.yaml` files. It checks for syntax errors (missing colons, bad indentation) and valid YAML structure. It blocks the commit if YAML syntax is invalid.

### Python linting (`pre-commit-python.sh`)

Runs flake8 and blocks the commit if linting fails. It checks for:

- Syntax errors
- Undefined variables
- Unused imports
- Style violations (line length, naming)
- PEP 8 compliance

Auto-fix the formatting with black:

```bash
black models/  # Auto-format
```

### SQL linting (`pre-commit-sqruff.sh`)

Runs sqruff with the Snowflake dialect and blocks the commit if SQL linting fails. It checks for:

- SQL syntax errors
- Formatting issues
- Jinja2 template validation
- Snowflake-specific rules

Auto-fix with:

```bash
sqruff fix models/
```

### dbt parse validation (`pre-commit-dbt.sh`)

Validates dbt models and configuration, and blocks the commit if dbt parse fails. It requires a valid `~/.dbt/profiles.yml`. It checks that:

- All `.sql` files parse correctly
- `ref()` and `source()` calls are valid
- There are no circular dependencies
- dbt_project.yml is valid
- Jinja2 expressions are valid in context

### Large file prevention (`pre-commit-large-files.sh`)

Blocks files over 5MB with these data extensions, because dbt projects should not store raw data:

- `.csv`, `.parquet`, `.xlsx`, `.xls`
- `.pkl`, `.tar`, `.gz`, `.zip`

If it blocks a file, you have three options:

```bash
# Option 1: Remove the file
git reset data.csv
rm data.csv

# Option 2: Add to .gitignore
echo "data.csv" >> .gitignore

# Option 3: Use git-lfs (if approved)
git lfs track "*.csv"
```

## File structure

```
hooks/
├── pre-commit                   # Main hook (orchestrates all checks)
├── pre-commit-secrets.sh        # Secrets detection
├── pre-commit-yaml.sh           # YAML validation
├── pre-commit-python.sh         # Python linting
├── pre-commit-sqruff.sh         # SQL linting
├── pre-commit-dbt.sh            # dbt validation
├── pre-commit-large-files.sh    # File size check
├── install-hooks.sh             # Interactive installer (global or local)
└── README.md                    # This file
```

## Configuration

### Customize the max file size

Edit `pre-commit-large-files.sh`:

```bash
# Change this line (size in bytes)
MAX_SIZE=5242880  # 5MB, change to 10485760 for 10MB
```

### Disable specific hooks

Edit `.git/hooks/pre-commit` and comment out the hooks you don't need:

```bash
# hooks=(
#   "pre-commit-secrets.sh"
#   # "pre-commit-yaml.sh"  # Disabled
#   "pre-commit-python.sh"
#   ...
# )
```

### Configure sqruff

Create `.sqruff` in the repo root:

```ini
[sqruff]
dialect = snowflake
templater = jinja
```

### Configure flake8

Create `.flake8` in the repo root:

```ini
[flake8]
max-line-length = 100
ignore = E203, W503
exclude = .git,__pycache__,.venv
```

## Managing global hooks

### View the global config

```bash
# Check where global hooks are installed
git config --global core.hooksPath

# Should output: /home/user/.git-hooks (or equivalent)
```

### Update global hooks

If you update the hooks in this repository, update the global installation:

```bash
bash hooks/install-hooks.sh   # choose option 1 (Global)
```

Or copy only specific files:

```bash
cp hooks/pre-commit-secrets.sh ~/.git-hooks/
chmod +x ~/.git-hooks/pre-commit-secrets.sh
```

### Disable global hooks temporarily

```bash
# Temporarily disable
git config --global --unset core.hooksPath

# Re-enable
git config --global core.hooksPath ~/.git-hooks
```

### Remove global hooks

```bash
# Remove the global hooks directory
rm -rf ~/.git-hooks

# Remove the git config
git config --global --unset core.hooksPath
```

### Use both global and local hooks

You can have both:

- Global hooks in `~/.git-hooks/` (for all repos)
- Local hooks in `.git/hooks/` (for this repo only)

Git will run both. Local hooks can override global behavior.

## Troubleshooting

### Verify hooks are installed

For global hooks:

```bash
# Check config
git config --global core.hooksPath

# Check directory
ls -la ~/.git-hooks/
```

For local hooks:

```bash
# Check this repo
ls -la .git/hooks/
```

### Hooks not running?

Check that they are executable. For global hooks:

```bash
ls -la ~/.git-hooks/
# Should show: -rwxr-xr-x (executable)
```

For local hooks:

```bash
ls -la .git/hooks/
# Should show: -rwxr-xr-x (executable)
```

To make them executable, for global hooks:

```bash
chmod +x ~/.git-hooks/pre-commit
chmod +x ~/.git-hooks/pre-commit-*.sh
```

For local hooks:

```bash
chmod +x .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit-*.sh
```

### Bypass hooks (emergency only)

```bash
git commit --no-verify -m "message"
```

Not recommended. Use this only in emergencies.

### Test a specific hook

```bash
bash .git/hooks/pre-commit-secrets.sh
bash .git/hooks/pre-commit-yaml.sh
# etc.
```

### Check what files will be tested

```bash
git diff --cached --name-only
```

### Other problems

- False positives: adjust the patterns in the relevant hook script.
- Performance issues: disable unnecessary hooks or optimize conditions.
- Missing dependencies: follow the installation steps above.

## Dependencies

| Hook | Required | Install |
|------|----------|---------|
| Secrets | - | Built-in |
| YAML | Python 3.x | `python3 --version` |
| Python | flake8 | `pip install flake8` |
| SQL | sqruff | `pip install sqruff` |
| dbt | dbt-snowflake | `pip install dbt-snowflake` |
| Large Files | - | Built-in |

All in one:

```bash
pip install flake8 black sqruff dbt-snowflake
```

## Best practices

Do:

- Run hooks before important commits
- Fix issues suggested by hooks
- Keep hooks enabled for quality control
- Update dependencies regularly

Don't:

- Disable hooks permanently
- Bypass hooks with `--no-verify`
- Commit secrets or large data files
- Ignore hook error messages

## Integration with CI/CD

These hooks only run locally, on developer machines. They do not run in CI/CD pipelines. Global hooks are for local development only, so always enforce the same checks in CI/CD as well:

- **Run the hooks in CI** to catch issues before they're pushed. Use the same scripts in your CI pipeline, and run them before allowing merges to main.
- **Enforce branch rules** to require passing checks before a merge. Use GitHub/GitLab branch protection rules and require status checks to pass.
- **Use the pre-commit framework** (`pip install pre-commit`) for easier management. It tracks which hook versions were used and shares configuration across the team.
