# 🤙 코드 컨벤션

## 1️⃣ import 순서

```tsx
- 1. 외부 라이브러리
- 2. [FSD] app
- 3. [FSD] pages
- 4. [FSD] widgets
- 5. [FSD] features
- 6. [FSD] shared/types를 제외한 폴더
- 7. [FSD] shared/types
- 8. css
```

## 2️⃣ export 규칙

- 컴포넌트: export default
- 기타 함수/유틸: export const

## 3️⃣ 함수 선언 방식

- 컴포넌트: function ComponentName() {}
- 일반 함수: const doSomething = () =&gt; {}

## 4️⃣ type vs interface

- type: API 응답, 서버 데이터 관련
- interface: 컴포넌트 props, UI 구조 등<

## 5️⃣ 네이밍 컨벤션

항목 | 방식
-- | --
변수, 함수 | camelCase
컴포넌트 | PascalCase
CSS 클래스명 | snake_case
파일 이름 | camelCase
디렉토리 이름 | camelCase
상수 이름 | UPPER_SNAKE_CASE


## 6️⃣ 들여쓰기 &amp; 공백

- 들여쓰기: 2 spaces
- 세미콜론: 사용
- 줄 바꿈 기준: Max line length 80자

## 7️⃣ 주석 스타일
```
// 함수 설명
/**
  사용자 정보를 받아와서 반환합니다.
**/

// TODO: 개선 필요
// FIXME: 버그 있음
```