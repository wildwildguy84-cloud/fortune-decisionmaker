# 🔮 「나의 운세는?」 — 오늘 밤 꿈이 건네는 행운의 토템

decisionmaker.kr 계열의 네 번째 웹게임. 2개의 사전 변수 + 꿈속 7문항으로
**행복·행운 비율(5종) · 행운의 색(8종) · 행운의 동물 토템(7종)** 을 뽑는다.

- 디자인 톤: **몽환적 파스텔 루시드 드림 수채화 타로** (「나의 전생은?」의 어두운 밤·촛불과 구분)
- 모바일 세로 전용 `max-width:440px` 중앙 정렬, 질문 화면은 스크롤 없이 한 화면
- 배포: **https://fortune.decisionmaker.kr/** — GitHub Pages(`wildwildguy84-cloud/fortune-decisionmaker`, `main` / root), HTTPS 적용 완료(2026-12-13).
- `오늘의 한 줄 운세`는 **결과 5종 × 기분 4종 = 20종**(`FORTUNE_LINES[r.result][moodIdx]`).

## 파일

```
fortune-game/
  index.html                 게임 본체 (HTML+CSS+JS 한 파일, 외부 의존 없음)
  CNAME                      fortune.decisionmaker.kr (GitHub Pages 커스텀 도메인)
  assets/
    cover.webp               표지 (820×820)
    og-cover.png             OG 커버 1200×630 (표지 아트 + 국문 타이포 합성)
    og-r/r1-…~r5-beluga.png  결과별 OG 썸네일 35장 = 5가지 운세 × 7가지 토템 (1200×630, 115~145KB)
    bg-q1~q7.webp            질문 배경 (800×1200)
    card-q1-a/b ~ q7-a/b     선택지 타로카드 (560×840, 2:3)
    res-1~5.webp             결과 상징 (620×620)
    animal-0~6.webp          동물 토템 (620×620)
  r/
    r1-capybara.html ~       결과별 정적 공유 페이지 35개 — og:* 메타만 담고 사람이 열면 ../ 로 넘긴다
  src/
    prompts.tsv              일러스트 33장 프롬프트(경로 + 영문 프롬프트)
    gen_images.py            `images` CLI 병렬 생성 (5워커, 이미 있으면 skip)
    process_assets.py        리사이즈·크롭 → WebP 경량화 + OG 커버 합성
    make_og.py               OG 커버만 다시 만들 때
    make_og_results.py       결과별 OG 썸네일 35장 생성 (PIL, --인자로 일부만)
    gen_result_pages.py      r/*.html 35개 생성
    verify_paths.py          2,560경로 파이썬 독립 검산
    verify_fortune_lines.py  20종 한 줄 운세 실브라우저 검산(승인 문안과 대조)
    browser_test.py          Playwright 실브라우저 검수(390×844·360×640) + 스크린샷 + 자산 105개 200 확인
    verify_share.py          공유 버튼 5경로 검산(share 전송·성공·취소·실패 폴백·클립보드 없음)
    verify_og.py             결과별 OG 썸네일·공유 페이지 35쌍 검수(메타·리다이렉트·이미지 200)
    live_verify_share.py     라이브 사이트에서 실제 클릭 → Supabase game_events 적재까지 대조
  evidence/                  스크린샷 + verify-report.json
```

## 게임 규칙

가중치 `W = [1,2,2,2,3,3,4]` (합 17). 안정 선택 → 행복 +w, 도전 선택 → 행운 +w.

| 도전 점수 s | 결과 | 행복/행운 |
|---|---|---|
| ≤5 | 🌿 온전한 행복 | 100 / 0 |
| 6–7 | ☀️ 따뜻한 여유 | 75 / 25 |
| 8–9 | ⚖️ 절묘한 균형 | 50 / 50 |
| 10–11 | ✨ 설레는 도약 | 25 / 75 |
| ≥12 | 🔥 거침없는 행운 | 0 / 100 |

- 행운의 색 = `moodIdx * 2 + (s >= 9 ? 1 : 0)` → 8종 (민트 그린 … 에메랄드)
- 동물 토템 = `(personIdx * 3 + (s >= 9 ? 2 : 0) + moodIdx) % 7` → 7종 (카피바라 … 벨루가)
- 좌우 순서는 문항별로 섞음 `ORDER = ['ab','ba','ba','ab','ba','ab','ba']` (한쪽만 누르는 습관 방지)
- `오늘의 한 줄 운세` = `FORTUNE_LINES[결과 0~4][기분 0~3]` → 20종
  (기분 0 ☀️ 상쾌함 · 1 ☁️ 평온함 · 2 ⚡ 두근거림 · 3 🌧️ 조금 지침)
- 계산 함수는 `window.FORTUNE.compute(mood, person, choices)` 하나뿐이고, 화면·검증이 같은 함수를 쓴다.

## 다시 만들기 / 검증

```bash
# 일러스트 33장 (이미 있는 파일은 건너뜀, FORCE=1 이면 재생성)
python3 fortune-game/src/gen_images.py
# WebP 경량화 + OG 커버
python3 fortune-game/src/process_assets.py
python3 fortune-game/src/make_og.py        # OG만 다시
# 2,560경로 독립 검산 (파이썬 미러)
python3 fortune-game/src/verify_paths.py
# 실브라우저 검수 (로컬 서버를 스크립트가 직접 띄운다)
python3 fortune-game/src/browser_test.py
# 공유 버튼 5경로 (로컬, Supabase 전송은 route로 가로채 201 처리 — 운영 DB 무기록)
python3 fortune-game/src/verify_share.py
# 라이브 공유 실검증 (실제 클릭 → game_events 적재 확인. 검증용 share 행이 쌓인다)
python3 fortune-game/src/live_verify_share.py
```

Chromium 실행에 `libnspr4` 등이 없어 막히면:

```bash
export LD_LIBRARY_PATH=/workspace/work/libs/usr/lib/x86_64-linux-gnu:/workspace/work/libs/root/usr/lib/x86_64-linux-gnu:/workspace/tmp/deb/x/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH
```

## v1.1 (2026-12-16) — 드림보트 히든게임 리뷰 반영

1. **비율 표현**: 게이지 옆에 `가득 · 넉넉 · 반반 · 살짝 · 잠시 쉼` 말을 붙이고, 게이지 아래
   `#gauge-note`에 그날 마음을 풀어 쓴 한 줄을 넣었다(`BALANCE[5]`). `0%`는 흐린 톤(`.zero`)으로
   낮춰 차갑게 도드라지지 않게 했다. 공유 문구도 `행운 100% · 행복 0%` 대신
   `행운 가득, 행복은 잠시 쉼`처럼 말로 쓴다.
2. **3·4번째 꿈 문장**: 마침표로 끝나던 두 문장을 다른 문항과 같은 `… 어떻게 할까요?` 호흡으로 맞췄다.
3. **`← 이전` 버튼**: 기분·사람 화면과 꿈 1~7 화면 왼쪽 위에 넣었다(`#back-mood` · `#back-person` ·
   `#qback`). 점수는 누적 변수 대신 `sumPicks()`가 `state.picks`에서 매번 다시 계산하고, 다시 고른
   문항 뒤쪽의 예전 선택은 버린다. 돌아간 문항에는 이전에 고른 카드가 `.chosen`으로 표시된다.
4. **결과 화면 '이 운세로 이어진 선택'**: 결과 방향과 맞는 가중치 큰 선택 2개 + 기분·사람 조합
   (행운의 색·토템 결정)을 짚고, `<details id="allpicks">`로 기분·사람·7문항·도전 합계 전체를 편다.
5. **가이드 접기**: 결과 화면 아래 안내를 `<details class="guide-box">`로 감싸 기본은 접힌 버튼
   하나로 두었다(정적 텍스트는 그대로 HTML에 있음). 표지·질문 화면에는 나오지 않는다.

검수: `tests/v11_test.py` (PC 1280×900 · 390×844 · 360×800 실플레이, 이전 왕복 점수 정합성,
PC 공유 클립보드+토스트, 전체 보기·가이드 펼침, 가로 넘침 0, 콘솔 에러 0).

## 추적 / 수익화

| 도구 | 값 | 비고 |
|---|---|---|
| Supabase `game_events` | `game_id = fortune` | anon INSERT 전용. `?notrack`·`dm_track_off`·`navigator.webdriver`면 전송 안 함 |
| GA4 | `G-PKJFSR5489` | |
| Clarity | `zrb990sii6` | |
| AdSense | `ca-pub-6250048545024645` / 슬롯 `2565528432` | **localhost에서는 광고를 띄우지 않는다**(`IS_LOCAL`). 배포 후 슬롯 ID가 이 계정의 실제 단위인지 확인 |
| Buy Me a Coffee | `buymeacoffee.com/beingwell` | |

이벤트: `start` · `mood_select` · `person_select` · `answer`(q1~q7) · `result` · `share` · `restart`

`share`(버튼 클릭)는 공유 창을 열기 전에 기록한다. `result_key` = `r1`~`r5`,
`choice_text` = `결과명 / 색 이름 / 동물 이름`, `meta` = `{result, color, animal, share_url}`.
v1.1부터 OS 공유 창은 터치 기기(`pointer: coarse`)에서만 띄운다. 데스크톱(PC 크롬)은
`navigator.share`가 있어도 OS 공유 창이 뜨지 않는 경우가 많아, 처음부터 클립보드 복사
(`navigator.clipboard` → `execCommand` 폴백)로 가고 `링크를 복사했어요!` 토스트를 띄운다.
터치 기기에서 공유가 실패(성공·AbortError 제외)해도 같은 복사 경로로 넘어가며, 복사가
끝내 막히면 결과 링크를 주소 상자(`#share-url`)에 보여 준다. 어느 경우에도 버튼이
무반응으로 끝나지 않는다.

공유 문구는 OS가 `title`과 `text`를 이어 붙이기 때문에 `text`에 제목 줄을 넣지 않는다
(`title: "나의 운세는?"`, `text`는 `오늘 밤 꿈이 건네준 나의 운세:` 로 시작).
클립보드 복사 경로에만 제목이 없으므로 `[나의 운세는? ✨]` 첫 줄을 붙인다.
공유 주소는 결과·토템별 정적 페이지 `https://fortune.decisionmaker.kr/r/r{결과}-{토템}.html`
(`sharePageUrl()`)라 카톡 미리보기에 그 결과의 OG 썸네일이 붙는다.

## 배포 상태 / 재배포

1. `index.html`의 `og:url` · `og:image` · `twitter:image` · `canonical`은 `https://fortune.decisionmaker.kr/` 로 맞춰져 있다.
2. AdSense 슬롯 ID `2565528432` — 이 계정의 실제 단위인지 한 번 더 확인.
3. 수정 후 재배포: 원격 브라우저(저장된 GitHub 세션)로 `https://github.com/wildwildguy84-cloud/fortune-decisionmaker/upload/main` 에 `index.html`을 올려 커밋하면 GitHub Pages가 자동 배포한다(라이브 반영 보통 20초~1분, HTML 캐시 최대 10분). 결과별 썸네일·공유 페이지를 바꿀 때는 `assets/og-r/`(35장)와 `r/`(35개)를 같은 방식으로 올린다.
4. 배포 후 `https://fortune.decisionmaker.kr/` 에서 파일 크기 일치와 실제 1회 플레이로 `오늘의 한 줄 운세`를 확인하고, `https://fortune.decisionmaker.kr/r/r3-capybara.html` 이 200 + OG 메타를 내려주며 브라우저에서는 첫 화면으로 넘어가는지 본다.

```bash
python3 fortune-game/src/make_og_results.py    # 썸네일 35장
python3 fortune-game/src/gen_result_pages.py   # 공유 페이지 35개
python3 fortune-game/src/verify_og.py          # 35쌍 검수(로컬 서버 + 실브라우저 리다이렉트)
```
