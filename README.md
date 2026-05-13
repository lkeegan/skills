# SSC Agent Skills

Agent skills for SSC scientific-software workflows, usable from Claude Code, Codex CLI, and any other tool that reads `SKILL.md`.

## Install for Claude Code

During testing, use the personal repository:

```text
/plugin marketplace add lkeegan/skills
/plugin install new-python-project@ssc
```

Once this repository lives under the SSCIWR organization, use:

```text
/plugin marketplace add ssciwr/skills
/plugin install new-python-project@ssc
```

The marketplace name is `ssc`.

## Install for Codex CLI

Ask Codex to install the skill from GitHub. During testing:

```text
Install the skill at github.com/lkeegan/skills, path plugins/new-python-project/skills/new-python-project
```

After the repository is moved to SSCIWR:

```text
Install the skill at github.com/ssciwr/skills, path plugins/new-python-project/skills/new-python-project
```

Restart Codex after installing a skill.

## Install for Other Agents

Any agent that reads `SKILL.md` files can use these skills. Install the raw skill file into that agent's skills directory. For example, during testing:

```bash
mkdir -p ~/.codex/skills/new-python-project
curl -fsSL https://raw.githubusercontent.com/lkeegan/skills/main/plugins/new-python-project/skills/new-python-project/SKILL.md \
  -o ~/.codex/skills/new-python-project/SKILL.md
```

Use `https://raw.githubusercontent.com/ssciwr/skills/main/...` after the repository moves to SSCIWR.

## Available Skills

| Name | Description | Underlying tool |
| --- | --- | --- |
| `new-python-project` | Scaffold a new Python package using the SSC cookiecutter. | [`ssciwr/cookiecutter-python-package`](https://github.com/ssciwr/cookiecutter-python-package) |
| `new-cpp-project` | Placeholder for scaffolding a new C++ project using the SSC cookiecutter. | [`ssciwr/cookiecutter-cpp-project`](https://github.com/ssciwr/cookiecutter-cpp-project) |

## Contributing

Add each skill as a self-contained Claude Code plugin under `plugins/<name>/`. Each plugin should contain `.claude-plugin/plugin.json` and one or more skills under `skills/<skill-name>/SKILL.md`.

When adding a skill:

1. Add `plugins/<name>/`.
2. Add an entry to `.claude-plugin/marketplace.json`.
3. Keep the skill directory name and `SKILL.md` frontmatter `name` aligned.
4. Bump the plugin `version` when releasing updates.
5. Validate installation with Claude Code and Codex CLI.
