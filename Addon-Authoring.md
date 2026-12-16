[🇺🇸 English](Addon-Authoring) | [🇰🇷 한국어](애드온-작성)

The author lists each package in `addons-manifest.json` and supplies an `addon.json` in each indexed directory. Skill entries identify their package directory and `SKILL.md`. The user installs the source with `--addon-source`.

The Core installer registers addon observation hooks only for `SessionStart` and `PostToolUse`. The host calls a registered hook when its event occurs. Addons do not automatically receive Stop notices. Installation grants no additional authority to the model.

- [Addon guide](https://github.com/AidALL/ghost-alice/blob/main/docs/reference/addons.md)
- [Index schema](https://github.com/AidALL/ghost-alice/blob/main/skill-catalog/addon-schema.json)
- [Manifest validation](https://github.com/AidALL/ghost-alice/blob/main/_shared/addon_installer.py)
- [Install options](https://github.com/AidALL/ghost-alice/blob/main/docs/getting-started/installation.md)
- [Contribution requirements](https://github.com/AidALL/ghost-alice/blob/main/CONTRIBUTING.md)

---

[← Architecture](Architecture) · [Home](Home)
