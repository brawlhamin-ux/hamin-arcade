# HAMIN ARCADE

네온 웹게임 9종을 한 화면에서 오가는 통합 아케이드.

**▶ https://brawlhamin-ux.github.io/hamin-arcade/**

## 수록 게임

| # | 게임 | 장르 | 조작 |
|---|------|------|------|
| 01 | OVERCLOCK SURVIVOR | 뱀서라이크 생존 | WASD·드래그 / SPACE 대시 |
| 02 | NEON BULLET STORM | 탄막 슈팅 보스 러시 | WASD·드래그 / SPACE 폭탄 / SHIFT 오버드라이브 |
| 03 | VOID ARCHIVE 《공백 기록》 | 턴제 덱빌딩 카드 RPG | 카드 클릭·탭 / 턴 종료 |
| 04 | SHEOL // 심연 기록 | 턴제 로그라이크 | 방향키·탭 이동 |
| 05 | PARRY BLADE | 보스 패링 액션 | SPACE 패링 / SHIFT 회피 / Z 공격 / F 필살 |
| 06 | NEON AEGIS | 타워 디펜스 | 빈 칸 탭 배치 / 포탑 탭 강화 |
| 07 | NEON BLOCKS | 블록 퍼즐 (7-bag) | ←→ 이동 / ↑ 회전 / SPACE 하드드롭 |
| 08 | HYPER IDLE | 방치형 클리커 RPG | 탭·SPACE 타격 / 1~4 스킬 |
| 09 | 《다윈의 대죄》 | 인터랙티브 웹 TRPG | 선택지 탭 / 2d6 판정 |

## 특징

- 상단 바에서 어느 게임이든 즉시 전환 (iframe 임베드, 허브로 복귀)
- 모바일(iPhone 12 mini 375×812) · 데스크톱 반응형, 터치 조작 완비
- localStorage 기반 최고 기록 · 진행도 · 클리어 배지 (기존 키 호환)
- 외부 라이브러리 없음, 단일 HTML 파일 10개 (CSS/JS 인라인)
- 공통 Web Audio 신스 효과음 + 음소거 토글(♪ 버튼 / M)

## v3.0 대규모 업데이트 (9종 전체)

- **OVERCLOCK SURVIVOR** — 기체 3종(VECTOR·HEX·BULWARK), 스테이지 3(HOLLOW ABYSS), 무기 9종·진화 9종(노바 버스트·나노 스웜), 보스 6종(ABYSS CHOIR·GLITCH APOSTLE), 히트스톱·레벨업 연출.
- **NEON BULLET STORM** — 기체 3종(밸런스·확산·집중 레이저), 그레이즈 스코어 배율(×8까지), 스테이지 S~C 랭크, 탄막 패턴 11종(교차·소용돌이·저격·꽃).
- **VOID ARCHIVE** — 카드 33종·유물 15종, 상점/기록 조각 이벤트 노드, 4개 층·보스 4종(기록의 대주교).
- **SHEOL** — B7F~B8F 심층 확장, 유물 30종·소모품 9종·적 21종, 보스 4종(비통의 합창·그림자 월광), 기록 조각 인카운터.
- **PARRY BLADE** — 보스 6종(무결의 집행자·월광의 잔영), 연속 패링 콤보 배율, 풀 게이지 필살 반격, 히트스톱·플래시.
- **NEON AEGIS** — 맵 프리셋 3종(직선·이중 경로·나선), 체인 라이트닝 타워, 특수 적(실드·고속·분열).
- **NEON BLOCKS** — 3모드(마라톤·40줄 타임어택·2분 울트라), 라인 클리어 파티클·섬광·화면 흔들림.
- **HYPER IDLE** — 편성 슬롯 24칸(용병·궁수·드론·연금), 환생 스킬 트리 5종, 보스 장비 드롭 6종.
- **《다윈의 대죄》** — 교만의 봉우리·지옥의 시장 신규 지역, 장비 6종, 일곱 마신 루트 보강, 멀티 엔딩 4종 도감.

## 구조

```
index.html      허브 (로비 + 라우터)
overclock.html  bullet.html   deck.html   sheol.html   parry.html
tower.html      blocks.html   idle.html   darwin.html
```

## 검증

Playwright Chromium · 1280×800 / 375×812 · 콘솔 에러 0 · 112개 체크 통과.
