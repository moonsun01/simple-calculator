# Simple Calculator

정적 웹 계산기를 만들고 GitHub Actions로 빌드·테스트를 자동화하는 실습용 초기 저장소입니다.

## 현재 구성

- [package.json](package.json) — `src/`를 포트 8080으로 제공하는 `npm start` 명령을 정의합니다.
- [.gitignore](.gitignore) — 의존성과 테스트 산출물 등 커밋에서 제외할 항목을 정의합니다.

계산기 화면 소스와 테스트, CI 워크플로는 실습에서 추가하는 단계입니다. `src/`에 HTML, CSS, JavaScript를 추가한 뒤 `npm start`를 실행하면 [localhost:8080](http://localhost:8080)에서 확인할 수 있습니다.
