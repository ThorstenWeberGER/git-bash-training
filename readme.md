![Bash training for analytics and data engineering: from chmod +x to scheduled pipelines in GitHub Actions. The top card takes apart the README's example of a bash command an AI agent asks you to allow. The bottom card shows the roadmap's 8 phases in order, each with a command its exercises use](docs/hero-banner.png)

# Bash training for analytics & data engineering

A hands-on bash roadmap that takes you from absolute beginner to production-ready data pipeline engineer.

Every AI coding agent (Claude Code, Cursor, Copilot) asks you to approve bash commands before it runs them. This repo is how you learn to read what you're approving, and to master bash scripting for real-world analytics and data engineering work. It runs in 8 progressive phases, from your first script to pipelines deployed with GitHub Actions.

## Table of contents

- [Why bash matters more in the AI era](#why-bash-matters-more-in-the-ai-era)
- [Why bash for data work](#why-bash-for-data-work)
- [Who this is for](#who-this-is-for)
- [What you'll learn](#what-youll-learn)
- [Requirements](#requirements)
- [Getting started (5 minutes)](#getting-started-5-minutes)
- [How to use this repository](#how-to-use-this-repository)
- [Typical weekly progress](#typical-weekly-progress)
- [What you get after completing this](#what-you-get-after-completing-this)
- [Repository structure](#repository-structure)
- [Contributing](#contributing)
- [License](#license)

## Why bash matters more in the AI era

AI coding tools did not remove the terminal. They put a permission dialog in front of it. Open any of them and it will ask you something like this before every file edit, script run or git operation:

> **Bash**: `rm -rf ./dist && curl -s https://api... | jq '.data[]' | tail -n +2` Allow?

You get two buttons: **Allow** or **Deny**. If you're honest, most days you hit Allow the way you accept cookie banners. Not because you evaluated the command, but because stopping to think is slower than trusting the machine.

Every "agentic" tool writing code on your machine is running bash underneath: the same `rm`, `sed`, `curl`, `grep` and `git` that existed before any of this. The interface changed. What executes against your filesystem, your repo and your credentials did not.

Bash decides what that prompt is worth:

- **Without bash,** every prompt looks the same: an unreadable string you either trust or don't. You click Allow because Deny feels like it might break something you don't understand either. At that point you are rubber-stamping code, not reviewing it.
- **With bash,** the permission prompt does its job as a real review step. You *direct* the AI instead of hoping it behaves. You catch the dangerous `rm -rf`, the credential piped into a log file, and the script quietly downloading something from a URL nobody checked.

AI did not make bash optional. It made bash more important: bash now stands between "the agent did something" and "I understood what the agent did." This course and the [pre-commit hooks](GIT_PRECOMMIT_HOOKS.md) in this repo give you that understanding.

## Why bash for data work

If you work with data, whether you build semantic models, manage ETL pipelines or automate analytics workflows, bash is your most powerful tool. Unlike GUI-based tools, bash lets you:

- Automate everything: run data pipelines on schedule without human intervention.
- Process data at scale: handle gigabytes of data with simple, efficient commands.
- Build reproducible workflows: version control your data operations with git.
- Deploy with confidence: GitHub Actions makes automating your work trivial.
- Work anywhere: local machine, servers, cloud. Bash runs everywhere.

In day-to-day terms, bash is the difference between these:

| Without bash | With bash |
|---|---|
| Spending 2 hours manually processing files each week | Running it automatically while you sleep |
| Error-prone manual data validation | Automated quality checks on every change |
| Scattered Excel workflows and manual steps | Reproducible, version-controlled pipelines |

Every exercise uses **real analytics engineering scenarios**: cleaning data, validating pipelines, aggregating metrics, building ETL jobs, and automating deployments.

## Who this is for

You don't need to know bash already. Phase 1 teaches you the basics.

**Analytics engineers** working with:

- Semantic models and BI tools (Power BI, Tableau, Looker)
- dbt, SQL, Python-based data pipelines
- Data validation and quality checks
- Scheduled data processing

**Data engineers** building:

- ETL/ELT pipelines
- Data transformation workflows
- API integrations
- Monitoring and alerting systems
- CI/CD pipelines for data projects

**Anyone else** who wants to:

- Automate repetitive file and data operations
- Process CSV, JSON, SQL data efficiently
- Deploy scripts to production with GitHub Actions
- Master the command line for data work

If you work in Power BI, use bash to automate data prep before Power BI loads it, validate data quality, and run scheduled pipelines.

## What you'll learn

The roadmap has 8 progressive phases and 33 numbered exercises:

| Phase | Topic | What you'll do |
|-------|-------|---|
| **1** | Script Execution Fundamentals | Create, make executable, and run bash scripts safely |
| **2** | Bash Fundamentals for Data Work | Navigate files, process text, pipe commands, handle data formats |
| **3** | Variables, Arrays, & Control Flow | Write dynamic scripts with loops, conditionals, and data structures |
| **4** | Data Transformation & Cleansing | Clean messy data, validate quality, convert formats |
| **5** | Data Aggregation & Analytics | Group data, calculate statistics, analyze trends |
| **6** | ETL Automation | Build production pipelines with error handling and logging |
| **7** | Advanced Data Engineering | Extract from APIs/databases, build validation frameworks |
| **8** | GitHub Actions & CI/CD | Automate everything: scheduled jobs, validation, deployment |

Each phase builds on the previous one. You don't jump to "GitHub Actions" without understanding variables and loops first. Master one phase, then move to the next:

```
Phase 1: Foundations
   ↓
Phase 2: Core Commands
   ↓
Phase 3: Programming Logic
   ↓
Phase 4-5: Data Analysis
   ↓
Phase 6: Automation
   ↓
Phase 7: Advanced Integration
   ↓
Phase 8: Production Deployment
```

### Skills you'll gain

Core skills:

- Text processing: `grep`, `sed`, `awk` to slice and transform any data
- Data pipeline building: extract, transform, load, validate, schedule
- File automation: batch processing, file organization, data movement
- Error handling: build production-ready scripts
- Logging and monitoring: track data quality and pipeline health

Integration skills:

- API data extraction: pull data from REST APIs, parse JSON, handle auth
- Database queries: extract data directly from SQL databases
- Git workflows: version control your data definitions and SQL
- GitHub Actions: automate with CI/CD pipelines

Analytics-specific skills:

- CSV/JSON processing: the most common data formats in analytics
- Data validation: ensure quality before it hits your BI tool
- Scheduled processing: run daily/hourly jobs without manual work
- Power BI integration: automate data refresh and validation workflows

## Requirements

Required:

- Bash (comes with Git Bash on Windows, macOS, Linux)
- Git (for version control)
- Text editor (VS Code, Sublime, etc.)

Optional, for the advanced phases:

- `jq` for JSON processing (Phase 7)
- SQLite for database practice (Phase 7)
- A GitHub account for CI/CD workflows (Phase 8)

Supported platforms: Windows (Git Bash), macOS, Linux, and WSL (Windows Subsystem for Linux).

You can't use PowerShell instead. Bash is better for data work and required for this course, and Git Bash makes it work on Windows.

## Getting started (5 minutes)

### 1. Clone or download

```bash
git clone https://github.com/ThorstenWeberGER/git-bash-training
cd git-bash-training
```

### 2. Verify your Git Bash setup

```bash
# Check which bash you're using
which bash
# Should show: /usr/bin/bash (Git Bash)

# Check bash version
bash --version
```

### 3. Open the roadmap

```bash
# Read the complete training guide
cat bash-analytics-engineering-roadmap.md
```

### 4. Start Phase 1

```bash
# Create your first script
cat > hello.sh << 'EOF'
#!/bin/bash
echo "Hello from bash!"
EOF

# Make it executable
chmod +x hello.sh

# Run it
./hello.sh
# Output: Hello from bash!
```

### 5. Move to Phase 2

Continue with the exercises in `bash-analytics-engineering-roadmap.md`.

## How to use this repository

### 1. Start with Phase 1

Phase 1 teaches script execution: how to create and run scripts.

```bash
# Understand how to create and run scripts
chmod +x script.sh
./script.sh
```

### 2. Work through each phase in order

For each phase:

- Read the phase introduction
- Complete all exercises
- Review the solutions
- Practice by modifying the examples

Phase 2 gets you comfortable with bash. Phase 3 has you write actual programs. If you get stuck, compare your attempt to the worked code and understand the difference. Of the 33 exercises, 19 have a separate solution block. The other 14, all but one in Phases 7 and 8, show the code with the task.

### 3. Work in Git Bash

This repo is pre-configured for Git Bash on Windows:

```bash
# Git Bash automatically uses your bash environment
./hello.sh
```

### 4. Run exercises locally

All exercises run on your machine:

```bash
# Phase 2: Process CSV files
tail -n +2 customers.csv | cut -d',' -f2,3

# Phase 3: Write scripts with loops
for product in "${products[@]}"; do
  echo "Processing: $product"
done

# Phase 6: Build ETL pipelines
./etl_pipeline.sh

# Phase 8: Automate with GitHub Actions
git push  # Triggers your workflow
```

### 5. Apply it to real work

- Take a data processing task from your actual job
- Break it down into steps
- Build a bash solution using what you've learned
- Commit to git, run in GitHub Actions

Build something real for your job, then share and iterate: improve your scripts over time.

## Typical weekly progress

Plan on 4-6 weeks if you do it seriously, at a few hours per week. In 6 weeks, you'll be building production-ready data pipelines.

| Week | Phases | What you work on | Confidence (out of 5) |
|---|---|---|---|
| 1 | 1-2 (Foundations) | Running scripts, navigating files, basic text processing | 2 |
| 2 | 3 (Programming) | Variables, loops, conditionals; you can now write real scripts with logic | 3 |
| 3 | 4-5 (Data Work) | Processing CSV/JSON, aggregations; solving real analytics problems with bash | 4 |
| 4-5 | 6-7 (Automation) | Building complete ETL pipelines; error handling, logging, validation | 4 |
| 6 | 8 (Deployment) | GitHub Actions, scheduled jobs; automating your real work | 5 |

## What you get after completing this

### Immediate skills

- Write and run bash scripts with confidence
- Process and transform any data format
- Build production-ready pipelines
- Automate repetitive tasks in minutes

### Career benefits

- Faster at your job: automate tasks that used to take hours
- More reliable systems: error handling and validation built in
- Reproducible work: everything versioned in git
- Competitive advantage: most analysts don't know bash deeply
- Ready for larger roles: the Data Engineer / Platform Engineer transition
- AI-tool fluency: read and evaluate what Claude Code, Cursor, or Copilot ask permission to run, instead of clicking "Allow" blind

### Real-world scenarios you'll handle

Daily data processing:

```
Raw data arrives → Validate → Clean → Transform → Load to warehouse
All automated, logs tracked, errors alerted
```

Data quality:

```
Before data hits Power BI, run automated checks
Reject bad data, quarantine issues, send alerts
```

Multi-source integration:

```
Extract from API → Query database → Process CSV files
Combine, deduplicate, validate → Output to data lake
```

Scheduled analytics:

```
Every morning at 2 AM → Run aggregation pipeline
Generate summary tables → Update dashboards → Send reports
```

Continuous validation:

```
Every commit → GitHub Actions validates changes
Test data transformations → Check for schema breaks
Deploy only if all checks pass
```

## Repository structure

```
git-bash-training/
├── readme.md (you are here)
├── .claude/
│   └── settings.json (Git Bash configuration)
├── bash-analytics-engineering-roadmap.md (complete training guide)
├── GIT_PRECOMMIT_HOOKS.md (pre-commit hooks reference guide)
├── echo_names.sh, read_variables.sh (example exercise scripts)
├── list-github-repos.sh (example exercise script: GitHub API + CSV export)
├── list_names.txt, list_names.csv (sample input data)
├── .sqruff (sqruff SQL linter config, used by hooks/pre-commit-sqruff.sh)
└── hooks/
    ├── pre-commit (main hook, orchestrates all checks)
    ├── pre-commit-*.sh (secrets, yaml, python, sqruff, dbt, large-files checks)
    ├── install-hooks.sh (interactive installer: global or local)
    └── README.md
```

## Contributing

Found an error? Missing an exercise? Open an issue or a pull request on GitHub.

## License

This training material is MIT licensed: use it, modify it, share it. See [LICENSE](LICENSE).
