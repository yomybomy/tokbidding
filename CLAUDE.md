# 톡톡 비딩 · 작업 메모

브리지 공부·게임 중에 비딩이 헷갈릴 때 바로 여는 빠른 참조 웹앱. 만든 사람: yoon (GitHub `yomybomy`).
이 파일은 새 PC나 새 세션에서 이어서 작업할 때 먼저 읽는 메모예요. 정한 내용이 바뀌면 여기도 고쳐 주세요.

## 파일
- `index.html` — 사이트 전체 (카드 데이터 `const C = [...]`, 검색·필터, SAYC/2/1 전환, 내 핸드로 찾기)
- `manifest.webmanifest`, `sw.js`, `icons/` — 웹앱(홈 화면 설치·오프라인)
- 사이트를 고친 뒤에는 `sw.js`의 `VERSION`(예: `tok-v1` → `tok-v2`)을 올려야 설치한 사람에게 새 버전이 반영돼요.
- 배포: GitHub Pages (`https://yomybomy.github.io/tokbidding/`). `main`에 push하면 반영.
- 예전 Claude 아티팩트 주소(https://claude.ai/artifact/5bsiv9uH7TZ5Dyt2xFGDHf)는 웹앱 이전의 버전이에요.

## 카드 데이터 형식
- 카드: `{ id, cat, t(1 자주 쓰임 · 2 알아두면 좋음 · 3 선택 심화), face, name, when, auc, title, rows, cols?, chk?, sys? }`
- 행: `"점수|장수·조건|비드|메모"`, `#`로 시작하면 구분 제목. `auc`의 `[[...]]`는 강조.
- `sys: { sayc: {...}, gf: {...} }` 은 시스템별로 바뀌는 부분만 덮어써요.

## 기준 (사용자 학습지가 정답)
- **가장 먼저 따르는 문서: Canva `[윤윤] 비딩 확정 이론 기준서 v1.0` (`DAHdf1eB7sc`, 2026.12.11, 협의 001~119).** 그다음이 [윤윤] 학습지, 그다음이 아래 예전 결정. 서로 다르면 기준서를 따른다.
- 학습지끼리 다르고 기준서에도 없으면 사용자에게 물어서 정한다. 기준서가 "미확정"이라 한 수치는 지어내지 않는다.
- 기본 시스템 SAYC(기반 수정 시스템), 2/1 GF 전환 제공. "기본 미채택" 컨벤션도 카드는 남기고 `when`에 선택 약속이라고 적는다.

### 2026-12-14 기준서 반영으로 바뀐 것
- 오프닝: 1·2번째 자리 12+만(좋은 11점·Rule of 20도 패스), 3번째 10–11 허용(하한 규칙 미확정), 4번째 HCP+♠ 15+. 내 핸드로 찾기에 자리 선택이 있다.
- SAYC 1M–1NT **6–9** (협의 001, 2026-12-14 사용자 확정. 예전 6–10 결정을 대체하니 아래 2026-12-01 기록의 6–10은 쓰지 않는다). 마이너 뒤 3NT 13+.
- 레이즈: 단순 6–10, Bergen 3♣ 7–9 · 3♦ 10–11 · 3M 3–6 · 4M 4–9, Jacoby 2NT 12+, Splinter 11–14 HCP(오프너 18+), Drury 10–11 F1(Reverse Drury 채택).
- 일방향 NMF(11+)와 TSF(13+)는 기본. Ingberman·Wolff·BART·Gazzilli·Transfer Walsh는 확장 학습.
- 1NT: Texas·Super Accept·Garbage/Crawling·마이너 Transfer·Puppet/Muppet은 미채택. 상대 X는 Systems On, 2레벨 개입은 Systems Off(X = 카드 쇼잉 8+). Lebensohl류는 미채택.
- 슬램: 메이저·마이너 모두 RKCB 1430(4NT), NT 오픈 뒤 4♣ Gerber는 기본, Minorwood·Kickback·Exclusion 미채택. 2NT 뒤 4NT는 12.
- 오버콜: 1레벨 8–16(5장), 2레벨 10–16(좋은 6장), 약한 점프 6–9, 단순 레이즈 7–10, 큐비드 11+, 어드밴서 1레벨 오버콜 뒤 1NT 8–11 / 2NT 12–13 / 3NT 14+ (2레벨 오버콜 뒤 2NT 10–12 / 3NT 13–16, 기준서 2026-12-14 확정), 점프 새 수트 12+ F1.
- Takeout X: 싱글톤 11+ / 더블톤 12+ / 3장 14+, 강한 X 17+(NT형 18+). 네거티브 X 6+/8+/10+(3♠까지). 밸런싱 X 9+, 직접 2NT 18–20.

### 2026-12-14 작은 질문 결정 (추천대로)
- ~~Preempt 4–9로 통일~~ → 2026-12-22에 **Preempt 오픈 5–10**으로 바꿈(pre3·vspre34). Bergen 4M 4–9는 기준서 그대로. 위크 투 뒤 점프 오버콜 5–10 행은 삭제(학습지 근거 없음).
- 그대로 두기로: 위크 투 뒤 2레벨 오버콜 12+ 좋은 5장 · 3레벨로 밀려 올라간 새 수트 10+ 좋은 5장 · 믹스드 7–9와 핏 쇼잉 점프 9–11 · Cheaper Minor 기본 · 서포트 X의 Reverse 예외 삭제 · Serious 3NT와 Last Train은 선택 약속.

### 2026-12-22 학습지 재확인 (15묶음 비교, 학습지는 읽기만)
- 반영(tok-v14): 어드밴서 NT 점수 · Bergen·Splinter·reeval은 HCP 기준(지지점수 문구와 4-3-3-3 4장 2M 삭제) · raise3 지연 초대 행 삭제 · SAYC 1NT 뒤 오프너 12–14 / 새 수트 12–17 / 3♠ 15–17 · 서포트 X 레이즈 12–14 / 15–17 · Puppet 0–3점 문구와 RKCB(2 또는 5) · BART 10–11 · Walsh 수락 뒤 1NT 6–9 + 2NT 10–12 · 가질리 5장 메이저는 1NT/1M 선택 · Weak NT 3NT 13–18 / 4NT 19–20 · Namyats 3NT는 24–25 유지 · 상대 Weak NT 방어는 Cappelletti 기본 그대로(X 16+, 수트·2NT 9–15) · toxint/toxrebid/responsive 수치 · lott 상대 2레벨 오버콜 6장 이상 · Drury 2♥ Game Try 장수는 합의 사항.
- 2026-12-22 사용자 결정(tok-v15): Reverse는 16+ HCP 유지 + 학습지의 "핸드 밸류 17+" 메모 · 응답자 점프 시프트 Strong 18+ 좋은 6장 / Weak 2–5 선택 약속 · TSF 1♦–1♠–2♦ 뒤 2♥* = TSF 13+(2♣ 뜻은 약속 확인) · 위 weak two 뒤 오버콜 2레벨 10–16 좋은 6장 / 3레벨 12+ 좋은 5장, 2NT 15–18 유지, 점프 5–10 행 삭제 · 패스드 핸드 1M–1NT 6–11 · 리오프닝 뒤 응답자 NT 6–10 · Flannery 2NT와 Muiderberg 16점 3장 지지와 Jacoby 2NT 오프너 우선순위는 약속 확인 표시 · 큐비드 12+ F1은 이미 반영 · Bergen 2/1 기본 여부는 지금대로 · 마이너 Raise는 카드(6–9 / 10–12) 유지.
- 2026-12-22 학습지 쪽에서 고칠 곳(사용자가 직접): 오버콜 통합 01의 오버콜러 강도 구분표(p26, 8–12/13/14–16)는 잘못 · 마이너 Raise 학습지의 7–10/11–12 지지점수.
- 2026-12-23 사용자 결정(tok-v16, 추천대로): 1NT 리비드 뒤 응답자 2♠은 6장 이상 유지(5장이면 1NT 패스) · Michaels·Unusual은 카드 6–10 / 17+ 유지, 학습지 예 6–11 / 16+는 `when`에 주석 · 오버콜 뒤 응답자 단순 레이즈 6–9로 통일(negx 카드 7–10→6–9; 어드밴서 단순 레이즈 7–10은 별개). Negative Double 학습지(`DAHd_jkuccc` p7)의 7–10은 학습지 쪽에서 고칠 곳.
- 학습지끼리 충돌해서 사용자에게 물어야 하는 항목은 지금 없음.
- 빠진 행 넣기(2026-12-23 사용자 승인, tok-v17·v18): 15묶음 보고서 중 위크 투·강한 2♣(2c·weak2·ogust·secneg·vsweak2), Puppet·Muppet·2NT, Takeout X 뒤(toxrebid·toxint), redbl·sos, negx·negx2 쪽은 넣었다. 기준서가 미확정이라 일부러 안 넣은 것: 2♣ 뒤 3NT·4NT 응답 점수표(사용자 확인 필요), vspre의 어드밴서 점수 경계(0–7/8–11 vs 기준서 0–8/9–11).
- 나머지 11묶음도 넣었다(2026-12-23, tok-v19): raises, raises-misc, rebids, reverse-js, leb-nmf, overcall-12, overcall-3-1ntdef, comp-leb, sys-nt-special, sayc-preempt-1nt, ext-eval. 일부러 안 넣은 것: Reverse 뒤 약한 손 네 방식 비교(첫 수트 복귀·3♣ 릴레이) · 오프너 점프 시프트 뒤 4번째 수트 질문표 · Kokish 응답 구조(학습지 문장이 모호) · Pestaina 3♣* 수락 경로(표 해석 확인 필요) · 마이너 슬램 시도 Splinter 줄 · Todd 2m* 체계 · Cohen 3♦* · 어드밴서 새 수트 뒤 오버콜러 8행 표(점수 해석 확인 필요) · 2/1 NT 응답 뒤 오프너 2♠ 예외 · Brozel/Woolsey는 학습지에 없는 참고 카드라 둘지 사용자 결정. 보고서(`scratchpad/recheck-*.md`)는 세션 임시 폴더라 사라질 수 있으니 필요하면 다시 비교한다.

### 그대로인 것
- 1NT 오픈 15–17. 2NT 20–21. 3NT 오픈 24–25. 2♣ 후 2NT 22–23, 3NT 26–27, 4NT 28+.
- Weak Two 5–10, Preempt 5–10, Strong 2♣ 균형 22+ / 비균형 21+.
- Reverse 16+, 오프너 점프 시프트 18+(좋은 17).
- 2/1 GF 12+, 1NT 포싱 6–11.
- Michaels · 언유주얼 2NT 6–10 또는 17+ (선택 약속, 학습지 기준).
- 오버콜러 강도 8–12 / 13–14 / 15–16, 샌드위치 1NT 16–18(패스한 손은 두 수트 6–10), 서포트 더블 2♠까지.
- 경쟁 학습지: 오버콜 통합 01 `DAHdBXUFwDg` · 02 `DAHbNj5QYQs` · 03 `DAHad__Mmyo` · 수트 오버콜 뒤 비딩 `DAHWiD32e14` · Cue-bid 지지형 `DAHU3bt_Pe4` · 4차시 Overcaller·Advancer Rebid `DAHbtdTEotA` · Takeout Double·Responsive `DAHbJkd-Z00` · Redouble·상대 X 뒤 `DAHbr0ip9gw` · Negative·Reopening·Support `DAHbr68R0ps` · 상대 1NT 방어 `DAHawcz2QDQ`

## 용어·표현 원칙
- "경매"가 아니라 **"비딩"**.
- 공식 용어 기준. 자연스러운 한국어는 써도 되지만 번역체면 영어 그대로 (Preempt, Superaccept, Pass or Correct, Quantitative, Rule of 20 등).
- "슈트" 아니고 **"수트"**.
- **"자연"이라는 표현 금지** (자연 3NT, 자연 오버콜 등) → "실제 수트", "일반 오버콜"처럼.
- 특정 오프닝 비드는 "3NT 오픈", "2NT 오픈"처럼 **"오픈"** 선호.

## 디자인
- 스티커 스타일: 굵은 남색 테두리 + 딱 떨어지는 그림자, 주아(제목·비드) + 고운돋움(본문), 노란 형광펜, 점수표 줄무늬 배경.
- 항상 밝은 테마(다크 모드 없음). ♥♦ 빨강, 더블 카드도 일반 카드와 같은 색.
- 휴대폰: 카드 표는 줄마다 작은 카드(비드가 맨 위), 고정 메뉴는 검색 + 필터 버튼 + 탭.
- 사이트 이름 "톡톡 비딩"(임시, 바뀔 수 있음). 스티커 "yoon의 비딩 노트", 맨 아래 "made by yoon".

## 일하는 방식
- Canva 학습지는 읽기만 하고 고치지 않는다(2026-12-14 사용자 요청).
- 고치기 전에 문제와 대안을 먼저 보여주고 함께 정한 뒤 수정한다.
- 선택지는 팝업 질문 창보다 글로 정리해서 묻는다.

## 참고한 [윤윤] 학습지 (Canva 디자인 id)
2026-11-23에 아래 학습지와 사이트를 비교해서 A그룹(분명한 차이)과 B그룹(학습지끼리 다른 것, 위 기준에 결정 반영)을 고쳤다. 학습지가 바뀌면 해당 카드만 다시 비교한다.
- 오프닝·NT: 1NT 자연 응답·Stayman `DAHbU1QISwc` · 1NT Transfer·Texas·Smolen·마이너 Transfer `DAHbU6p-9no` · 2NT 오프닝 `DAHbQSUW6SA` · Strong 2♣·Waiting·Second Negative·Kokish `DAHbJpg7Ti8` · Weak Two·Ogust·Feature Ask `DAHbQXTxZms` · Preempt `DAHbbRV5zZ4`
- 응답·레이즈: SAYC 1수트 오픈 뒤 자연 응답 `DAHbbqEDwIk` · 1레벨 오픈과 응답 복습 `DAHT_wNH8D4` · 메이저 Raise `DAHboJ7NfEA` · Bergen·Jacoby·Splinter `DAHboIfI-2k` · Passed-hand·Drury `DAHboHjGkGU` · 마이너 Raise·Inverted `DAHbpIiFRg0`
- 리비드·2/1: 오프너 리비드 `DAHbbihuOsc` · 응답자 리비드 `DAHbjJgD0-8` · Reverse·Jump Shift·Ingberman `DAHbplLIvY4` · 2/1 첫 응답 `DAHbjlUpLG4` · 2/1 이후 `DAHbjhZ6PI8` · SAYC·2/1 실전 비교 `DAHbpsu77Os` · Game Try·Partscore `DAHboPO--ZY`
- 경쟁·확장·평가: 상대 1NT 방어 `DAHawcz2QDQ`(사본 여럿 중 최신) · 오버콜 통합 03 `DAHad__Mmyo` · 3차시 Overcall과 Advancer `DAHbjNyHY5U` · BART·Wolff `DAHbpZCC6qA` · Gazzilli·Transfer Walsh `DAHbpjIAuQA` · 핸드 평가 `DAHbOuB32Po`
- 비딩 기준이 아니라 제외: 미니브리지, 풍속도 수업자료, BRIDGE CLASS 플레이 실습.

## 남은 일
### 2026-11-30 학습지 전체 비교
[윤윤] 학습지 약 50개(오프닝·NT, 응답·레이즈, SAYC 리비드, 2/1·확장, 오버콜·방어, 더블·경쟁, 슬램, 부록 2–5 비교표)를 8묶음으로 비교해 반영했다. 이전 C그룹 항목은 대부분 카드에 들어갔다. 학습지끼리 충돌한 곳은 사용자에게 물어 정한다(아래 "열린 질문").
- 새 카드: handeval(핸드 평가·점수 세기), orebid(오프너 리비드 점수대별), rrebid(응답자 리비드), intrebid(오프너 리비드 뒤 상대 개입), ntdefadv(1NT 방어 뒤 어드밴서), vs1c(상대 Strong 1♣ 방어)
- 2026-11-30 충돌 결정(사용자): 합계 점수 ~22 파트스코어 · 23–24 초대 · 25+ 게임 · 1NT 뒤 3NT 10–15 · 4NT 16–17 · **Reverse 16+** · **오프너 점프 시프트 18+** · SAYC 2레벨 응답 뒤 메이저 반복은 보통 6장, 5장도 가능 · 지지점수 3–2–1 기본(5–3–1은 약속) · 짧은 수트 아너는 HCP와 짧음 중 큰 쪽만 · Minorwood·Non-Leaping Michaels는 표준 정의 유지 · 1m–(1♠) 네거티브 X 8+ · 상대 위크 투 뒤 2NT 오버콜 15–18 · Ingberman은 학습지 자연형 유지

### 2026-12-01 수정 학습지 재비교
수정된 [윤윤] 학습지 약 35개를 10묶음으로 다시 비교해 반영(점수 기준은 대부분 그대로, 행 추가 위주). NMF 응답자 기준은 11+ (2026-12-01 오후 사용자 결정), 1NT 리비드 뒤 응답자 2NT 10–12. 참고 학습지 추가: 상대 오프닝 방어 `DAHb1uXLnno`, 응답자 리비드 새 버전 `DAHcYsP7f9U`, 선택 심화 ① `DAHb1qh6Nig`(113쪽).

### 2026-12-01 오후 재비교와 결정
- 사용자 결정: 1M–1NT 6–10 확정 · 마이너 뒤 3NT 13–15 유지 · Minorwood·Non-Leaping Michaels 표준 정의 유지하고 학습지 정의를 추가 · 위크 투 뒤 일반 오버콜 12+ · 2레벨 오버콜 뒤 3레벨 새 수트 12+ 좋은 6장 NF · 어드밴서 새 수트(상대 XX 뒤) 4장 이상 · 2/1 카드에 SAYC 쪽 행 추가 · 1♦–3♣ 초대 미추가.
- 믹스드 레이즈(`mixed`) 보류는 2026-12-14에 풀었다(학습지 기준, 선택 약속).
- 변경된 학습지 16개를 다시 비교해 카드 약 30장 보강, 새 카드 reeval · scoring · impmp · oc3resp. NMF 응답자 11+ 확정.
- 학습지 쪽에서 고칠 곳: 1M–1NT 6–9로 적힌 쪽은 6–10으로, 마이너 뒤 3NT 13+ 표기는 13–15로.

### 학습지 완성 뒤 다시 맞출 카드 (사용자와 2026-11-24 합의)
학습지가 아직 없어 표준 숫자 + `chk: true`로 넣은 카드. 사용자가 학습지를 완성하면 점수·장수를 학습지대로 고치고 부족한 행을 추가한다.
- 1단계로 추가: `vsresp`(상대 응답 뒤 개입), `vsstay`(상대 Stayman·Transfer에 개입), `vsweaknt`(상대 Weak NT 방어), `delayed`(늦은 개입), `vsart`(상대 인위적 비드에 X)
- 이전에 추가: `vsweak2`, `vspre34`, `balraise` (대부분 표준 숫자)
- 2단계(아직 안 함, 선택 심화 후보): 상대 Strong 1♣(Precision 등) 방어, 상대 2NT 오픈·Gambling 3NT 방어, 상대 특수 오프닝(Flannery·Muiderberg·Namyats) 방어

### 그 밖에
- 학습지가 아직 없는 카드: LTC. XYZ·Checkback은 NMF 학습지 13쪽에 짧은 비교표만 있음(선택 약속).
- 개선 후보: 같은 비드 카드 구분(이름 크게), 알아두면/심화 구역 접기, 분류 이름 정리("상대 오프닝에 개입" vs "상대가 개입했을 때"), 검색 정확도(비드·이름 일치 우선), 표의 빈 점수 칸 처리.

## 새 PC로 옮길 때
1. Claude 데스크톱 앱 설치, 같은 계정으로 로그인.
2. "GitHub의 yomybomy/tokbidding을 문서 폴더에 내려받고, CLAUDE.md를 먼저 읽은 다음 이어서 하자"라고 요청.
3. Git·GitHub CLI 설치(winget `Git.Git`, `GitHub.cli`), `gh auth login --web`으로 로그인.
4. 학습지 비교가 필요하면 Canva 연결 확인.
