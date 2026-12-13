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

## 배포·권한 메모 (2026-12-13)

- 저장소: `gunje3352q-byte/jupjup-moa` (공개), Pages 소스 `main` / `/` (root), HTTPS 강제.
- 연결된 GitHub 권한으로는 **저장소 생성과 Pages 설정 API가 403**이었습니다(`gh repo create`, `POST /repos/{owner}/{repo}/pages`). 새 저장소·Pages는 브라우저(gunje3352q-byte 로그인)에서 만들고, 코드 반영은 `git push`로 합니다.
- 이 폴더는 저장소의 로컬 체크아웃입니다. 여기서 `git add -A && git commit && git push origin main`.
- 스레드 프로필(`@jupjup_spoon`) 링크와 카톡방(`open.kakao.com/o/geB0V1Yi`)이 이 사이트를 가리킵니다.
