<h1>🛠️ 기술 스택 선정 및 이유</h1>
<hr>
<h2>🎨 스타일링 방식</h2>
<ul>
<li><strong>선택한 라이브러리:</strong> <code>@emotion/react</code></li>
<li><code>@emotion/react</code>와 <code>@emotion/styled</code>를 비교한 결과, 다음과 같은 이유로 <code>@emotion/react</code>를 채택 함
<ul>
<li>위와 같은 방식으로 Emotion 스타일을 작성하며, 필요에 따라 styled를 함께 사용할 수 있음</li>
</ul>
</li>
</ul>
<h3>1️⃣ 비교</h3>

항목 | @emotion/react | @emotion/styled
-- | -- | --
스타일 정의 방식 | css 함수 기반, 태그 없이 인라인 느낌 | styled 함수 기반, 컴포넌트 기반 스타일
유연성 | 더 유연 (조건부 스타일, 조합 용이) | 컴포넌트 단위로 캡슐화에 유리
JS 내 스타일 제어 | 높음 (논리적 분기, 동적 props 처리) | 비교적 제한적
학습 곡선 | 비교적 쉬움 | React styled-components 경험이 있으면 쉬움


<h3>2️⃣ 도입 이유</h3>
<ul>
<li><strong>조건부 렌더링 및 동적 스타일링</strong>이 많고, 유틸 함수화가 필요한 케이스에 적합</li>
<li>복잡한 UI 컴포넌트에 유연하게 대응 가능</li>
<li><code>styled</code> 방식도 병행 사용 가능하여 필요 시 확장성 확보</li>
</ul>
<pre><code>/** @jsxImportSource @emotion/react */
import { css } from '@emotion/react';

const boxStyle = css`
  padding: 16px;
  background-color: lightgray;
`;
</code></pre>
<!-- notionvc: 33824bb0-b113-4427-bad8-24bb8da5c303 -->