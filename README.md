# 줍줍 한 스푼 (jupjup-moa)

무료 이벤트·혜택을 직접 확인해서 모아 두는 공개 사이트입니다.

- 사이트: https://gunje3352q-byte.github.io/jupjup-moa/
- 카카오톡 오픈채팅방: https://open.kakao.com/o/geB0V1Yi
- 스레드: https://www.threads.com/@jupjup_spoon

## 고치는 법

`index.html` 하나에 화면과 이벤트 목록이 모두 들어 있습니다.

- 이벤트 추가·수정: `const EVENTS = [ ... ]` 배열
  - `deadline`은 `YYYY-MM-DD`. D-day와 "오늘 마감" 표시는 접속한 날짜(한국 시간) 기준으로 자동 계산되고, 마감이 지난 이벤트는 목록에서 자동으로 빠집니다.
  - `noLogin: true`면 "⚡ 로그인 없음" 탭에 들어갑니다.
  - `url`은 반드시 공식 페이지 주소.
- 브랜드 문구는 `줍줍 한 스푼`으로 통일합니다.
- `main` 브랜치에 push하면 GitHub Pages가 자동으로 다시 배포합니다(1분 안팎).
