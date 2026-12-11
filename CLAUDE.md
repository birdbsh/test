# 이 프로젝트에서 일할 때

## 사용자
- 사용자는 개발자가 아니에요. 개발 용어 없이 쉬운 한국어로 설명하세요.
- 사용자가 꼭 해야 하는 일(로그인, 승인)만 부탁하고, 나머지는 최대한 직접 하세요.

## 이 프로젝트
- 할 일 리스트 웹앱: `index.html` 한 파일. 모든 사용자가 같은 목록을 공유해요.
- 저장소: Firebase Firestore (프로젝트 `birdsh-2a776`, 컬렉션 `todos`). 설정값은 `firebase-config.js`, 보안 규칙 원본은 `firestore.rules`.
  - 규칙을 바꾸면 사용자가 Firebase 콘솔 > Firestore > 규칙 탭에 직접 붙여넣고 게시해야 해요.
- 사이트 주소: https://birdbsh.github.io/test/ (GitHub Pages, `main` 브랜치 기준, 올리면 1~2분 뒤 반영)

## 설치된 스킬 (`.claude/`)
agent-browser, find-skills, GSD(`/gsd:*`), taste-skill, mcp-builder

클라우드 작업 공간에서 쓸 때 필요한 설정:
- **agent-browser**: 매 작업마다 `npm i -g agent-browser`로 설치하고, 브라우저는 새로 받지 말고 이미 있는 것을 쓰세요:
  `export AGENT_BROWSER_EXECUTABLE_PATH=$(ls /opt/pw-browsers/chromium-*/chrome-linux*/chrome | head -1)`
- **find-skills** (`npx skills ...`): 앞에 `NODE_USE_ENV_PROXY=1`을 붙여야 검색 결과가 나와요.
