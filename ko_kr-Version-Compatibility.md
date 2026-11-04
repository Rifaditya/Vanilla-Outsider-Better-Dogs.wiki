# 버전 호환성 및 수명 주기 정책

*[[홈|ko_kr-Home]] / 버전 호환성*

---

## 🗺️ Minecraft 버전 호환성 매트릭스

**Vanilla Outsider: Better Dogs**는 **1 Jar 1 Version (1개 버전당 1개 JAR)** 아키텍처 규칙을 준수합니다. 각 Minecraft 정식 출시 버전별로 전용 빌드가 컴파일되고 태그가 부여됩니다:

| Minecraft 버전 | 모드 릴리스 태그 | Java 버전 | Loom 및 빌드 도구 | 지원 상태 | 대상 가이드 |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **MC 1.20.1** | `1.0.70+1.20.1` | Java 17 | Loom 1.10.2 / Mojang Mappings | 🟢 활성 릴리스 | [[MC 1.20.1 가이드|Minecraft-1.20.1-Guide]] |
| **MC 1.21.1** | `1.0.70+1.21.1` | Java 21 | Loom 1.10.2 / Mojang Mappings | 🟢 활성 릴리스 | [[MC 1.21.1 가이드|Minecraft-1.21.1-Guide]] |
| **MC 1.21.11** | `1.0.73+1.21.11` | Java 21 | Loom-Remap 1.15-SNAPSHOT | 🟢 활성 릴리스 | [[MC 1.21.11 가이드|Minecraft-1.21.11-Guide]] |
| **MC 26.1.2** | `4.24.1+26.1.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 활성 릴리스 | [[MC 26.1.2 가이드|Minecraft-26.1.2-Guide]] |
| **MC 26.2** | `4.24.8+26.2` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 주요 목표 버전 | [[MC 26.2 가이드|Minecraft-26.2-Guide]] |
| **MC 26.3** | `4.24.8+26.3` | Java 25 | Loom 1.15+ / Gradle 9.3+ | 🟢 스냅샷 빌드 | [[MC 26.3 가이드|Minecraft-26.3-Guide]] |

---

## 📜 버전 역사 및 26.x 현대적 마이그레이션

### 기원 (MC 1.21.11)
**Better Dogs**는 Minecraft 1.21.x 시대에 처음 시작되었습니다. 초기 빌드는 비바닐라 아이템이나 엔티티를 일절 추가하지 않고 바닐라 늑대에게 고유한 성격(공격적, 평화주의, 일반)과 신체 크기 변화를 부여한다는 핵심 개념을 정립했습니다.

### 26.x 현대화 시대
1. **무의존성 보호기 (Zero-Dependency Guard)**: DasikLibrary를 통해 `ModVersionGuard`를 통합하여 클래스로더 버전 불일치 충돌을 방지합니다.
2. **최신 식별자 구문**: 모든 리소스 식별자가 `Identifier.fromNamespaceAndPath("vanilla-outsider-better-dogs", path)`로 전환되었습니다.
3. **개방형 의존성 범위**: `fabric.mod.json`에 열린 하한선(`"minecraft": ">=26.2-"`)을 사용하여 런처 고정 문제를 방지합니다.

---

## ⏳ 지원 및 지원 중단 수명 주기 정책

1. **주요 목표 버전 (MC 26.2)**: 모든 신규 게임플레이 기능, AI 최적화 및 즉각적인 버그 수정을 우선 제공받습니다.
2. **스냅샷 추적 (MC 26.3)**: Mojang 스냅샷 API 변경 사항을 추적하여 정식 업데이트 시 즉각적인 호환성을 보장합니다.
3. **유지 관리 빌드 (MC 26.1.2)**: 메인 라인에서 백포트된 중요 버그 수정 및 보안 패치를 적용받습니다.

## 🌍 기존 월드 호환성 및 게임 중 안전한 추가/제거

**Vanilla Outsider: Better Dogs**는 100% 하위 호환되며 기존 Minecraft 세이브 월드에 **게임을 진행하는 도중 추가하거나 제거해도 완전히 안전**합니다.

### 게임 중간에 모드를 추가하면 어떻게 되나요?
* **데이터 손실 전혀 없음**: 기존 늑대는 원래 주인을 유지하며 이름, 체력, 목줄 색상, 장비가 온전히 보존됩니다.
* **자동 데이터 초기화**: 기존 늑대가 월드에 로드되는 즉시 Fabric Data Attachment API가 엔티티 초기화나 체력 감소 없이 데이터를 설정합니다.
* **기본 성격 할당**: 기존 늑대는 기본적으로 `NORMAL` (일반) 성격과 표준 크기를 갖게 됩니다.
* **즉각적인 신규 기능 활용 가능**:
  * **경비 모드**: 웅크린 상태에서 뼈로 우클릭하여 보초 위치 지정.
  * **특별 간식**: 좋아하는 간식을 먹이면 완전 회복 및 버프 부여.
  * **염소 뿔 전술 지휘**: 뿔피리 신호에 맞춰 전술적으로 반응.
  * **입양 시스템**: 웅크린 상태에서 종이로 우클릭하여 다른 플레이어에게 안전하게 양도.
  * **탈것 하차**: 막대기나 블레이즈 막대로 웅크려 우클릭하여 보트/광산 수레에서 하차.
  * **번식**: 새롭게 태어나는 강아지는 새로운 유전 시스템과 출산 수(1~4마리)가 즉시 적용됩니다.

### 게임 중간에 모드를 제거(언인스톨)하면 어떻게 되나요?
* **100% 안전한 제거**: 세이브 파일이 손상되거나 누락된 레지스트리로 인한 충돌이 **절대 발생하지 않습니다**.
* **레지스트리 오염 제로**: 커스텀 엔티티나 블록, 아이템을 추가하지 않으며 바닐라 `Wolf`와 표준 아이템(뼈, 종이, 염소 뿔, 막대기 등)만을 사용합니다.
* **바닐라 동작으로 매끄러운 복귀**: 늑대는 원래 주인과 이름, 목줄 색상을 그대로 유지한 채 바닐라 일반 늑대 AI로 안전하게 되돌아갑니다.
---

## ❓ 자주 묻는 질문: NeoForge 콘솔 시작 경고 안내

### 경고 메시지: "Identified an attempt to add synced data to a foreign entity"

#### 1. 콘솔 로그에 나타나는 메시지는 무엇인가요?
NeoForge 환경(MC 1.20.1, 1.21.1, 1.21.11)에서 Better Dogs를 실행할 때 콘솔에 다음 로그가 출력됩니다:
```text
[modloading-sync-worker/WARN]: Identified an attempt to add synced data to a foreign entity: this is highly discouraged.
Entity class: net.minecraft.world.entity.animal.wolf.Wolf
Mixins into entity class: net.vanillaoutsider.betterdogs.mixin.WolfMixin
Modders should use syncable data attachments instead, as they do not suffer from potential ID mismatches.
```

#### 2. 모드 오류나 충돌 현상인가요?
**아닙니다. 이 알림은 100% 안전하며 무해합니다.**
* 게임 로딩 시 **단 1회만** 출력되는 **`WARN`** 레벨의 개발 안내 공지입니다.
* 게임 크래시, 렉, 멀티플레이 동기화 오류, 세이브 파일 손상을 **전혀 일으키지 않습니다**.

#### 3. 왜 이 안내가 표시되나요?
Better Dogs는 늑대의 2가지 시각적 상태를 클라이언트와 동기화합니다:
1. `isSubdued` — 강아지와의 놀이 싸움에서 성견이 장난스럽게 패배했을 때의 복종 자세.
2. `isSpectatorWagging` — 관전자 모드의 플레이어를 감지했을 때 꼬리를 흔드는 행동.

Better Dogs는 마인크래프트 공식 바닐라 **`SynchedEntityData`**(목줄 색상, 앉기 자세, 체력 동기화와 동일한 시스템)를 사용합니다. NeoForge는 바닐라 엔티티 변경 시 자체 Data Attachments 사용을 권장하므로 안내문을 출력하는 것입니다.

#### 4. 왜 Better Dogs는 바닐라 SynchedEntityData를 사용하나요?
* **네이티브 Multi-Loader 아키텍처**: `:common` 공통 모듈을 바탕으로 Fabric과 NeoForge를 동시에 지원합니다. Fabric에는 NeoForge 고유의 Data Attachments 기능이 없습니다.
* **불필요한 타사 라이브러리 제거**: 바닐라 기본 기능을 활용하여 무거운 타사 브릿지(Architectury API 등)가 필요하지 않습니다.
* **완벽한 일관성과 예외 보호**: 두 로더 모두에서 100% 동일하게 동작하며, try-catch 예외 보호 블록으로 둘러싸여 있어 안전합니다.

---
*로 돌아가기 [[홈|ko_kr-Home]]*
