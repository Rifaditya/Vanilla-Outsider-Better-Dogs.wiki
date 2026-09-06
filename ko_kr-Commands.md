# Brigadier 명령어 세트 레퍼런스

*[[홈|ko_kr-Home]] / 명령어*

---

## 💻 Brigadier 명령어 세트 및 구문 사양

서버 관리자(권한 레벨 2 / `LEVEL_GAMEMASTERS`)는 기본 명령어를 통해 서버 규칙을 관리하고 디버그 시나리오를 실행할 수 있습니다:

### 1. 동적 GameRule 관리 (`/gamerule`)
서버 설정은 Minecraft 기본 `/gamerule` 명령어를 사용하여 언제든지 동적으로 업데이트할 수 있습니다:

```
/gamerule betterdogs:bd_friendly_fire_protection false
/gamerule betterdogs:bd_wolf_min_scale_percent 80
/gamerule betterdogs:bd_debugging true
```

### 2. 내장 Brigadier 디버그 명령어 트리 (`/betterdogs`)

`/betterdogs` 명령어 트리는 AI 동작 및 시나리오 테스트를 위한 고급 디버그 도구를 제공합니다. 하위 명령어는 `/gamerule betterdogs:bd_debugging true`로 활성화됩니다:

```
/betterdogs debug personality <targets> <type>
/betterdogs debug action <targets> <actionType> [secondaryTarget]
/betterdogs debug territory
```

* **`/betterdogs debug personality <targets> <normal|aggressive|pacifist>`**: 선택한 대상 늑대의 성격 특성을 동적으로 강제 변경합니다.
* **`/betterdogs debug action <targets> <actionType> [secondaryTarget]`**: 대상 늑대에게 특정 소셜 동작(`howl`, `zoomies`, `beg`, `fetch` 등)을 즉시 실행하도록 명령합니다.
* **`/betterdogs debug territory`**: 플레이어 주변에 야생 무리 영역 분쟁 시나리오를 스폰하여 전투, 통합, 후퇴 AI를 테스트합니다.

---

*로 돌아가기 [[홈|ko_kr-Home]] | 보기 [[네임스페이스 게임 규칙 레퍼런스|ko_kr-GameRules]]*
