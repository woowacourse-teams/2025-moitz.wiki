# 🍊 플랫폼, 환경 정의 및 이유

## 1️⃣ 플랫폼 : 모바일 우선 정책

- 모바일 뷰 중심 웹으로 최소와 최대의 모바일을 고려해서 반응형으로 구현 에정
- 별도 앱 다운로드 없이 모바일 브라우저에서 접근 가능

## 2️⃣ 개발 환경

- Node.js v18+
- 패키지 매니저: npm
- 프레임워크: React v19
- 번들러: Webpack
- 프로젝트 구조: FSD (Feature-Sliced Design)

## 👀 파일 및 폴더 구조

### 1️⃣ 목적

- 프로젝트 구조의 일관성을 유지해 전반적인 유지보수성과 가독성을 향상시킨다.

### 2️⃣ 폴더 구조 기준

- **FSD (Feature-Sliced Design)** 구조 도입
    - **장점**
        - 합의된 기준점이 명확하다면 각 팀원이 테스크를 나눠서 작업할 때 유리할 것으로 예상
        - Bottom-up 방식으로 기능 구현이 수월할 것으로 예상
- 기능 단위 또는 도메인 단위로 파일 및 폴더를 분리
- 폴더 구조 참고자료
    - [velog - 도메인 컴포넌트 관리 접근법](https://velog.io/@teo/folder-structure#%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EB%A5%BC-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%9C-%EC%A0%91%EA%B7%BC%EB%B2%95---%EB%A1%9C%EC%A7%81%EA%B3%BC-%ED%99%94%EB%A9%B4%EC%9D%98-%EB%B6%84%EB%A6%AC)
    - [tistory - 폴더 구조 가이드](https://xionwcfm.tistory.com/462)

### 3️⃣ 예상 폴더 구조

- app
    - 앱 전체의 설정
    - ex) style 설정, provider 설정
- pages
    - 각 페이지
- widgets
    - 엔티티와 기능을 의미 있는 블록으로 결합하는 레이어
- features
    - `커스텀 훅`
    - 사용자 상호작용을 수행하는 레이어
- entities
    - `API 호출`
    - 우리의 도메인이 들어갈 레이어
- shared
    - 공통 유틸리티와 같은 코드들
    

```
## 📌 각 디렉터리 설명

- **app/**: 앱 진입점, 글로벌 설정 (예: 라우터, 테마, 프로바이더 등)
- **shared/**: 전역 재사용 가능한 코드 모음 (유틸, 공통 UI 등)
- **entities/**: 시스템 핵심 모델 단위 (엔터티 단위로 상태, UI, 유틸 분리)
- **features/**: 사용자 액션 중심의 작은 단위 기능
- **widgets/**: UI 조합 단위 (features + entities)
- **pages/**: 라우팅 대상이 되는 실제 페이지

## 🗂️ 기본 구조
src/
├── app/ # 앱 설정, 라우팅, 전역 상태 등
├── shared/ # 공통 컴포넌트, 유틸, 타입 등 (전역 재사용 가능)
│ ├── ui/ # 재사용 가능한 UI 컴포넌트
│ ├── lib/ # 유틸 함수들
│ ├── model/ # 공통 타입/상태
│ └── config/ # 공통 설정
├── entities/ # 핵심 도메인 엔터티 (ex: User, Product 등)
│ └── user/
│ ├── model/ # 상태, 타입 정의
│ ├── ui/ # 해당 엔터티 UI
│ └── lib/ # 로직 유틸
├── features/ # 기능 단위 (작은 단위의 유저 행동 단위)
│ └── login/
│ ├── model/ # 상태, 폼
│ ├── ui/ # 로그인 UI
│ └── lib/ # 인증 유틸
├── pages/ # 라우트 단위 페이지
│ └── login/
│ └── index.tsx
└── widgets/ # 중간 규모 UI 조각 (여러 엔터티/기능 조합)
└── header/
├── ui/
└── model/

```

## 🦭 Lint / Prettier

- ESLint + Prettier 설정을 프로젝트 전역에서 공유
- 설정 파일은 .eslintrc, .prettierrc로 명시
- 참고자료: Whale's Dev Note - 컨벤션 정리