# 탱크 배틀 v2.0.0 — 종합 개발 로그 (Master Reference v2)

작성일: 2026-07-01  
대상 파일: `tank_game2_fixed.html` (Three.js r128 CDN, 단일 파일, 1451줄)

> **이 문서의 목적**: 메모리/컨텍스트 유실 시 이 문서 하나만 보고 현재 코드 상태와 모든 변경 이력을 즉시 파악, 추가 작업을 이어갈 수 있도록 작성. 새 대화에서 이 파일 + `tank_game2_fixed.html` 업로드로 바로 이어서 작업 가능.

---

## 1. 현재 상수 스냅샷 (최우선 참조)

```js
// ── 플레이어 기본 스탯 ──
BASE_PLAYER_SPEED  = 8.9265   // 원본 4.5 대비 약 ×2
BASE_TURRET_ROT    = 1.815    // 원본 1.1 대비 약 ×1.65
BASE_PLAYER_DAMAGE = 12.5
BASE_PLAYER_HP     = 200      // 원본 100 대비 ×2
BASE_RELOAD_TIME   = 1.0907   // 낮을수록 빠름, 원본 1.8 대비 약 60%
BASE_SPLASH_RADIUS = 3.5      // 폭발 반경(유닛)

// ── 포탄 ──
BULLET_SPEED_BASE   = 25      // 유닛/초
BULLET_SPEED_CHARGE = 25      // 차징샷 속도 = 일반과 동일
BULLET_LIFE_NORMAL  = 0.800   // 25 × 0.8 = 사거리 20유닛
BULLET_LIFE_CHARGE  = 0.800   // 차징샷 거리 = 일반과 동일
ENEMY_BULLET_LIFE   = 0.75    // 적 포탄 사거리 ≈ 15.9유닛
BULLET_RADIUS       = 0.18
ENEMY_DMG_BASE      = 8.4

// ── 부스터 ──
BOOST_DURATION  = 2.0초
BOOST_COOLDOWN  = 7.0초
BOOST_MULT      = 2.0 (이동속도 2배)

// ── 기관총 ──
MG_AMMO_MAX       = 200발
MG_FIRE_INTERVAL  = 0.015초  // 원본 0.05 대비 30%, 약 67발/초
MG_BASE_RELOAD    = 4.0초
MG_BASE_ROT       = 2.5 rad/s
MG_RANGE          = 30유닛

// ── XP ──
XP_PICKUP_R     = 8유닛       // 원본 4 대비 ×2
XP_SUCK_START_R = 18유닛      // 흡입 시작 거리
XP_SUCK_SPEED   = 28유닛/초
XP_BASE_REQ     = 10
XP_SCALE        = 1.5

// ── 이동속도 상한 ──
MOVE_SPEED_CAP = 1.5          // upgrades.moveSpeed 배율 최대 150%

// ── 웨이브 ──
WAVE_OVERLAP    = 300초
WAVE_NEXT_DELAY = 3.0초
SPAWN_INTERVAL  = 0.85초/마리

// ── 카메라 ──
CAM_Y    = 136  // 원본 68 대비 ×2
CAM_ZOff = 68   // 원본 34 대비 ×2
FOV      = 42°  (PerspectiveCamera)

// ── 맵/장애물 ──
GROUND_SIZE    = 800
TANK_RADIUS    = 1.7
obstacles 개수 = 88개 (원본 44 대비 ×2)

// ── 적 소환 ──
// getSpawnRadiusAtViewEdge() × 0.80 기준, 카메라 시야 경계의 80% 위치
// 16:9 기준 ≈ 90~97유닛 (화면 가장자리보다 약 10~17유닛 안쪽)
// 장애물 겹침 방지: 최대 20회 재시도, 실패 시 마지막 후보 위치 사용

// ── 적 스탯 ──
ENEMY_TYPES = [
  white : hp=8,   spd=3.68, dmg=2,  xp=1,  minWave=1,  sz=1.0
  blue  : hp=22,  spd=4.37, dmg=4,  xp=2,  minWave=3,  sz=1.0
  green : hp=55,  spd=4.83, dmg=7,  xp=5,  minWave=6,  sz=1.1
  purple: hp=110, spd=5.52, dmg=12, xp=10, minWave=10, sz=1.2
  gold  : hp=220, spd=5.98, dmg=20, xp=20, minWave=15, sz=1.3
]
엘리트: hp×1.5, dmg×1.5, 크기×2, XP×3

// ── 접촉/스턴 ──
접촉 데미지  = enemy.dmg × dt × 1.2
스턴 시간    = 0.5초 (이동 정지, 포탑/발사는 유지)

// ── XP 획득 기본 배율 ──
upgrades.xpGain 기본값 = 1.5  // 게임 시작 시 및 재시작 시 모두 1.5
```

---

## 2. 핵심 메커니즘 정리

### 포탄 시스템

| | 일반탄 | 차징샷 (최대 차징) |
|--|--------|------------------|
| 기본 데미지 | 12.5 | 25.0 (×MAX_CHARGE_MULT=2.0) |
| 업그레이드 | ×upgrades.damage | ×upgrades.damage ×upgrades.chargeDamage |
| 비행 거리 | **20유닛** | **20유닛** (동일) |
| 비행 속도 | 25유닛/s | 25유닛/s (동일) |
| 폭발 반경 | 3.5유닛 | 3.5유닛 (동일) |
| 스플래시 발동 | 수명 소진 시 공중폭발 | 수명 소진 시 + **적 명중 시 즉시 추가 발동** |
| 스플래시 데미지 | 직격의 60% | 직격의 60% |
| 시각 | 노란색, 기본 크기 | 주황색, 크기 ×1.4 |
| 차징 판정 | chargeRatio < 0.05 → 일반탄 | chargeRatio ≥ 0.05 → 차징탄 |

### 부스터 시스템

```
[SPACE] 키 → activateBoost()
- boostActive=true 구간: 이동속도 ×2, 완전 무적(takeDamage에서 즉시 return)
- 충돌 시: 플레이어 무피해 + 적에게 st.dmg() × 0.5 데미지 + 6유닛 넉백
- 종료 시: invincibleTimer = 0.5초 설정 (부스터 종료 직후 무적 유예)
- 재사용 대기: 7.0초
```

### 기관총 시스템

```
addMachineGun() → 포탑 상단에 독립 회전 소형 기관총 추가
- 자동 추적: MG_RANGE(30유닛) 내 가장 가까운 적
- 발사 속도: 0.015초 간격 (≈67발/초)
- 데미지: BASE_PLAYER_DAMAGE × 0.01 × upgrades.mgDamage = 0.125 (기본)
- 총알: 노란색(0xffe033), 주황색 궤적(0xff8c1a)
- 탄약: 200발, 소진 후 4초 재장전
- 사거리: BULLET_SPEED_BASE × 1.8 × 0.55 = 24.75유닛
```

### XP 흡입 시스템

```
updateXPOrbs():
  dist >= XP_SUCK_START_R(18) × xpRadius → 일반 부유 (sin파 y축 진동)
  dist <  XP_SUCK_START_R    × xpRadius → 흡입 모드
    이동속도 = XP_SUCK_SPEED(28) × (1 + (suckR-dist)/suckR × 3)
    가까울수록 최대 ×4 가속
  dist <  XP_PICKUP_R(8)     × xpRadius → 즉시 수집
```

### 적 이동/충돌 시스템

```
EnemyTank.update() 실행 순서:
  1. depenetration 루프: 모든 장애물 순회, 겹쳐있으면 즉시 법선 방향으로 밀어냄
  2. 플레이어 방향으로 차체 회전 (최대 2.0 rad/s)
  3. stunTimer 처리: stunTimer>0이면 이동 건너뜀 (포탑 회전/발사는 계속)
  4. 이동: 전진 → X축슬라이딩 → Z축슬라이딩 → 접선방향 슬라이딩(4단계)
  5. 포탑 회전 + 발사 (사거리 42유닛 이내, 조준 오차 0.3rad 이내)
  6. 플레이어 접촉 처리:
     - 부스터 ON → 플레이어 무적, 적 데미지+넉백, 적 hitEffect
     - 부스터 OFF → 플레이어 데미지(dmg×dt×1.2), 적 stunTimer=0.5초
  7. 엘리트 펄스 애니메이션
  8. HP 스프라이트 위치 갱신
```

### 아이템 선택 시스템

```
showItemCards():
  1. forceMG 체크: itemsReceived>=10 && !hasMachineGun → mg_unlock 강제 1번째 칸
  2. getAvailableItems()로 사용 가능 풀 필터링
     - oneTime 아이템은 이미 보유시 제외
     - requiresMG 아이템은 기관총 미보유시 제외
     - available() 조건 있으면 체크 (이동속도: moveSpeed < MOVE_SPEED_CAP)
  3. 셔플 후 id 기준 중복 제거 (usedIds Set)
  4. 3개 채우기 시도, 부족 시 available 조건 무시하고 fallback
  5. 극단 케이스(1개뿐)에서도 최소 1개는 표시
```

---

## 3. 세션별 전체 변경 이력

### 세션 1 — 코드 무결성 점검 (원본 v2.0.0 대비)

| # | 버그 | 수정 내용 |
|---|------|-----------|
| 1 | 차징 미작동 | Player.update()의 `this.charging` → `playerCharging` 교체, 메인루프 chargeTime 중복 코드 제거 |
| 2 | XP바 하늘색 안 보임 | `'44ddff'` → `'#44ddff'` (# 누락) |
| 3 | 재시작 후 방어막 바 잔류 | startGame() UI 초기화 목록에 `shieldBarWrap` 추가 |
| 4 | 웨이브 강제전환 오타이밍 | waveOverlapTimer 감소 조건에 `enemies.filter(e=>e.alive).length>0` 추가 |
| 5 | 엘리트 포탄 이중 스케일 | EnemyTank.getBarrelTip()에서 `2.15*baseScale` → `2.15` (localToWorld가 scale 자동반영) |
| 6 | 기관총 첫 소진시 즉시 재보급 | mgReloadTimer 초기값 `0` → `-1` (비활성 센티넬), 소진 시점에만 실값 할당 |

### 세션 2 — 밸런스 1차

- 이동속도 +15%: `BASE_PLAYER_SPEED 4.5 → 5.175`
- 속도 상한: `MOVE_SPEED_CAP = 1.5` (아이템 누적 배율 최대 150%)
- XP 픽업 반경 ×2: `XP_PICKUP_R 4 → 8`
- 🧲 XP 흡수 범위 아이템 추가 (rollMin:4, rollMax:10%)
- 아이템 선택창 중복 id 제거 (usedIds Set)
- 선택지 3개 보장 fallback 추가

### 세션 3 — 밸런스 2차

- 이동속도 +15% 추가: `5.175 → 5.951`
- 재장전 +10%: `BASE_RELOAD_TIME 1.8 → 1.636`
- 포탑회전 +10%: `BASE_TURRET_ROT 1.1 → 1.21`
- XP 흡입 이동 연출 추가 (`XP_SUCK_START_R`, `XP_SUCK_SPEED`)
- ✨ XP 획득량 아이템 추가 (`upgrades.xpGain`, 기본값 1.0 → 이후 세션에서 1.5로 올라감)
- 적 속도 +15%: 모든 ENEMY_TYPES.spd × 1.15

### 세션 4 — 포탄 메커니즘 재설계 + 시작즉발 버그 수정

- 일반탄 사거리 ×2: `BULLET_LIFE 0.357 → 0.714`
- 차징샷 재설계: 속도/거리 = 일반탄과 동일, 대신 적 명중 시 즉시 doSplash() 추가 발동
- 적 포탄 사거리 ×1.5: `ENEMY_BULLET_LIFE 0.5 → 0.75`
- 접촉 데미지 감소: `dmg*dt*3 → dmg*dt*1.2`
- 충돌 스턴: 플레이어와 충돌한 적 0.5초 이동 정지 (포탑/발사는 유지)
- 적 소환 반경 축소: `ENEMY_SPAWN_R 90 → 65` (이후 세션에서 카메라뷰 방식으로 교체)
- **시작 즉발 버그 수정**: startGame()에서 `playerCharging=false`, `playerWantsFire=false` 명시적 초기화

### 세션 5 — 배수 밸런스 적용

- 체력 ×2: `BASE_PLAYER_HP 100 → 200`
- 이동속도 ×1.5: `5.951 → 8.9265`
- 포탑회전 ×1.5: `1.21 → 1.815`
- 재장전 ×1.5: `1.636 → 1.0907` (÷1.5)
- XP 획득률 ×1.5: `upgrades.xpGain 기본값 1.0 → 1.5` (startGame 초기화 포함)

### 세션 6 — 카메라/맵 개편 + 장애물 끼임 방지

- 카메라 ×2: `CAM_Y 68→136`, `CAM_ZOff 34→68`
- 장애물 ×2: `44 → 88개`, 배치시도 30→40회
- 플레이어/적 이동에 접선방향 슬라이딩 4단계 추가 (`findBlockingObstacle()` 양쪽 클래스에 추가)
- 적 소환 방식 교체: 고정 반경 → `getSpawnRadiusAtViewEdge() × 0.80` (카메라 FOV 기반 동적 계산)

### 세션 7 — 기관총/엘리트 조정

- 기관총 발사간격 30%: `MG_FIRE_INTERVAL 0.05 → 0.015`
- 기관총 총알 시각화: 주황→노란색(0xffe033), MeshStandardMaterial+emissive, 크기 0.1→0.14
- 기관총 트레일 추가: 주황색(0xff8c1a), updateMGBullets에 위치갱신/제거 로직 추가
- 엘리트 체력배율: `×5 → ×1.5`
- 엘리트 공격력배율: 없음 → `×1.5` 신규 추가

### 세션 8 — 소환 반경 80% 축소 + 장애물 겹침 방지 강화

- 소환 반경 80% 축소: `getSpawnRadiusAtViewEdge()` → `getSpawnRadiusAtViewEdge() × 0.80`
  - 16:9 기준: 112~120유닛 → 90~97유닛
- 소환 시 장애물 겹침 방지: 최대 20회 재시도, `obstacles.every()` 체크

### 세션 9 — 부스터 무적 + 충돌 로직

- 부스터 중 완전 무적: `takeDamage()` 최상단에 `if(this.boostActive)return` 추가
- 부스터 중 적 충돌: 플레이어 무피해 + 적 데미지(st.dmg()×0.5) + 6유닛 넉백
- 부스터 종료 유예 무적: `invincibleTimer = 0.5초` (종료 직후 데미지 차단)
- invincibleTimer: Player 생성자 초기화, updateBoost에서 매 프레임 감소

### 세션 10 — 포탄 수치 + 적 장애물 완전 해결

- 포탄 속도: `19.95 → 25유닛/s`
- 포탄 사거리: `14.2 → 20유닛` (`BULLET_LIFE_NORMAL 0.714 → 0.800`)
- 폭발 반경: `TANK_RADIUS×1.8(3.06) → 3.5유닛`
- **적 장애물 겹침 완전 해결**: `EnemyTank.update()` 최상단에 depenetration 루프 추가
  - 매 프레임 모든 장애물과 현재 위치 비교, 겹치면 법선 방향으로 즉시 밀어냄
  - 소환 실패, 넉백, 고속 이동 등 모든 경로의 겹침 교정

### 세션 11 — 코드 점검 (이번 세션, 수정 3건)

| # | 버그 | 수정 내용 |
|---|------|-----------|
| 1 | EnemyTank stunTimer 미초기화 | 생성자에 `this.stunTimer=0` 추가, `undefined` 방어 분기 제거 |
| 2 | 부스터 넉백 dist=0 NaN 위험 | `nx=(x-px)/(dist\|\|0.001)` 방어 코드 추가 |
| 3 | fireCooldown -0.05 혼란 조건 | `playerWantsFire&&fireCooldown>-0.05` → `playerWantsFire` 단순화 |

---

## 4. ✅ 정상 동작 확인 — 재검토 불필요 영역

| 영역 | 비고 |
|------|------|
| Three.js 씬/카메라/라이팅/그림자 | |
| 지형·장애물 배치 알고리즘 | 개수만 변경됨 |
| 플레이어 탱크 메시 구조 (createTankMesh) | |
| 포탑 조준 (aimTurret) | |
| 크리티컬 판정 (calcCrit - 방향별 면 판정) | |
| 크리티컬 팝업 (spawnCritPopup - 화면 투영) | |
| HP 스프라이트 (makeHpSprite, refreshHpSprite) | |
| 방어막 로직 (addShield/removeShield) | |
| 색적 스캐너 (activateScan, updateScanner) | |
| XP 구체 드롭 (dropXPOrbs) | |
| 레벨업 계산 (gainXP) | |
| XP 바 블록 시각화 (_buildXPLayout, updateXPBar) | |
| 웨이브 큐 생성 (buildQueue) | |
| 보물상자 (spawnTreasureChest, updateTreasureChests) | |
| 적 처치 처리 (onEnemyDeath) | |
| 스플래시 VFX (spawnSplashVFX) | |
| 이펙트 시스템 (spawnEffect, spawnHitEffect, spawnDestroyEffect) | |
| HUD 표시 로직 | |
| 메인메뉴 탭, 게임오버 UI | |
| 기록 저장 (sessionHigh, lastGame) | |
| 카메라 추적·화면 흔들림 | |
| 레이캐스터 지면 클릭 (getMouseGroundPt) | |
| 스캔 화살표 (spawnScanArrow, updateScanArrow) | |

---

## 5. ⚠️ 알려진 잠재 이슈 (버그 아님, 향후 검토용)

1. **wave 1~4 적 다양성 없음**: buildQueue 가중치 계산상 wave<5일 때 white 적 외에 나올 확률이 극히 낮음. 의도된 난이도 곡선으로 유지 중.
2. **모바일 터치 미지원**: DEVLOG 명시 v2.1 예정 항목.
3. **88개 장애물 성능**: 저사양 기기 테스트 미완료. 특히 depenetration 루프(매 프레임 enemies×88 순회)가 적 수 증가 시 부하 요인.
4. **MOVE_SPEED_CAP과 부스터 중첩**: 부스터는 `st.pSpeed() × BOOST_MULT`이므로 캡과 무관하게 2배 가속됨. 의도된 동작.
5. **기관총 첫 발 딜레이**: mgFireTimer가 0으로 시작하므로 기관총 해금 즉시 첫 발 발사. 의도된 동작인지 미확인.

---

## 6. 코드 위치 빠른 참조 (검색 키워드)

| 찾는 것 | 검색어 |
|---------|--------|
| 플레이어 스탯 상수 | `BASE_PLAYER_SPEED`, `BASE_TURRET_ROT`, `BASE_RELOAD_TIME`, `BASE_PLAYER_HP` |
| 포탄 상수 | `BULLET_SPEED_BASE`, `BULLET_LIFE_NORMAL`, `BASE_SPLASH_RADIUS` |
| 적 스탯 테이블 | `const ENEMY_TYPES=[` |
| 엘리트 배율 | `const hm=isElite` |
| 플레이어 클래스 시작 | `class Player{` |
| 적 클래스 시작 | `class EnemyTank{` |
| 장애물 depenetration | `장애물 관통 교정` |
| 부스터 무적/넉백 | `boostActive`, `RAM_DMG`, `invincibleTimer` |
| 포탄 생성 | `spawnPlayerBullet`, `spawnEnemyBullet` |
| 기관총 | `fireMGBullet`, `updateMachineGun`, `MG_FIRE_INTERVAL` |
| XP 흡입 | `updateXPOrbs`, `XP_SUCK` |
| 아이템 풀 | `const ITEM_POOL=[` |
| 아이템 선택/중복제거 | `function showItemCards` |
| 소환 반경 계산 | `getSpawnRadiusAtViewEdge` |
| 카메라 | `const CAM_Y`, `updateCamera` |
| 스턴 | `stunTimer` |
| 게임 시작 초기화 | `function startGame` |
| 메인 루프 | `function animate` |

---

## 7. 원본 DEVLOG(v2.0.0) vs 현재 코드 차이

| 항목 | DEVLOG 원안 | 현재 최종값 |
|------|------------|------------|
| 이동속도 | 4.5 | 8.9265 (≈ ×2) |
| 포탑 회전 | 1.1 rad/s | 1.815 rad/s |
| 재장전 | 1.8초 | 1.0907초 |
| 체력 | 100 | 200 |
| 포탄 사거리 | (명시 없음) | 20유닛 |
| 포탄 속도 | (명시 없음) | 25유닛/s |
| 폭발 반경 | TANK×1.8 = 3.06 | 3.5 |
| 엘리트 HP배율 | ×5 | ×1.5 |
| 엘리트 공격력배율 | ×1 (명시없음) | ×1.5 |
| 소환 반경 | 90유닛 고정 | 카메라뷰 경계 ×0.80 동적 계산 |
| 기관총 발사간격 | 0.05초 | 0.015초 |
| 장애물 수 | 44개 | 88개 |
| 카메라 높이 | 68 | 136 |

> DEVLOG는 더 이상 최신 기준 문서가 아님. **이 문서(MASTER_DEVLOG_v2)와 현재 코드가 항상 우선.**
