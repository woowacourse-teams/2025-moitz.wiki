# ⚙️ 플랫폼, 환경 정의 및 이유

## ✅ 플랫폼 : 모바일 우선 정책
- 모바일 뷰 중심 웹으로 최소와 최대의 모바일을 고려해서 반응형으로 구현 에정
- 별도 앱 다운로드 없이 모바일 브라우저에서 접근 가능


## ✅ 개발 환경
- Node.js v18+
- 패키지 매니저: npm
- 프레임워크: React
- 번들러: Webpack
- 프로젝트 구조: FSD (Feature-Sliced Design)


## ✅ 파일 및 폴더 구조

### 목적
- 프로젝트 구조의 일관성을 유지해 전반적인 유지보수성과 가독성을 향상시킨다.

### 폴더 구조 기준
- **FSD (Feature-Sliced Design)** 구조 도입
  - **장점**
    - 기준점이 명확하여 팀원이 나눠서 작업할 때 유리
    - Bottom-up 방식으로 기능 구현이 수월함
- 기능 단위 또는 도메인 단위로 파일 및 폴더를 분리
- 폴더 구조 참고자료  
  - [velog - 도메인 컴포넌트 관리 접근법](https://velog.io/@teo/folder-structure#도메인-컴포넌트를-관리하기-위한-접근법---로직과-화면의-분리)  
  - [tistory - 폴더 구조 가이드](https://xionwcfm.tistory.com/462)

### 파일 및 디렉토리 이름 규칙
- **파일 이름:** `kebab-case`
- **컴포넌트 파일:** `PascalCase`
- **훅/유틸 함수:** `camelCase`
- **디렉토리:** `camelCase`

- **css 변수명:** `snake_case`

## ✅ Lint / Prettier
- ESLint + Prettier 설정을 프로젝트 전역에서 공유
- 설정 파일은 .eslintrc, .prettierrc로 명시
- 참고자료: Whale's Dev Note - 컨벤션 정리

