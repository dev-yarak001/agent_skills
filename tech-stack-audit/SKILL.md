---
name: tech-stack-audit
description: Inspect a codebase and report its technology stack. Default is --summary (confirmed stack keywords by category). Use --keywords for one line of keywords grouped by category, with no category names. Use --detail for the full evidence-backed architecture report.
---

# Tech Stack Audit

Inspect the project codebase and report the technology stack. Change only the output. The inspection steps stay the same for every mode.

## Arguments

Read the user message for one mode flag.

| Flag | Output |
|------|--------|
| `--summary` | Confirmed stack keywords, grouped by category. **Default** when no flag is present. |
| `--keywords` | One line of keywords only. Separate categories with ` / `. Separate keywords inside a category with `, `. Do not print category names. |
| `--detail` | Full structured report with role, evidence file, and implementation notes. |

- If more than one flag is present, use the last flag.
- Ignore unknown flags. Do not change the inspection because of them.

## Workflow

1. Inspect the top-level directory. Ignore build, cache, and vendor directories (`node_modules`, `.git`, `venv`, `__pycache__`, `dist`, `build`).
2. Read dependency and manifest files first (`package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`, and similar files).
3. Check container, orchestration, CI/CD, and config files (`Dockerfile`, `compose*.yaml`, `.github/workflows`, `.env.example`, and similar files).
4. Verify actual use in source files for key frameworks, databases, queues, and AI/ML/serving components. Do not rely only on declared dependencies.
5. Do not guess versions or tools that are not in the repository. In `--detail`, mark unknowns as `Unconfirmed`. In `--summary` and `--keywords`, omit unconfirmed items.

Use these categories in this order in every mode. Print the category names in `--summary` and `--detail` only. In `--keywords`, keep this order and do not print the names:

1. Language and Runtime
2. Frameworks and Libraries
3. Data Stores and Messaging
4. Infrastructure, Deployment, and AI Serving
5. Entry Points

## Output: `--summary` (default)

Output confirmed major stack keywords only. Group them with the headings below. Keep each item a short keyword. Add a version only when a file in the repository states it (example: `Python 3.11`).

- Do not add role text, evidence paths, or implementation notes.
- Do not write `Unconfirmed`.
- Omit a heading when that category has no confirmed item.
- Keep the heading order below.

```markdown
## Technology Stack Summary

- **Language and Runtime**: <keyword>, <keyword>
- **Frameworks and Libraries**: <keyword>, <keyword>
- **Data Stores and Messaging**: <keyword>, <keyword>
- **Infrastructure, Deployment, and AI Serving**: <keyword>, <keyword>
- **Entry Points**: `<path>`, `<path>`
```

Put the main entry files or modules under **Entry Points** (example: `app/main.py`). List at most five entry points. Choose the ones that start the application, batch jobs, or serving.

## Output: `--keywords`

Output exactly one line. Print keywords only. Do not print category names, a title, bullets, role text, evidence paths, or implementation notes. Do not write `Unconfirmed`.

- Each category is one group of keywords: `<keyword>, <keyword>`.
- Separate groups with ` / ` (space, slash, space).
- Separate keywords inside a group with `, ` (comma, space).
- Omit a category that has no confirmed keyword.
- Keep the category order above.
- Do not wrap entry paths in backticks. List at most five entry points.
- A path may contain `/` (example: `batch_process/batch_train.py`). That slash is part of the path. The group separator is only ` / `.

```text
Python 3.11, Node.js / FastAPI, React / PostgreSQL, Redis / Docker / app/main.py, worker.py
```

## Output: `--detail`

Use this format. State the evidence file for each confirmed item. Mark unknowns as `Unconfirmed`.

- **Language and Runtime** (version, runtime environment)
- **Frameworks and Libraries** (role, evidence file)
- **Data Stores and Messaging** (database, cache, broker, integration)
- **Infrastructure, Deployment, and AI Serving** (containers, orchestration, model and inference setup)
- **Key Entry Points and Implementation Notes**
