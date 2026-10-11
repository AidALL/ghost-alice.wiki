# 애드온 작성

Language: [English](addon-authoring) | 한국어

애드온 소스는 addons-manifest.json 인덱스와 인덱스가 가리키는 각 애드온 디렉터리의 addon.json으로 구성됩니다. 스킬 항목은 패키지 디렉터리와 SKILL.md를 지정합니다. 현재 필드와 검증은 아래 스키마, 설치기와 관리 패키지를 기준으로 확인해 주세요. 로컬 소스는 Core 설치기의 --addon-source로 설치하며, 설치가 실행 권한을 부여하지는 않습니다.

- [인덱스 스키마](https://github.com/AidALL/ghost-alice/blob/main/skill-catalog/addon-schema.json)
- [매니페스트 검증](https://github.com/AidALL/ghost-alice/blob/main/_shared/addon_installer.py)
- [설치 옵션](https://github.com/AidALL/ghost-alice/blob/main/docs/ko/getting-started/installation.md)
- [기여 조건](https://github.com/AidALL/ghost-alice/blob/main/CONTRIBUTING.md)
- [Ghost-ALICE Autopilot package](https://github.com/AidALL/ghost-alice-autopilot/tree/main/addons/autopilot-mode)
