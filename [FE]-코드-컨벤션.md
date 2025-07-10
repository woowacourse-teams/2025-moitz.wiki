# 📏 코드 컨벤션
### ✅ import 순서
```ts
// 순서
외부 라이브러리
→ 컴포넌트
→ 훅
→ 유틸
→ 타입
→ 스타일
```

- 각 그룹은 줄로 구분, 그룹 내에서는 사용 순서대로 정렬

### ✅ export 규칙
- 컴포넌트: export default
- 기타 함수/유틸: export const

### ✅ 함수 선언 방식
- 컴포넌트: function ComponentName() {}
- 일반 함수: const doSomething = () => {}

### ✅ type vs interface
- type: API 응답, 서버 데이터 관련
- interface: 컴포넌트 props, UI 구조 등

### ✅ 네이밍 컨벤션

| 항목             | 방식                         |
|------------------|------------------------------|
| 변수, 함수       | `camelCase`                  |
| 컴포넌트         | `PascalCase`                 |
| CSS 클래스명     | `kebab-case` 또는 BEM 방식   |
| 파일 이름        | `kebab-case`                 |
| 디렉토리 이름    | `kebab-case`                 |

### ✅ 들여쓰기 & 공백
- 들여쓰기: 2 spaces
- 세미콜론: 사용
- 줄 바꿈 기준: Max line length 100자 (권장)

### ✅ 주석 스타일
```
// 함수 설명
/**
 * 사용자 정보를 받아와서 반환합니다.
 */

// TODO: 개선 필요
// FIXME: 버그 있음
```
