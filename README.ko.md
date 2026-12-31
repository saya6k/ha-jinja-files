# Jinja Files

[![Built with Claude Code](https://img.shields.io/badge/Built%20with%20Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/code)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/saya6k)

HA 상태, 설치된 애드온, HACS 컴포넌트를 템플릿 컨텍스트로 사용하여 **`<config>/templates/` 아래의 모든 `.j2` 파일**을 대응하는 위치로 렌더링하는 Home Assistant 커스텀 통합입니다.

[custom-components/readme](https://github.com/custom-components/readme)(Joakim Sørensen / @ludeeus)에서 포크하여 `README.md`에만 국한되지 않도록 일반화했습니다. 또한 upstream 이슈 [#116](https://github.com/custom-components/readme/issues/116)(`hass.components` 제거) 및 [#104](https://github.com/custom-components/readme/issues/104)(Supervisor addons API 지원 중단) 수정 사항이 포함되어 있습니다.

## 동작 방식

```
<config>/templates/README.md.j2              ──▶  <config>/README.md
<config>/templates/docs/index.md.j2          ──▶  <config>/docs/index.md
<config>/templates/docs/platform/network.md.j2 ──▶ <config>/docs/platform/network.md
```

소스 경로의 `.j2` 접미사만 제거되며, 나머지(디렉터리 구조, 파일명, 확장자)는 1:1로 매핑됩니다.

## 템플릿 컨텍스트

각 템플릿은 다음 변수들로 렌더링됩니다(순수 Jinja2 — **`now()` 같은 HA 템플릿 헬퍼는 사용할 수 없으며**, 아래 목록만 제공됩니다):

| 변수 | 타입 | 설명 |
| --- | --- | --- |
| `states` | `AllStates` | HA 템플릿과 동일합니다 — `states('sensor.foo')`, `states.sensor`, `states \| count` 등 |
| `addons` | `list[dict]` | 설치된 Supervisor 애드온 목록입니다. `name`, `slug`, `version`, `state`, `version_latest`, `update_available`, `repository`, `description` 등의 키를 포함합니다. |
| `hacs_components` | `list[dict]` | HACS로 다운로드된 저장소 목록입니다. `category`(`integration` / `plugin` / `theme` / …), `name`, `documentation`, `description`, `full_name` 등의 키를 포함합니다. |
| `custom_components` | `list[dict]` | 로드된 커스텀 통합 목록입니다. 키: `domain`, `name`, `documentation`, `version`, `codeowners`. |

## 서비스

```yaml
service: jinja_files.render
```

단일 템플릿만 렌더링하려면 선택적 파라미터를 지정합니다:

```yaml
service: jinja_files.render
data:
  path: docs/index.md.j2     # templates/ 기준 상대 경로
```

기본적으로 이미 존재하는 출력 파일은 **건너뜁니다**. 기존 파일을 덮어쓰려면 `override: true`를 전달합니다:

```yaml
service: jinja_files.render
data:
  override: true
```

<!-- ha-marketplace:exclude-start -->
## 설치

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=saya6k&repository=ha-jinja-files&category=integration)

1. 이 저장소를 HACS 커스텀 저장소(Integration 카테고리)로 추가합니다.
2. **Jinja Files**를 설치합니다.
3. Home Assistant를 재시작합니다.
<!-- ha-marketplace:exclude-end -->

## 사용법

1. `<config>/templates/` 아래에 `*.j2` 파일을 둡니다.
2. 서비스를 호출합니다.

자동화 예시(예: 매일 밤 실행):

```yaml
trigger:
  - platform: time
    at: '03:00:00'
action:
  - service: jinja_files.render
```

## upstream `readme`와의 차이점

| 항목 | `readme` | `jinja_files` |
| --- | --- | --- |
| 출력 | `templates/README.j2` → `README.md`만 지원 | `templates/` 아래의 모든 `*.j2` → `.j2`만 제거한 상대 경로 |
| 파일명 규칙 | 하드코드 | `.j2` 확장자 제거 |
| 단일 파일 모드 | 없음 | `path:` 서비스 파라미터 |
| Supervisor API | `hass.components.hassio` (최신 HA에서 동작하지 않음) | `homeassistant.components.hassio.get_addons_info` |
| 애드온 목록 소스 | `supervisor_info.addons` (지원 중단) | `get_addons_info(hass)` |
| Lovelace YAML 변환 | 선택 사항 | 제거됨 (범위 외) |

## 라이선스

MIT. [LICENSE](LICENSE)를 참고하세요.
