# MDpro 검색google Chrome 연결 확장 1.2.0

[확장 ZIP 다운로드](./google-overview-extension.zip)

GitHub 로그인 없이 받을 수 있습니다. ZIP은 Chrome 웹 스토어의 자동 설치 패키지가 아닙니다.

1. ZIP을 다운로드하고 압축을 풉니다.
2. Chrome 주소창에 `chrome://extensions`를 입력합니다.
3. 개발자 모드를 켜고 **압축해제된 확장 프로그램을 로드합니다**를 누릅니다.
4. `manifest.json`이 들어 있는 압축 해제 폴더를 선택합니다.
5. [MDproViewer](https://mdproviewer.vercel.app/)를 새로고침합니다.
6. ENV → 기능 표시·사용 도구에서 검색google 버튼을 켜거나 문서의 `@검색google`을 실행합니다.

ASKUP 검색은 이 확장 설치 없이 사용할 수 있습니다. 이 확장은 Google에서 실제 제공된 AI Overview를 읽어 Viewer로 전달합니다. Google이 답변을 제공하지 않거나 보안 확인이 필요한 경우 결과를 만들지 않고 오류를 알립니다. 확장 내부의 화면에 보이지 않는 Google 프레임을 사용하며 검색 탭을 만들지 않습니다. Chrome 116 이상에서 사용합니다.

권한: offscreen, declarativeNetRequestWithHostAccess 및 Google .com/.co.kr. Viewer Vercel/localhost/127.0.0.1 연결과 명시적으로 요청한 검색만 처리하며 문서 전체·API 키·비밀번호는 전송하지 않습니다. 업데이트는 ZIP을 다시 풀고 Chrome 확장 카드 새로고침 및 Viewer 새로고침으로 적용합니다.

배포 확인: 2026-12-15 · 버전 1.2.0 · 13064 bytes
SHA256: `1bbfd4ff496c7da31b4f474f8a27d9e09630a0fa239d59ea09db9387db40b1a4`
