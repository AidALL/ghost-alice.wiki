# Addon Authoring

언어: [🇺🇸 English](addon-authoring) | 🇰🇷 한국어

Ghost-ALICE OS는 third-party capability에 열려 있습니다. 자체 skill을 addon으로 packaging하고, 자체 repository에 호스팅한 뒤 `bash install.sh --addon-source <path>`로 설치할 수 있습니다. 이 페이지는 installer가 검증하는 addon manifest 형식을 설명합니다.

Addon skill은 core Ghost-ALICE repository가 아니라 addon source repository에 둡니다. core repository는 addon-authoring 문서를 받지만 private addon skill 자체를 받지 않습니다.
## Contents

- [Two-file manifest](#two-file-manifest)
  - [addons-manifest.json (index)](#addons-manifestjson-index)
  - [addon.json (per addon)](#addonjson-per-addon)
- [Directory layout example](#directory-layout-example)
- [Rules The Installer Enforces](#rules-the-installer-enforces)
- [Installing](#installing)
- [Skill Quality](#skill-quality)


## Two-file manifest

addon source는 두 manifest layer를 제공합니다. top-level index와 per-addon manifest입니다.

### addons-manifest.json (index)

addon source root에 두고, 제공하는 모든 addon을 나열합니다.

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

- `manifest_version`: 반드시 `1`입니다.
- `addons`: addon 항목 배열입니다.
- `id`: 소문자, 숫자, 하이픈으로 이루어지며 문자로 시작합니다. pattern은 `^[a-z][a-z0-9-]*$`입니다.
- `path`: addon directory에 대한 상대 경로입니다. 절대 경로와 source root 밖으로 나가는 경로는 거부됩니다.
- `tags`: 선택적 문자열 배열입니다.

### addon.json (per addon)

각 addon directory, 즉 index의 `path` 안에 두고 addon과 skill을 설명합니다.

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

- `addon_id`: index에서 선언한 addon `id`와 같아야 합니다.
- `addon_version`: 비어 있지 않은 version 문자열입니다.
- `platforms`: 선택 항목입니다. 있으면 `claude` 또는 `codex`처럼 나열된 platform에만 설치합니다.
- `depends_on_core`: addon이 존재하기를 기대하는 core skill 이름의 선택적 배열입니다.
- `secrets`: shared secrets helper를 통해 읽는 secret key의 선택적 배열입니다.
- `skills`: 비어 있지 않은 배열입니다. 각 항목은 세 field가 필요합니다.
  - `source`: literal 문자열 `"skill"`이어야 합니다.
  - `name`: 소문자, 숫자, 하이픈(`^[a-z][a-z0-9-]*$`)입니다. core skill 이름이나 다른 addon skill과 충돌하면 안 됩니다.
  - `skill_dir`: addon directory 안에서 `SKILL.md`를 포함하는 상대 경로입니다.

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

## Rules The Installer Enforces

- index `id`와 `addon.json`의 `addon_id`는 일치해야 합니다.
- 모든 skill `name`은 core skill 및 다른 addon skill과 비교해 고유해야 합니다.
- 각 `skill_dir`는 `SKILL.md`를 포함해야 합니다.
- 경로는 상대 경로만 가능합니다. addon source 밖으로 벗어나는 경로는 거부됩니다.

## Installing

```bash
bash install.sh --addon-source /path/to/my-addon-source
bash install.sh --list-addons --addon-source /path/to/my-addon-source
```

첫 명령은 선택한 platform에 addon skill directory를 설치합니다. 현재 top-level installer는 addon dry-run을 제공하지 않습니다. 설치 전에 source에서 찾은 addon 항목을 확인하려면 `--list-addons`를 사용합니다. local addon source는 설치하려는 revision으로 이미 checkout되어 있어야 합니다.

## Skill Quality

addon skill은 loose prompt가 아니라 governed capability입니다. 각 `SKILL.md`는 focused하게 유지하고, 긴 detail은 `references/`에 두고, executable check는 `scripts/`에 두며, core skill과 같은 authoring guidance를 `CONTRIBUTING.md`와 README skill-authoring section에서 따릅니다.
