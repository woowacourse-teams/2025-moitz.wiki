# 목표

> 우리 팀의 근거 있는 TypeScript 컨벤션 정하기
> React 프로젝트에서 TypeScript와 관련해 고려해 보아야 할 부분 짚고 넘어가기
> 집단지성 활용하기

# 📍 모잇지(Moitz)팀의 생각

## 우리 팀/서비스의 TS 활용 경험

### TypeScript는 우리 팀에 도움이 되고 있나요? 어떤 측면에서 도움이 되고, 혹은 어떤 측면에서는 어려움이나 불편을 겪고 있나요?

- 함수나 컴포넌트에 인자를 전달할 때, TypeScript를 통해 어떤 인자가 어떤 타입으로 넘어오는지 사전에 확인할 수 있다.
- return 의 경우에도, 타입이 정의되어 있어서 구조를 파악하기 쉽고, 실수를 방지 할 수 있다.
- API 응답에 대해 데이터 타입을 지정해 둠으로써, 응답 데이터의 구조의 타입 오류를 방지할 수 있다.

### 우리 팀에서 TypeScript를 사용할 때 중요하게 생각하는 부분은?

- 사용처에 맞게 type, interface 를 분리하여 사용한다.
- 타입을 명확히 명시한다. (`any` x)

## Component

### 선언 방식

1. 모든 컴포넌트는 함수형 컴포넌트로 선언합니다.
2. 컴포넌트 이름은 PascalCase를 사용합니다.
3. 스타일 파일은 별도로 분리하여 관리하며, 소문자와 `.styled.ts` 확장자를 사용합니다.
4. 컴포넌트는 `default export`를 사용합니다.

```tsx
import * as componentName from './componentName.styled';

function ComponentName({ prop1, prop2 }: ComponentNameProps) {
  return (
    // JSX
  );
}

export default ComponentName;
```

### Props

1. Props는 인터페이스로 정의하며, 컴포넌트 이름 + `Props` 형식으로 명명합니다.
2. Props 인터페이스는 컴포넌트 파일 내에서 정의합니다.
3. Props는 구조 분해 할당으로 받습니다.

```tsx
interface ButtonProps {
  text: string;
  onClick?: () => void;
  disabled?: boolean;
}

function Button({ text, onClick, disabled = false }: ButtonProps) {
  return (
    // JSX
  );
}
```

### Component with Children / Component without Children

1. Children이 있는 컴포넌트
   - Props 인터페이스에 `children: ReactNode` 타입을 명시합니다.
   - children prop은 항상 Props 인터페이스의 마지막 속성으로 선언합니다.

2. Children이 없는 컴포넌트
   - 단일 책임을 가진 독립적인 컴포넌트입니다.
   - Badge, Input 등 특정 UI 요소를 표현하는 컴포넌트가 해당됩니다.

### Event

1. 이벤트 핸들러 Props는 `on` 접두사를 사용합니다.
2. 이벤트 핸들러 함수는 `handle` 접두사를 사용합니다.
3. 타입스크립트의 이벤트 타입을 명시적으로 사용합니다.

```tsx
interface ButtonProps {
  onClick: (event: React.MouseEvent<HTMLButtonElement>) => void;
  onHover: (event: React.MouseEvent<HTMLButtonElement>) => void;
}

function Button({ onClick, onHover }: ButtonProps) {
  const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
    onClick(event);
  };

  return (
    <button onClick={handleClick} onMouseOver={onHover}>
      // content
    </button>
  );
}
```

## Hooks

### 기본 훅

1. 커스텀 훅 선언
   - 훅 이름은 `use` 접두사를 사용합니다.
   - 훅 함수는 `function` 키워드로 선언합니다.
   - 반환 타입은 `type`으로 정의하며, 훅 이름 + `Return` 형식으로 명명합니다.

```tsx
type UseCounterReturn = {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
};

export function useCounter(initialValue = 0): UseCounterReturn {
  // 훅 구현
}
```

2. 상태 관리
   - 상태의 타입은 명시적으로 제네릭을 사용하여 정의합니다.
   - 상태 업데이트 함수는 명확한 의도를 가진 이름으로 정의합니다.
   - 복잡한 상태 업데이트 로직은 별도의 함수로 분리합니다.

```tsx
type User = {
  id: number;
  name: string;
  email: string;
};

const [user, setUser] = useState<User | null>(null);
const [isLoading, setIsLoading] = useState<boolean>(false);

// 상태 업데이트 함수 예시
const updateUserName = (newName: string) => {
  setUser((prev) => (prev ? { ...prev, name: newName } : null));
};
```

## 모듈

### type 관리 방식

1. 네이밍 컨벤션

- 도메인의 내용을 담아서 작성한다. `ex) 플레이어 → Player`
- 컴포넌트의 타입은 `interface`로 작성하고, 그 외 모든 타입은 `type`으로 선언한다.

2. 디렉터리 구조

- 전역으로 사용되는 타입(`.d.ts`)은 `src > types`에 작성한다.
- 각 도메인에 사용되는 타입은 `entities > 해당 도메인 > types` 디렉터리에 작성한다.

### type import/export

1. import

- 타입 import는 `import type`을 사용하여 일반 import와 구분한다.

```ts
import type { Button } from './types';
import { Button } from './components';
```

2. export

- `Type`과 `Util`은 named export(`export`)를 사용한다.

```ts
// Type
export type User = { ... }

// Util
export const formatDate = (date: Date) => { ... }
```

## 빌드 설정

- 트랜스파일러: tsc (TypeScript 컴파일러)
- 번들러: Webpack 5 → .ts / .tsx 파일을 ts-loader로 처리하여 번들링

### loader

- `ts-loader`를 사용하여 TypeScript 파일을 Webpack에서 처리
- SVG 파일은 `@svgr/webpack`을 사용하여 React 컴포넌트로 변환한다.
- CSS 모듈의 타입 추론을 위해 `typed-css-modules-loader`를 사용한다.

```js
module: {
  rules: [
    {
      test: /\.tsx?$/,
      use: 'ts-loader',
      exclude: /node_modules/,
    },
    {
      test: /\.svg$/,
      use: ['@svgr/webpack'],
    },
  ],
}
```

### tsconfig

#### 기본 설정

- `target: "ES6"` → ES6 문법으로 트랜스파일
- `module: "ESNext"` → 최신 ES 모듈 사용
- `moduleResolution: "Node"` → Node.js 방식 모듈 해석
- `jsx: "react-jsx"` → React 17+ JSX 자동 변환
- `jsxImportSource: "@emotion/react"` → Emotion의 `css` prop 사용 지원

#### 편의 설정

- `esModuleInterop: true` → CommonJS 모듈 default import 지원
- `allowSyntheticDefaultImports: true` → 타입 없이도 default import 허용
- `resolveJsonModule: true` → `.json` 파일 import 가능
- `skipLibCheck: true` → 외부 라이브러리 타입 검사 생략 (속도 ↑)

#### 경로 설정

- `baseUrl: "."` → 프로젝트 루트 기준
- `paths`  
  → `@app/*`, `@pages/*`, `@shared/*` 등 **FSD 기반 alias 설정**

#### 타입 경로

- `typeRoots: ["./node_modules/@types", "./src/types"]`  
  → 커스텀 타입 정의 관리

#### 포함 파일

- `include: ["src", "main.tsx"]`  
  → 테스트/설정 파일 제외, 실제 앱 코드만 컴파일

```ts
{
  "compilerOptions": {
    "target": "ES6",
    "module": "ESNext",
    "moduleResolution": "Node",
    "jsx": "react-jsx",
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "resolveJsonModule": true,
    "jsxImportSource": "@emotion/react",
    "skipLibCheck": true,
    "typeRoots": [
      "./node_modules/@types",
      "./src/types"
    ],
    "baseUrl": ".",
    "paths": {
      "@app/*": [
        "src/app/*"
      ],
      "@pages/*": [
        "src/pages/*"
      ],
      "@widgets/*": [
        "src/widgets/*"
      ],
      "@features/*": [
        "src/features/*"
      ],
      "@shared/*": [
        "src/shared/*"
      ],
      "@shared/components/*": [
        "src/shared/components/*"
      ],
      "@shared/styles/*": [
        "src/shared/styles/*"
      ],
      "@shared/types/*": [
        "src/shared/types/*"
      ],
      "@icons/*": [
        "assets/icon/*"
      ]
    }
  },
  "include": [
    "src",
    "main.tsx",
 ]
}
```

# 🧙‍♂️ 공유하고 싶은 내용

- 프로젝트 초기부터 TypeScript 설정을 꼼꼼히 잡아두어서 이후 기능 추가나 리팩토링 시 타입의 도움을 많이 받고 있음~
