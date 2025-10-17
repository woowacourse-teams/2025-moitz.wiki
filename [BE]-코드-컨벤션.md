## 패키지 구조

- 최상단 패키지는 계층 구조를 기준으로 한다.
    - infrastructure (persistence, client)
    - application (service, dto)
    - domain (model, repository)
    - ui (controller)
    - common (config, interceptor, exception handler)

## 코드 스타일 컨벤션

- 코드 컨벤션은 기본적으로 [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)를 따른다.
- import 순서
    - static → 일반 import 순을 따른다.

    ![image](https://github.com/user-attachments/assets/1fe44e28-174f-4171-a831-2c43e65bec33)
- 와일드카드(*) import
    - import 시 와일드카드를 허용하지 않는다.
    - import 카운트는 999로 설정한다.

    ![image](https://github.com/user-attachments/assets/6674d2a9-a751-4b83-b41d-b84bec25927e)
- 클래스 시작과 끝은 개행한다.
    ```java
    class Hello {

        private String name;
		
    }
    ```

- 클래스 필드 선언 방식
    - static(상수) → 인스턴스 필드(상태)
    - 상수와 상태 간 1칸 개행한다.
    - static끼리 , 인스턴스 필드 끼리 개행을 기준으로 그룹 짓는다.
    ```java
    class Hello {

        private static final int THRESHOLD = 10;
        private static final int AGE = 10;

        private final String name1 = "Siso";
        private final String name2 = "ina";
		
    }
    ```

- 아래와 같은 변수에 final 키워드를 붙인다:
    - 매개변수
    - 지역변수 (단, 재할당하는 변수는 제외)
    - 단, 인터페이스의 메서드 시그니처에는 final을 제외한다.

- 파라미터 길이가 길어지면 개행한다.
    1. 매개변수의 개수가 4개 이상이거나,
    2. 2개 이상 3개 이하이고 해당 라인의 글자수가 공백 포함 120자 이상일 경우 아래와 같은 형태로 개행한다.
    ```java
    public void main(
        final int bigNumberA,
        final int bigNumberB,
        final int bigNumberC,
        final int bigNumberD
    ) {

    }
    ```

- 클래스 메서드 순서
    1. 생성자
    2-1. public 메서드 (외부에서 호출되는 순서 또는 로직, 의미 상 자연스러운 순서)
    2-2. private 메서드 (public에서 호출되는 순서)
    3-1. public 메서드 (외부에서 호출되는 순서 또는 로직, 의미 상 자연스러운 순서)
    3-2. private 메서드 (public에서 호출되는 순서)
    ...
    4. Getter
    5. equals & hashCode
    ```java
    class Hello {

        private final String name;

        public Hello(final String name) {
            this.name = name;
        }

        public int calculate() {
            return sum(5, 3) + divide(3, 3);
        }

        private int sum(final int a, final int b) {
            return a + b;
        }

        private int divide(final int a, final int b) {
            return a / b;
        }

        public int calculate2() {
            return sum(5, 3) + minus(3, 2);
        }

        private int minus(final int a, final int b) {
            return a - b;
        }

        public String getName(){
            return name;
        }

        @Override
        public boolean equals() {
            //...
        }

        @Override
        public int hashCode() {
            //...
        }

    }
    ```

- 테스트 규칙
    - Given, When, Then 패턴을 적용하며, 각 구간 시작 전 주석으로 표시한다.
    - 테스트 명은 단순하게 이해할 수 있는 영어로 간단하게 작성하며, `@DisplayName` 으로 자세한 설명을 한글 문장으로 작성한다.
    ```java
    @Test
    @DisplayName("문장~이다.")
    void something1() {
        // Given
	
        // When
	
        // Then
    }

    @Test
    @DisplayName("문장-이다.")
    void something2() {
        // Given
	
        // When & Then
    }
    ```