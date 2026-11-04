# HUD 및 진단 가이드

*[[홈|ko_kr-Home]] / HUD 및 진단*

---

## 🔍 Jade (WTHIT) HUD 오버레이 연동

**Vanilla Outsider: Better Dogs**는 **Jade (WTHIT)** 전용 플러그인(`BetterDogsJadePlugin`)을 내장하여 늑대를 바라볼 때 실시간 진단 정보를 표시합니다:

```
┌──────────────────────────────────────────────┐
│  늑대 [공격적]                           │
│  체력: ❤❤❤❤❤❤❤❤❤❤ (20/20)               │
│  좋아하는 간식: 익힌 돼지고기             │
│  상태: 경비 중 (초소: 12, 64, -145)      │
└──────────────────────────────────────────────┘
```

### HUD 요소

| HUD 요소 | 로컬라이제이션 키 | 설명 |
| :--- | :--- | :--- |
| **성격 배지** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_info` | 현재 활성화된 성격(일반, 공격적, 평화주의) 표시. |
| **근친교배 경고** | `betterdogs.jade.inbred` | 근친교배 페널티가 있을 시 경고 배지 표시. |
| **특별 간식 표시** | `betterdogs.jade.treat` | 발견된 해당 늑대의 가장 좋아하는 간식 표시. |
| **동적 체력 바** | `config.jade.plugin_vanilla-outsider-better-dogs.wolf_health` | 성격 체력 보너스를 정확히 반영한 최대 체력 바 렌더링. |

---

## ✨ 시각 파티클 및 경보 강도

### 1. 경비 경보 파티클 (`guardParticleDensity`)
경비 모드 늑대는 초소 위치를 나타내는 파티클을 은은하게 방출합니다:
* **모드**: `off`, `low`, `medium` (기본값), `high`.
* **설정 방법**: 클라이언트 GUI 또는 `config/betterdogs.json`에서 조정.

### 2. 열성 개체 파티클 (`bd_show_runt_particles`)
* **동작**: 활성화 시 (`/gamerule betterdogs:bd_show_runt_particles true`), 열성 늑대가 썩은 고기 파티클을 방출합니다.

---

## 🛠️ 디버그 막대 및 진단 관리

디버그 모드(`/gamerule betterdogs:bd_debugging true`) 활성화 시 관리자 단축 기능이 해제됩니다:

### 바닐라 디버그 막대 (Debug Stick) 단축키
* **성격 순환 변경**: 디버그 막대로 늑대 우클릭 시 성격 순환 (`NORMAL` -> `AGGRESSIVE` -> `PACIFIST`).
* **크기 순환 변경**: 웅크린 상태에서 디버그 막대로 늑대 우클릭 시 신체 렌더링 크기 순환.
---

## 📋 콘솔 진단 및 NeoForge 알림 안내

* NeoForge 시작 시 출력되는 안전한 권장 알림에 대한 자세한 내용은 [[버전 호환성 매트릭스|ko_kr-Version-Compatibility]]를 참고하십시오.

---
*로 돌아가기 [[홈|ko_kr-Home]]*
