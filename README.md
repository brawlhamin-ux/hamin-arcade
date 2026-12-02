# HAMIN ARCADE

네온 웹게임 4종을 한 화면에서 오가는 통합 아케이드.

**https://brawlhamin-ux.github.io/hamin-arcade/**

## 수록 게임

| # | 게임 | 장르 | 조작 |
|---|------|------|------|
| 01 | OVERCLOCK SURVIVOR (확장판) | 뱀서라이크 생존 | WASD·드래그 / SPACE 대시 |
| 02 | NEON BULLET STORM | 탄막 슈팅 보스 러시 | WASD·드래그 / SPACE 폭탄 / SHIFT 오버드라이브 |
| 03 | VOID ARCHIVE 《공백 기록》 | 턴제 덱빌딩 카드 RPG | 카드 클릭·탭 / 턴 종료 |
| 04 | SHEOL // 심연 기록 | 턴제 로그라이크 | 방향키·탭 이동 |

## 특징

- 상단 바에서 어느 게임이든 즉시 전환 (iframe 임베드, 허브로 복귀)
- 모바일(iPhone 12 mini 375×812) · 데스크톱 반응형
- localStorage 기반 최고 기록 · 클리어 배지
- 외부 라이브러리 없음, 단일 HTML 파일 5개 (CSS/JS 인라인)

## 확장 내용 (OVERCLOCK)

- 신규 무기: 레일 캐논(관통 빔), 플라즈마 지뢰 — 각각 오버클럭 진화 포함
- 신규 스테이지 DEEP GRID: 전용 웨이브·팔레트, 중간 보스 VOID WARDEN, 최종 보스 NULL SOVEREIGN
- 스테이지 선택 및 스테이지별 최고 기록

## 검증

Playwright Chromium · 1280×800 / 375×812 · 콘솔 에러 0 · 40개 체크 통과.
