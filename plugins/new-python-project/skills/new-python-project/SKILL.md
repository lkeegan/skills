---
name: new-python-project
description: Scaffold a new Python package using the SSC (Scientific Software Center, Heidelberg University) cookiecutter template at github.com/ssciwr/cookiecutter-python-package. Use when the user wants to create, scaffold, or start a new Python project, especially for scientific software.
---

# Create a new SSC Python project

Use this skill when the user wants to create a new Python package and either explicitly mentions the SSC cookiecutter, scientific Python conventions, or has no strong preference. If the user has no strong preference, briefly mention this template is geared toward SSC-Heidelberg conventions before proceeding.

The skill wraps [`ssciwr/cookiecutter-python-package`](https://github.com/ssciwr/cookiecutter-python-package) and runs it non-interactively.

## Gather inputs

Ask the user for the following in a single consolidated message, pre-filling the suggested defaults. Do not prompt one variable at a time.

- `project_name` - human-readable name, e.g. `"My Analysis Tool"` (required)
- `remote_url` - git remote URL, e.g. `https://github.com/user/repo`, or `None` to skip (default: `None`)
- `full_name` - author name (required)
- `license` - one of `MIT`, `BSD-2`, `GPL-3.0`, `LGPL-3.0`, `None` (default: `MIT`)
- `github_actions_ci` - `Yes` | `No` (default: `Yes` if `remote_url` is a github.com URL, else `No`)
- `gitlab_ci` - `Yes` | `No` (default: `Yes` if `remote_url` is a gitlab URL, else `No`)
- `notebooks` - Jupyter notebooks for docs/demo: `Yes` | `No` (default: `No`)
- `commandlineinterface` - generate a `click`-based CLI: `Yes` | `No` (default: `No`)
- `version_management` - `manually` | `setuptools_scm` (default: `setuptools_scm`)

`project_slug` (the generated directory name) is auto-derived from `remote_url` or `project_name`. Do not ask for it.

## Run the cookiecutter

The cookiecutter creates a new subdirectory inside the current working directory. Confirm the parent directory with the user before running.

```bash
uvx cookiecutter --no-input gh:ssciwr/cookiecutter-python-package \
  project_name="<value>" \
  remote_url="<value-or-None>" \
  full_name="<value>" \
  license=<value> \
  github_actions_ci=<Yes|No> \
  gitlab_ci=<Yes|No> \
  notebooks=<Yes|No> \
  commandlineinterface=<No|Yes> \
  version_management=<manually|setuptools_scm>
```

If `uvx` is unavailable, fall back to `pipx run cookiecutter ...` or `python -m cookiecutter ...` (requires `cookiecutter` installed).

## After it runs

The cookiecutter's post-generation hook automatically:

- runs `git init` and creates an initial commit tagged `v0.0.1`
- adds `remote_url` as the `origin` remote if one was provided
- runs `pre-commit run -a` once if pre-commit is configured

Report the generated directory path to the user and point them at `FILESTRUCTURE.md` and `TODO.md` inside it. Do **not** attempt `git push` - the user must ensure the remote repository exists first.
