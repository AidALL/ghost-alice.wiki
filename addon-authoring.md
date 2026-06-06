# Addon Authoring

Language: 🇺🇸 English | [🇰🇷 한국어](addon-authoring_ko)

Ghost-ALICE OS is open to third-party capabilities. You can ship your own skills as an addon, host them in your own repository, and install them with `bash install.sh --addon-source <path>`. This page documents the addon manifest format that the installer validates.

Addon skills live in your own repository, not in the core Ghost-ALICE repository. The core repository accepts addon-authoring documentation, not your private addon skills.
## Contents

- [Two-file manifest](#two-file-manifest)
  - [addons-manifest.json (index)](#addons-manifestjson-index)
  - [addon.json (per addon)](#addonjson-per-addon)
- [Directory layout example](#directory-layout-example)
- [Rules the installer enforces](#rules-the-installer-enforces)
- [Installing](#installing)
- [Skill quality](#skill-quality)


## Two-file manifest

An addon source provides two manifest layers: a top-level index and a per-addon manifest.

### addons-manifest.json (index)

Place this at the root of your addon source and list every addon you ship.

```json
{
  "manifest_version": 1,
  "addons": [
    {
      "id": "my-addon",
      "path": "addons/my-addon",
      "tags": ["domain", "example"]
    }
  ]
}
```

- `manifest_version`: must be `1`.
- `addons`: an array of addon entries.
- `id`: lowercase letters, digits, and hyphens, starting with a letter (the pattern is `^[a-z][a-z0-9-]*$`).
- `path`: a relative path to the addon directory. Absolute paths and paths that escape the source root are rejected.
- `tags`: an optional string array.

### addon.json (per addon)

Place this inside each addon directory (the `path` from the index) and describe the addon and its skills.

```json
{
  "addon_id": "my-addon",
  "addon_version": "1.0.0",
  "platforms": ["claude", "codex"],
  "depends_on_core": ["task-router"],
  "secrets": [],
  "skills": [
    {
      "source": "skill",
      "name": "my-skill",
      "skill_dir": "skills/my-skill"
    }
  ]
}
```

- `addon_id`: must equal the `id` declared for this addon in the index.
- `addon_version`: a non-empty version string.
- `platforms`: optional. When present, the addon installs only for a listed platform, such as `claude` or `codex`.
- `depends_on_core`: an optional array of core skill names your addon expects to be present.
- `secrets`: an optional array of secret keys your addon reads through the shared secrets helper.
- `skills`: a non-empty array. Each entry needs three fields:
  - `source`: must be the literal string `"skill"`.
  - `name`: lowercase letters, digits, and hyphens (`^[a-z][a-z0-9-]*$`). It must not collide with a core skill name or with another addon skill.
  - `skill_dir`: a relative path inside the addon directory that contains a `SKILL.md`.

## Directory layout example

```text
my-addon-source/
  addons-manifest.json
  addons/
    my-addon/
      addon.json
      skills/
        my-skill/
          SKILL.md
          references/
          scripts/
```

## Rules the installer enforces

- The index `id` and the `addon.json` `addon_id` must match.
- Every skill `name` must be unique against core skills and against other addon skills.
- Each `skill_dir` must contain a `SKILL.md`.
- Paths are relative only. A path that escapes the addon source is rejected.

## Installing

```bash
bash install.sh --addon-source /path/to/my-addon-source
bash install.sh --list-addons --addon-source /path/to/my-addon-source
```

The first command installs addon skill directories for the selected platform. The current top-level installer does not expose addon dry-run; use `--list-addons` to inspect the addon entries found in the source before installing. Local addon sources should already be checked out at the revision you want to install.

## Skill quality

An addon skill is still a governed capability, not a loose prompt. Keep each `SKILL.md` focused, put long detail in `references/`, put executable checks in `scripts/`, and follow the same authoring guidance as core skills in `CONTRIBUTING.md` and the README skill-authoring section.
