<h1>📏 코드 컨벤션</h1>
<hr>
<h2>1️⃣ import 순서</h2>
<pre><code>// 순서

- **1순위:** 외부 라이브러리
- **2순위:** FSD: app
- **3순위:** FSD: pages
- **4순위:** FSD: widgets
- **5순위:** FSD: features
- **6순위:** FSD: shared/types를 제외한 폴더
- **7순위:** FSD: shared/types
- **8순위:** css

</code></pre>
<ul>
<li>각 그룹은 줄로 구분, 그룹 내에서는 사용 순서대로 정렬</li>
</ul>
<h2>2️⃣ export 규칙</h2>
<ul>
<li>컴포넌트: export default</li>
<li>기타 함수/유틸: export const</li>
</ul>
<h2>3️⃣ 함수 선언 방식</h2>
<ul>
<li>컴포넌트: function ComponentName() {}</li>
<li>일반 함수: const doSomething = () =&gt; {}</li>
</ul>
<h2>4️⃣ type vs interface</h2>
<ul>
<li>type: API 응답, 서버 데이터 관련</li>
<li>interface: 컴포넌트 props, UI 구조 등</li>
</ul>
<h2>5️⃣ 네이밍 컨벤션</h2>

항목 | 방식
-- | --
변수, 함수 | camelCase
컴포넌트 | PascalCase
CSS 클래스명 | snake_case
파일 이름 | camelCase
디렉토리 이름 | camelCase
상수 이름 | UPPER_SNAKE_CASE


<h2>6️⃣ 들여쓰기 &amp; 공백</h2>
<ul>
<li>들여쓰기: 2 spaces</li>
<li>세미콜론: 사용</li>
<li>줄 바꿈 기준: Max line length 80자</li>
</ul>
<h2>7️⃣ 주석 스타일</h2>
<pre><code>// 함수 설명
/**
  사용자 정보를 받아와서 반환합니다.
**/

// TODO: 개선 필요
// FIXME: 버그 있음

</code></pre>
<!-- notionvc: 4ee4db5d-5a79-4b59-9812-76ca02bd2e7d -->