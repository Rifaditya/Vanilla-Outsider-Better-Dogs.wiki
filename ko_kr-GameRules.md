# 네임스페이스 게임 규칙 레퍼런스

*[[홈|ko_kr-Home]] / 게임 규칙*

---

## ⚙️ 전체 게임 규칙 사양

**Vanilla Outsider: Better Dogs**의 모든 서버 옵션은 `betterdogs:` 접두사의 네임스페이스 게임 규칙으로 동적 제어됩니다. 서버 관리자는 `/gamerule` 명령어를 통해 언제든지 값을 변경할 수 있습니다.

### 카테고리: §lVanilla Outsider: Better Dogs

| GameRule 키 | 데이터 타입 | 기본값 | 설명 |
| :--- | :---: | :---: | :--- |
| `betterdogs:bd_wolf_spawn_multiplier_percent` | Integer | `150` | 바이옴 스폰 설정에서 늑대 스폰 가중치 배율 (150 = 1.5배). |
| `betterdogs:bd_dynamic_climate_variants` | Boolean | `true` | 기후 물리(설원, 잿빛, 녹슨빛, 검은색, 밤색)에 따라 모드 바이옴의 털색 변이를 동적 해결. |
| `betterdogs:bd_wolf_min_scale_percent` | Integer | `70` | 늑대의 최소 크기 비율 (70%). 렌더링 및 물리 히트박스 제어. |
| `betterdogs:bd_wolf_max_scale_percent` | Integer | `145` | 늑대의 최대 크기 비율 (145%). 렌더링 및 물리 히트박스 제어. |
| `betterdogs:bd_storm_anxiety` | Boolean | `true` | true인 경우, 뇌우 발생 시 성격에 따라 끙끙 앓으며 몸을 떪. |
| `betterdogs:bd_cliff_safety` | Boolean | `true` | true인 경우, 이동 또는 추격 중 위험한 절벽이나 공허로 낙하하는 것을 방지. |
| `betterdogs:bd_creeper_awareness` | Boolean | `true` | true인 경우, 팽창하는 크리퍼를 감지하고 1.5배 질주 속도로 즉시 방사형 회피. |
| `betterdogs:bd_creeper_evasion_enabled` | Boolean | `true` | true인 경우, 활성화된 크리퍼 퓨즈에 대한 전술적 질주 폭발 회피 활성화. |
| `betterdogs:bd_flee_low_health` | Boolean | `true` | true인 경우, 체력이 낮은(<30%) 늑대가 전투에서 이탈하여 도주 시도. |
| `betterdogs:bd_friendly_fire_protection` | Boolean | `true` | true인 경우, 주인이 휩쓸기 공격 등으로 아군 개에게 피해를 입히는 것을 방지. |
| `betterdogs:bd_dogs_eat_raw_food` | Boolean | `true` | true인 경우, 길들인 개가 바닥에 떨어진 날고기를 자동으로 먹고 체력 회복. |
| `betterdogs:bd_dogs_eat_cooked_food` | Boolean | `true` | true인 경우, 길들인 개가 바닥에 떨어진 익힌 고기를 자동으로 먹고 체력 회복. |
| `betterdogs:bd_enable_refuse_ground_food` | Boolean | `true` | true인 경우, 길들여져 태어난 개 중 일부가 바닥 음식을 거부하는 성향 보유. |
| `betterdogs:bd_refuse_ground_food_chance` | Integer | `30` | 길들여져 태어난 개가 바닥 음식을 거부할 확률 (0-100%). |
| `betterdogs:bd_favorite_treats` | Boolean | `true` | true인 경우, UUID 기반으로 좋아하는 간식을 가지며 먹을 시 질주 및 완전 회복. |
| `betterdogs:bd_aggressive_health` | Integer | `-10` | 공격적 성격 늑대의 추가 체력 (반 하트 단위, -10은 하트 5개 감소). |
| `betterdogs:bd_aggro_speed_percent` | Integer | `15` | 공격적 성격 늑대의 질주 속도 수정치 (+15% 속도). |
| `betterdogs:bd_aggro_dmg_percent` | Integer | `-15` | 공격적 성격 늑대의 공격 피해량 수정치 (-15% 피해). |
| `betterdogs:bd_aggro_follow_start` | Integer | `10` | 공격적 성격 늑대의 주인 추종 시작 거리 (10블록). |
| `betterdogs:bd_aggro_chase_dist` | Integer | `50` | 공격적 성격 늑대의 최대 추격 거리 한계 (50블록). |
| `betterdogs:bd_aggro_detect_range` | Integer | `20` | 공격적 성격 늑대의 적대 몬스터 탐지 범위 (20블록). |
| `betterdogs:bd_aggro_flee_chance` | Integer | `10` | 공격적 성격 늑대가 낮은 체력일 때 도주할 확률 (10%). |
| `betterdogs:bd_paci_health` | Integer | `20` | 평화주의 성격 늑대의 추가 체력 (+20은 하트 10개 증가). |
| `betterdogs:bd_paci_speed_percent` | Integer | `-10` | 평화주의 성격 늑대의 질주 속도 수정치 (-10% 속도). |
| `betterdogs:bd_paci_dmg_percent` | Integer | `15` | 평화주의 성격 늑대의 공격 피해량 수정치 (+15% 피해). |
| `betterdogs:bd_paci_knockback_percent` | Integer | `50` | 평화주의 성격 늑대의 공격 밀치기 수정치 (+50%). |
| `betterdogs:bd_paci_follow_start` | Integer | `6` | 평화주의 성격 늑대의 주인 추종 시작 거리 (6블록). |
| `betterdogs:bd_paci_flee_chance` | Integer | `100` | 평화주의 성격 늑대가 낮은 체력일 때 도주할 확률 (100%). |
| `betterdogs:bd_pacifist_guard_buffs` | Boolean | `false` | true인 경우, 평화주의 경비견이 주변 주인에게 재생 및 저항 버프 제공. |
| `betterdogs:bd_normal_follow_start` | Integer | `10` | 일반 성격 늑대의 주인 추종 시작 거리 (10블록). |
| `betterdogs:bd_normal_flee_chance` | Integer | `50` | 일반 성격 늑대가 낮은 체력일 때 도주할 확률 (50%). |
| `betterdogs:bd_spawn_normal_percent` | Integer | `60` | 야생 일반 늑대의 자연 스폰 가중치 (60%). |
| `betterdogs:bd_spawn_aggro_percent` | Integer | `20` | 야생 공격적 늑대의 자연 스폰 가중치 (20%). |
| `betterdogs:bd_spawn_paci_percent` | Integer | `20` | 야생 평화주의 늑대의 자연 스폰 가중치 (20%). |
| `betterdogs:bd_breed_same_chance` | Integer | `80` | 부모 성격이 동일할 때 동일 성격을 상속할 확률 (80%). |
| `betterdogs:bd_breed_same_other_chance` | Integer | `10` | 부모 성격이 동일할 때 다른 변이로 돌연변이할 확률 (10%). |
| `betterdogs:bd_breed_mixed_dominant_chance` | Integer | `40` | 일반과 변이 교배 시 우성 일반 성격을 상속할 확률 (40%). |
| `betterdogs:bd_breed_mixed_recessive_chance` | Integer | `40` | 일반과 변이 교배 시 열성 변이 성격을 상속할 확률 (40%). |
| `betterdogs:bd_enable_inbred_curing` | Boolean | `true` | true인 경우, 황금 사과를 먹여 근친교배 페널티를 치료 가능. |
| `betterdogs:bd_show_runt_particles` | Boolean | `false` | true인 경우, 근친교배 열성 개체가 은은한 썩은 고기 파티클 방출. |
| `betterdogs:bd_guard_patrol_range_aggressive` | Integer | `12` | 공격적 경비 늑대의 보초 순찰 반경 (12블록). |
| `betterdogs:bd_guard_patrol_range_normal` | Integer | `0` | 일반 경비 늑대의 보초 순찰 반경 (0 = 제자리 고정 초소). |
| `betterdogs:bd_guard_patrol_range_pacifist` | Integer | `3` | 평화주의 경비 늑대의 보초 순찰 반경 (3블록). |
| `betterdogs:bd_horn_command_range` | Integer | `64` | 염소 뿔 명령이 늑대에게 도달하는 최대 거리 (64블록). |
| `betterdogs:bd_horn_override_duration` | Integer | `600` | 염소 뿔 전술 명령 상태 덮어쓰기 지속 시간 (600틱 = 30초). |
| `betterdogs:bd_allow_unrestricted_dog_riding` | Boolean | `false` | true인 경우, 개에게 모든 탈것 엔티티 탑승 지휘 허용. |
| `betterdogs:bd_gift_feed_threshold` | Integer | `10` | 길들인 늑대가 아침 선물을 가져오기 위해 필요한 교감 상호작용 횟수 (10). |
| `betterdogs:bd_pack_flanking_tactics` | Boolean | `true` | true인 경우, 직선 돌격 대신 목표의 측면을 우회 포위하는 전술 구사. |
| `betterdogs:bd_flanking_raycast_check` | Boolean | `true` | true인 경우, 측면 우회 경로에 벽이나 깊은 구덩이가 없는지 레이캐스트 검증. |
| `betterdogs:bd_nemesis_system` | Boolean | `true` | true인 경우, 무리 동료를 처치한 몬스터 종류에 대해 임시 원한 보유. |
| `betterdogs:bd_nemesis_duration_days` | Integer | `3` | 특정 몬스터 종류에 대한 무리의 원한 지속 인게임 일수 (3일). |
| `betterdogs:bd_debugging` | Boolean | `false` | 상세 AI 시스템 로그를 활성화하고 `/betterdogs debug` 하위 명령어를 해제. |

---

*로 돌아가기 [[홈|ko_kr-Home]] | 보기 [[Brigadier 명령어 세트 레퍼런스|ko_kr-Commands]]*
