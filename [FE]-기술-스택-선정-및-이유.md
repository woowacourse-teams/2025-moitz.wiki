# 🛠️ 기술 스택 선정 및 이유 (ex. 스타일링 및 상태 관리)

## 🎨 스타일링 방식

- **선택한 라이브러리:** `@emotion/react`  
- `@emotion/react`와 `@emotion/styled`를 비교한 결과, 다음과 같은 이유로 `@emotion/react`를 채택함:

### 🔍 비교

| 항목                 | `@emotion/react`                      | `@emotion/styled`                     |
|----------------------|----------------------------------------|----------------------------------------|
| 스타일 정의 방식     | `css` 함수 기반, 태그 없이 인라인 느낌 | `styled` 함수 기반, 컴포넌트 기반 스타일 |
| 유연성               | **더 유연** (조건부 스타일, 조합 용이) | 컴포넌트 단위로 캡슐화에 유리             |
| JS 내 스타일 제어    | **높음** (논리적 분기, 동적 props 처리) | 비교적 제한적                          |
| 학습 곡선            | 비교적 쉬움                           | React styled-components 경험이 있으면 쉬움 |

### ✅ 도입 이유
- **조건부 렌더링 및 동적 스타일링**이 많고, 유틸 함수화가 필요한 케이스에 적합
- 복잡한 UI 컴포넌트에 유연하게 대응 가능
- `styled` 방식도 병행 사용 가능하여 필요 시 확장성 확보

```ts
/** @jsxImportSource @emotion/react */
import { css } from '@emotion/react';

const boxStyle = css`
  padding: 16px;
  background-color: lightgray;
`;
```
- 위와 같은 방식으로 Emotion 스타일을 작성하며, 필요에 따라 styled를 함께 사용할 수 있음
