# 발전 과제 가이드

*[[홈|ko_kr-Home]] / 발전 과제*

---

## 🏆 농사 탭 발전 과제 트리 구조

**Vanilla Outsider: Better Dogs**는 Minecraft의 「농사 (Husbandry)」 탭에 13개의 맞춤 발전 과제를 직접 통합합니다:

```
[농사 루트 과제]
  └── On Guard!
        ├── A Pack of Guardians
        └── On Patrol
  └── A Pack of Personalities
  └── Keep it in the family
        ├── Fresh Blood
        └── A Fresh Start
  └── Double Trouble
        ├── Triple Threat
        │     └── Puppy Rain
        └── Litter Legend
  └── Looking for a Home
  └── Self-Service
```

---

## 📜 전체 발전 과제 참조 표

| 과제 제목 | 프레임 | 아이콘 | 달성 조건 및 판정 기준 | 상위 과제 |
| :--- | :---: | :---: | :--- | :--- |
| **경계 태세! (On Guard!)** | 일반 (Task) | `minecraft:bone` | 웅크린 상태에서 뼈로 길들인 늑대를 처음으로 경비 모드에 돌입시킵니다. | 농사 루트 |
| **수호자 무리 (A Pack of Guardians)** | 목표 (Goal) | `minecraft:iron_sword` | **모든 성격** (일반, 공격적, 평화주의)의 늑대를 각각 1마리 이상 경비 모드로 지정합니다. | 경계 태세! |
| **순찰 중 (On Patrol)** | 목표 (Goal) | `minecraft:shield` | 경비 중인 공격적 늑대가 12블록 순찰 반경 내의 적대 몬스터를 처치하게 합니다. | 경계 태세! |
| **각양각색의 무리 (A Pack of Personalities)** | 목표 (Goal) | `minecraft:wolf_spawn_egg` | **모든 성격 종류**의 늑대를 최소 1마리씩 길들입니다. | 농사 루트 |
| **가족끼리 왜 이래 (Keep it in the family)** | 일반 (Task) | `minecraft:rotten_flesh` | 가까운 혈연의 늑대끼리 교배시켜 근친교배 열성 개체를 낳게 합니다. | 농사 루트 |
| **새로운 피 (Fresh Blood)** | 목표 (Goal) | `minecraft:bone` | 열성 개체를 혈연이 없는 늑대와 교배시켜 혈통을 회복합니다. | 가족끼리 왜 이래 |
| **새로운 시작 (A Fresh Start)** | 도전 (Challenge) | `minecraft:golden_apple` | 열성 개체에게 황금 사과를 먹여 완치시킵니다. 보상: 100 XP. | 가족끼리 왜 이래 |
| **두 배의 소동 (Double Trouble)** | 일반 (Task) | `minecraft:wolf_spawn_egg` | 길들인 늑대를 교배하여 한 배에 **2마리의 강아지**를 얻습니다. | 농사 루트 |
| **삼중 위협 (Triple Threat)** | 목표 (Goal) | `minecraft:wolf_spawn_egg` | 길들인 늑대를 교배하여 한 배에 **3마리의 강아지**를 얻습니다. | 두 배의 소동 |
| **강아지 비가 내려와 (Puppy Rain)** | 도전 (Challenge) | `minecraft:wolf_spawn_egg` | 길들인 늑대를 교배하여 최대 출산 수인 **4마리의 강아지**를 얻습니다. 보상: 100 XP. | 삼중 위협 |
| **출산의 전설 (Litter Legend)** | 도전 (Challenge) | `minecraft:experience_bottle` | 모든 출산 규모(2마리, 3마리, 4마리)를 최소 한 번씩 경험합니다. 보상: 250 XP. | 두 배의 소동 |
| **새 보금자리를 찾아서 (Looking for a Home)** | 일반 (Task) | `minecraft:paper` | 웅크린 채 종이로 길들인 개를 우클릭하여 입양 대기 상태로 등록합니다. | 농사 루트 |
| **셀프 서비스 (Self-Service)** | 일반 (Task) | `minecraft:cooked_beef` | 부상당한 길들인 개가 바닥에 떨어진 고기를 스스로 먹고 치유되게 합니다. | 농사 루트 |

---

## 🛠️ 기술적 트리거 및 기준

데이터팩 제작자는 다음 트리거를 참조할 수 있습니다:

* `betterdogs:tame_wolf_personality` — 늑대를 길들일 때 발생.
* `betterdogs:guard_wolf_personality` — 경비 모드에 진입할 때 발생.
* `betterdogs:inbred_wolf` — 근친교배 열성 개체 탄생 시 발생.
* `betterdogs:outcross_runt` — 열성 개체의 혈통 회복 교배 시 발생.
* `betterdogs:cure_inbred` — 황금 사과로 완치 시 발생.
* `betterdogs:wolf_litter` — 강아지 탄생 시 출산 수 매개변수와 함께 발생.
* `betterdogs:put_up_for_adoption` — 종이로 입양 대기 등록 시 발생.
* `betterdogs:on_patrol` — 경비 늑대가 순찰 구역 내 몹 처치 시 발생.
* `betterdogs:self_service` — 바닥 음식을 먹고 회복할 때 발생.

---

*로 돌아가기 [[홈|ko_kr-Home]]*
