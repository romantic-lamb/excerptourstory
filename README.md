# 발췌기

**바로 쓰기 → https://romantic-lamb.github.io/excerptourstory/**

AI 채팅(SillyTavern, 그 밖의 채팅 플랫폼)을 붙여 넣고 다듬어 **이미지 · PDF · HTML** 발췌본으로 만드는 도구입니다.
설치 없이 브라우저에서 바로 쓰고, 붙여 넣은 글은 브라우저 밖으로 나가지 않습니다.

## 쓰는 법

1. **쓰기** 탭에서 `+ 대사`, `+ 지문`으로 칸을 만들어 글을 쓰거나 붙여 넣습니다.
   - `한꺼번에 붙여넣기`: 채팅을 통째로 넣으면 대사와 지문을 칸으로 나눠 줍니다. `이름 |`으로 시작하는 문단은 그 화자의 대사가 됩니다.
   - `채팅 파일에서 가져오기`: SillyTavern의 `.jsonl` 채팅 파일에서 메시지를 골라 가져옵니다. 마크다운(`.md`)이나 텍스트로 저장한 로그는 붙여넣기 창으로 열리고, `---` 장면 구분은 구분선이 됩니다.
   - `글 형식`: `"대사" 지문`(따옴표 안이 대사)과 `*지문* 대사`(별표 안이 지문) 중에 고릅니다.
   - `여러 칸 고르기`: 칸을 골라 화자를 한 번에 바꾸거나, 하나로 합치거나, 지웁니다. `번갈아 넣기`로 고른 대사 칸에 두 화자를 번갈아 넣을 수도 있습니다.
   - 원문 병기: `"You went quiet." (조용해졌네.)`처럼 대사 뒤에 괄호로 번역을 붙이면 번역을 위에, 원문을 아래에 작게 두 줄로 보여 줍니다. 꾸미기에서 둘 다 · 번역만 · 원문만, 원문 크기와 글꼴을 정할 수 있습니다.
   - 칸 안에서 `||가릴 글||`처럼 감싸면 검은 막대나 ●●●로 가려집니다.
   - `글자 바꾸기`: 캐릭터 이름처럼 가리고 싶은 말을 다른 글자로 바꿉니다. 칸의 글은 그대로 두고 미리보기와 저장 결과에서만 바뀝니다.
2. **꾸미기** 탭에서 모양(책장 · 대본 · 커스텀 · 녹취록 · 말풍선 · 창 · 게임 대화창), 글꼴, 크기, 자간, 장평, 색, 간격, 여백, 구분선 모양을 정합니다. 슬라이더 옆 칸에 숫자를 바로 쳐 넣을 수도 있습니다.
   - 게임 대화창(RPG · 비주얼 노벨)은 배경 그림을 깔고 '게임 화면처럼 한 장에 한 칸씩'으로 뽑을 수 있습니다.
   - 미리보기의 문단을 누르면 쓰기 탭의 그 칸으로 이동합니다.
3. 오른쪽 미리보기 위에서 **이미지 / PDF / HTML**을 골라 저장합니다. 긴 글은 비율이나 장수를 정해 여러 장으로 나눌 수 있고, 나뉜 장은 미리보기에 저장될 모습 그대로 한 장씩 보입니다. 한 장짜리 이미지는 `이미지 복사`로 클립보드에 바로 넣을 수 있습니다.

꾸미기 값과 쓰던 글은 그 브라우저에 자동으로 기억됩니다. `내 설정`에서 이름을 붙여 저장하거나 파일로 내려받을 수도 있습니다.

## 드림랜드에서 바로 보내기

[드림랜드(DreamLand)](https://github.com/geminibug2026/DreamLand)용 확장 **발췌기 연결**을 쓰면, 보고 있는 채팅을 파일로 내보내지 않고 발췌기로 바로 보낼 수 있습니다.

1. 드림랜드 › 확장 › **URL로 설치**에 아래 주소를 넣습니다.
   ```
   https://github.com/romantic-lamb/excerptourstory/blob/main/dreamland/excerpt-bridge.js
   ```
2. 메시지 메뉴의 **발췌기로 보내기**를 누르면 그 메시지를 골라 둔 채로 발췌기가 열립니다. 장면 패널의 **발췌기** 칸이나 `/excerpt 20`(최근 20개 골라 두기)으로도 엽니다.
3. 발췌기에서 메시지 고르기 창이 열리면 범위를 더 고르고 `고른 메시지 가져오기`를 누릅니다.

- 번역해 둔 메시지는 번역문을 보냅니다. 장면 패널에서 늘 원문으로 바꿀 수 있습니다.
- 채팅은 서버를 거치지 않습니다. 짧으면 주소의 `#` 뒤에 압축해 담고(이 부분은 서버로 가지 않습니다), 길면 드림랜드가 연 발췌기 창에만 직접 건넵니다.
- 창이 열리지 않으면 장면 패널의 `파일로 내려받기`로 받은 `.jsonl`을 `채팅 파일에서 가져오기`로 여세요.
- 업데이트는 자동입니다. 설치하는 파일은 껍데기이고, 켤 때마다 `dreamland/core.js`를 받아 실행합니다.

## 내 깃허브에서 열기 (GitHub Pages)

1. 이 폴더의 파일(`index.html`, `README.md`, `.nojekyll`)을 공개 저장소에 올립니다.
2. 저장소의 **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 고르고 저장합니다.
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소 이름>/` 주소로 열립니다.

파일은 `index.html` 하나로 동작합니다. 빌드 과정이 없습니다.

## 개인정보

- 붙여 넣은 글, 불러온 채팅 파일, 프로필 그림, 배경 그림은 **브라우저 안에서만** 처리합니다. 서버로 보내지 않고, 이 도구에는 서버가 없습니다.
- 페이지가 바깥에서 받아 오는 것은 아래의 라이브러리와 글꼴 파일뿐입니다.

## 쓰인 것들

라이브러리 (cdnjs에서 불러옵니다)

| 이름 | 쓰임 | 라이선스 |
|---|---|---|
| [html2canvas](https://github.com/niklasvh/html2canvas) 1.4.1 | 이미지로 그리기 | MIT |
| [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 | PDF 만들기 | MIT |
| [Showdown](https://github.com/showdownjs/showdown) 2.1.0 | 마크다운 | MIT |
| [DOMPurify](https://github.com/cure53/DOMPurify) 3.0.6 | 붙여 넣은 HTML 정리 | Apache-2.0 / MPL-2.0 |

글꼴 (저장소에 넣지 않고, 고를 때 각 배포처에서 불러옵니다)

| 글꼴 | 만든 곳 | 불러오는 곳 |
|---|---|---|
| [Pretendard](https://github.com/orioncactus/pretendard) | 길형진 | jsDelivr |
| [Wanted Sans](https://github.com/wanteddev/wanted-sans) | 원티드랩 | jsDelivr |
| [갈무리11](https://github.com/quiple/galmuri) | 이민서 | jsDelivr |
| [페이퍼로지](https://noonnu.cc/font_page/1456) | 이주임 × 김도균 | 눈누 CDN |
| [리디바탕](https://noonnu.cc/font_page/324) | 리디 | 눈누 CDN |
| [조선굴림체](https://noonnu.cc/font_page/415) | 조선일보 | 눈누 CDN |
| [조선일보명조체](https://noonnu.cc/font_page/63) | 조선일보 | 눈누 CDN |
| [수트 SUIT](https://noonnu.cc/font_page/845) | SUNN YOUN | 눈누 CDN |
| [스위트 SUITE](https://noonnu.cc/font_page/1150) | SUNN YOUN | 눈누 CDN |
| [KBIZ한마음명조체](https://noonnu.cc/font_page/12) | 중소기업중앙회 × 헤움디자인 | 눈누 CDN |
| [부크크 명조](https://noonnu.cc/font_page/1084) | 부크크 | 눈누 CDN |
| [부산단디명조](https://noonnu.cc/font_page/1990) | 부산광역시 (공공누리 제1유형) | 눈누 CDN |
| [창원단감둥근체](https://noonnu.cc/font_page/1700) | 창원특례시 | 눈누 CDN |
| [레페리포인트 Oblique](https://noonnu.cc/font_page/823) | 레페리 × 윤디자인 | 눈누 CDN |
| [림굴](https://noonnu.cc/font_page/1909) | Monad ABXY | 눈누 CDN |
| [Mona12](https://github.com/MonadABXY/mona-font) (이모지 포함) | Monad ABXY | jsDelivr |
| Orbit, Noto Sans KR, Noto Serif KR, IBM Plex Sans KR, 고운바탕, 고운돋움, 나눔명조, 함렛 | 각 제작자 | Google Fonts |

각 글꼴의 사용 범위는 배포처의 라이선스를 따릅니다.

## 알아 둘 점

- PDF는 글자가 그림으로 들어가 텍스트 선택과 검색이 되지 않습니다. 글자를 살려야 하면 HTML로 저장하세요.
- 메시지 속 외부 링크 이미지는 그려지지 않습니다.
- 모양 이름에 나오는 카카오톡, iMessage, Safari, Windows 98은 각 회사의 상표이며, 이 도구는 그 회사들과 관계가 없습니다. 해당 모양은 색과 틀의 분위기만 빌린 것입니다.
