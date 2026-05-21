# Heo Gyun Quiz & Learning Project

Heo Gyun Quiz & Learning Project는 조선시대의 혁명적 사상가이자 작가인 허균(許筠)의 생애와 업적을 알리기 위한 웹 기반 교육용 퀴즈 프로그램입니다.

## Project Overview

- **Purpose:** 사용자가 퀴즈를 통해 허균의 사상(호민론), 작품(홍길동전), 그리고 역사적 배경을 재미있게 학습할 수 있도록 환경을 제공합니다.
- **Main Technologies:**
  - **Language:** JavaScript (Vanilla JS, ES6+)
  - **Markup/Styling:** HTML5, CSS3 (Vanilla)
- **Architecture:** 
  - 별도의 서버나 빌드 도구 없이 브라우저에서 단독 실행 가능한 **Standalone Static Web Page** 구조입니다.
  - 문제 데이터는 `index.html` 내부에 `questionBank` 배열 형태로 포함되어 있어 이식성이 높습니다.

## Building and Running

이 프로젝트는 클라이언트 사이드 웹 애플리케이션으로 별도의 설치 과정이 필요하지 않습니다.

- **Run in Browser:** `heo_gyun_quiz/index.html` 파일을 크롬(Chrome), 엣지(Edge) 등의 현대적 웹 브라우저에서 실행합니다.
- **Run Version (Legacy):** `heo_gyun_quiz/허균퀴즈.html` (5문제 고정 버전)
- **Run Version (Latest):** `heo_gyun_quiz/index.html` (15문제 문제은행 버전)
- **Clean Artifacts:** 프로젝트가 단일 파일들로 구성되어 있어 별도의 clean 명령어가 필요하지 않습니다.

## Testing and Quality

현재 자동화된 테스트 프레임워크는 도입되어 있지 않으며, 수동 검증을 원칙으로 합니다.

- **Manual Testing:** 브라우저에서 퀴즈를 실행하여 다음 사항을 확인합니다.
  - 문제 및 보기의 무작위 추출 및 섞기 기능 작동 여부
  - 정답 선택 시 피드백 및 역사적 해설 표시 정상 작동 여부
  - 모든 문제를 풀었을 때의 결과 화면 점수 계산 로직
- **Individual Checks:** 브라우저 개발자 도구(Console)에서 자바스크립트 에러 발생 여부를 확인합니다.

## Development Conventions

- **Language:** 사용자 인터페이스(UI) 및 역사적 콘텐츠는 모두 **한국어**로 작성합니다.
- **Coding Style:** 
  - 외부 라이브러리(jQuery, Tailwind 등)를 지양하고 Vanilla 기술만을 사용하여 가볍고 빠른 로딩을 지향합니다.
  - CSS는 `:root` 변수를 활용하여 일관된 테마(Primary: #2c3e50, Accent: #e67e22)를 유지합니다.
- **Logic:** 새로운 문제를 추가할 때는 `questionBank` 배열에 객체 형식으로 추가하며, 반드시 `explanation` 필드에 역사적 근거를 포함해야 합니다.

## Documentation

- 프로젝트의 주요 변경 사항 및 가이드라인은 본 `GEMINI.md` 파일에 기록합니다.
- 새로운 퀴즈 기능을 추가하거나 문제 데이터를 확장할 경우 본 파일의 `Project Overview`나 `Key Files` 섹션을 업데이트합니다.
- 향후 문제 데이터를 외부 JSON으로 분리할 경우 관련 경로를 여기에 문서화합니다.
