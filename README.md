# Heo Gyun Quiz & Learning Project

조선시대의 혁명적 사상가이자 작가인 허균(許筠)의 생애와 업적을 알리기 위한 웹 기반 교육용 퀴즈 프로그램입니다.

## 🚀 프로젝트 개요 (Project Overview)

- **목적:** 사용자가 퀴즈를 통해 허균의 사상(호민론), 작품(홍길동전), 그리고 역사적 배경을 재미있게 학습할 수 있도록 합니다.
- **주요 기술:**
  - **Language:** JavaScript (Vanilla JS, ES6+)
  - **Markup/Styling:** HTML5, CSS3 (Vanilla)
- **아키텍처:** 
  - 별도의 서버나 빌드 도구 없이 브라우저에서 단독 실행 가능한 **Standalone Static Web Page** 구조입니다.
  - 문제 데이터는 HTML 내부에 `questionBank` 배열 형태로 포함되어 있습니다.

## 💻 실행 방법 (Running)

이 프로젝트는 클라이언트 사이드 웹 애플리케이션으로 별도의 설치 과정이 필요하지 않습니다.

- **브라우저에서 실행:** `heo_gyun_quiz/허균퀴즈.html` 파일을 크롬(Chrome), 엣지(Edge) 등의 현대적 웹 브라우저에서 실행합니다.

## 🛠 개발 컨벤션 (Development Conventions)

- **언어:** UI 및 콘텐츠는 모두 **한국어**로 작성합니다.
- **코딩 스타일:** 
  - 외부 라이브러리(jQuery, Tailwind 등) 없이 Vanilla 기술만을 사용하여 가볍고 빠른 로딩을 지향합니다.
  - CSS는 `:root` 변수를 활용하여 일관된 테마(Primary: #2c3e50, Accent: #e67e22)를 유지합니다.
- **로직:** 새로운 문제를 추가할 때는 `questionBank` 배열에 객체 형식으로 추가하며, `explanation` 필드에 역사적 근거를 포함해야 합니다.

## 📄 라이선스 (License)

이 프로젝트는 교육적 목적으로 제작되었습니다.
