# 개 탑승 및 탈것 이동

*[[홈|ko_kr-Home]] / 개 탑승 및 탈것*

---

## 🚣 탈것 탑승 지휘 시스템 사양 요약

| 매개변수 | 세부 사양 |
| :--- | :--- |
| **지휘 도구** | 막대기 (`minecraft:stick`), 블레이즈 막대 (`minecraft:blaze_rod`), 브리즈 막대 (`minecraft:breeze_rod`) |
| **선택 조작** | 웅크리기 (Shift) + 지휘 도구로 길들인 개 우클릭 |
| **탑승 명령** | 웅크리기 (Shift) + 지휘 도구로 대상 탈것(보트, 광산 수레, 말) 또는 계단 우클릭 |
| **하차 명령** | 웅크리기 (Shift) + 지휘 도구로 탑승 중인 개 우클릭 |
| **경비 전용 제외 아이템** | 뼈 (`minecraft:bone`) — *경비 모드 전환 전용으로 엄격 배제 (`bd_guard_mode`)* |
| **무제한 탑승 규칙** | `betterdogs:bd_allow_unrestricted_dog_riding` (기본값: `false`) |

---

## 🚗 1. 탈것 탑승 및 하차 지휘 시스템

개에게 탈것 탑승 및 하차를 명령하는 조작은 지휘 도구를 사용한 2단계 상호작용으로 이루어집니다:

1. **개 선택**: 지휘 도구를 들고 웅크린 채 길들인 개를 우클릭합니다 (`"Selected [이름]"`). 음표 파티클과 효과음이 발생합니다.
2. **탑승 명령**: 도구를 든 채 12블록 이내의 탈것이나 계단을 웅크려 우클릭합니다 (`"[이름] commanded to board [탈것]"`). 개가 이동하여 착석합니다.
3. **하차 명령**: 탈것에 탄 개를 웅크린 상태에서 지휘 도구로 우클릭하면 즉시 하차하여 일어섭니다 (`"[이름] dismounted"`).
4. **좌석 만석 확인**: 탈것의 좌석이 가득 찼다면 `"That seat is already occupied."` 메시지가 표시됩니다.

> [!IMPORTANT]
> **뼈 전용 지정 보호 조치**: 뼈 (`minecraft:bone`)는 **경비 모드** (`bd_guard_mode`) 전환 전용으로 사용되므로, 명령어 충돌을 방지하기 위해 탈것 조작에서 엄격히 제외됩니다.

---

## ⚡ 2. Litematica 모드 호환성 안내

* Litematica 모드는 기본적으로 막대기 (`minecraft:stick`)를 조작 도구로 사용하여 우클릭 패킷을 가로챕니다.
* **해결책**: 지휘 도구로 **블레이즈 막대 (Blaze Rod)** 또는 **브리즈 막대 (Breeze Rod)**를 사용하면 Litematica의 간섭 없이 원활하게 지휘할 수 있습니다!

---

## ⚙️ 3. 무제한 탑승 게임 규칙 (`bd_allow_unrestricted_dog_riding`)

기본적으로 개는 보트, 광산 수레, 말, 계단에 탑승할 수 있습니다. `/gamerule betterdogs:bd_allow_unrestricted_dog_riding true`를 설정하면 모든 몹 엔티티에도 탑승시킬 수 있습니다!

---

*로 돌아가기 [[홈|ko_kr-Home]] | 보기 [[입양 시스템|ko_kr-Adoption-System]]*
