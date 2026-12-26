# Minecraft AI Studio — Web Edition 1.0

iPad Safari, Galaxy and desktop browser에서 사용하는 GitHub Pages용 정적 웹앱입니다.

## 구현된 기능
- `.mcaddon`, `.mcpack`, `.zip` 파일 가져오기 및 ZIP 내부 파일 탐색
- 텍스트 파일 편집, 생성, 삭제, 저장
- JSON 파일 구문 검사 및 전체 JSON 검사
- 프롬프트 기반 기본 건축 함수 생성(평지 바닥, 주택 외벽/창문/지붕/출입구, 일부 옵션형 수영장·정원·2층)
- 생성한 `build.mcfunction`과 Behavior Pack을 `.mcaddon`으로 패키징
- 프로젝트 ZIP 및 mcpack 내보내기
- OpenAI 호환 Chat Completions API 연결(선택 기능)
- PWA 설치 및 기본 정적 파일 캐시

## 지원하지 않는 기능 / 주의
- 기존 `.mcworld`의 LevelDB 청크·지형을 직접 읽고 편집하는 기능은 없습니다. `.mcworld`를 ZIP처럼 열 수 있는 경우에도 바이너리 LevelDB 데이터베이스는 편집하지 않습니다.
- 이 앱은 완성된 LevelDB 월드(.mcworld)를 새로 생성하지 않습니다. 대신 Bedrock Behavior Pack의 함수 파일을 만들어 Minecraft 월드에서 실행하여 건축합니다.
- 건축 생성기는 프롬프트의 일부 키워드를 해석하는 규칙 기반 생성기입니다. 자연어의 모든 의미를 자동으로 이해하지는 않습니다. AI API를 연결하면 별도의 질의응답·코드 분석을 사용할 수 있지만, 현재 AI 응답을 자동으로 프로젝트 파일에 적용하지 않습니다.
- 모든 Minecraft 버전/서버/실험 기능에서의 호환성을 보증하지 않습니다. 생성된 애드온은 테스트 월드에서 확인하세요.
- API 키를 브라우저에서 직접 입력하는 방식은 개인 테스트용입니다. 공개 배포 서비스에서 사용자의 API 키를 보호하려면 별도의 서버 프록시가 필요합니다. 키를 GitHub 저장소에 올리지 마세요.

## GitHub Pages 배포 (iPad Safari)
1. GitHub에서 로그인하고 `New repository`를 누릅니다.
2. 저장소 이름을 `minecraft-ai-studio`로 지정하고 Public 또는 Private을 선택한 뒤 `Create repository`를 누릅니다. GitHub Pages 무료 공개 배포는 저장소 설정과 계정 조건에 따라 달라질 수 있습니다.
3. 저장소 화면에서 `Add file` → `Upload files`를 선택합니다.
4. 이 ZIP을 먼저 iPad의 파일 앱에서 압축 해제합니다. 폴더 안의 `index.html`, `app.js`, `manifest.webmanifest`, `sw.js`, `README.md` 파일을 업로드합니다. ZIP 파일 자체만 올리면 웹앱이 실행되지 않습니다.
5. 업로드 화면 아래 `Commit changes`를 누릅니다.
6. 저장소 `Settings` → `Pages`로 이동합니다.
7. `Build and deployment`의 Source를 `Deploy from a branch`로 선택합니다.
8. Branch를 `main`, 폴더를 `/(root)`로 선택하고 `Save`를 누릅니다.
9. 배포가 끝나면 Pages 화면에 표시되는 `https://계정이름.github.io/minecraft-ai-studio/` 주소를 엽니다.
10. iPad Safari 공유 버튼 → `홈 화면에 추가`를 선택하면 앱 아이콘으로 실행할 수 있습니다.

## Minecraft에서 건축 애드온 사용
1. World Studio에서 건축 설명과 기준 좌표를 입력하고 `건축 함수 생성`을 누릅니다.
2. `.mcaddon 다운로드`를 누릅니다.
3. 다운로드 파일을 iPad 파일 앱에서 탭하고 공유/열기 메뉴에서 Minecraft를 선택합니다. Minecraft가 가져오기 완료 메시지를 표시하는지 확인합니다.
4. Minecraft에서 새 월드를 만들거나 테스트 월드를 엽니다.
5. 월드 설정의 Behavior Packs에서 `Minecraft AI Studio` 팩을 활성화합니다.
6. 치트가 허용된 월드에서 채팅을 열고 `/function build`를 실행합니다.
7. 기본 생성 좌표는 `0 64 0`입니다. 건축 전에 해당 위치가 비어 있고 안전한지 확인하고, 필요하면 World Studio에서 기준 좌표를 바꾸세요.

## 로컬 테스트
GitHub Pages에 올리기 전에 `index.html`을 브라우저에서 열어 UI를 확인할 수 있습니다. PWA 설치와 Service Worker는 HTTPS 또는 localhost 환경에서만 정상 동작합니다. JSZip CDN을 사용하므로 압축 가져오기/내보내기는 인터넷 연결이 필요합니다.
