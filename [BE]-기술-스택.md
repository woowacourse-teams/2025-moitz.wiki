## 🛠️ 언어
- Java
- JDK 21 (Amazon Corretto 21.0.7)

### 결정 사유
- 짧은 시간 내에 서비스를 만들어내야 하는 상황이므로, 팀원 모두에게 익숙한 언어를 사용해 원활하게 협업하기 위함
- 다양한 공식 문서, 한글 자료 등 레퍼런스 참고 가능
- LTS 17 VS 21 중 최근 Spring Boot 버전에서 권장하는 추천 버전 선택
- Amazon에서 제공하는 보안, 최적화가 반영된 최신 버전(21.0.7)을 사용 (2025년 7월 9일 기준)
- Amazon Corretto는 AWS 기반 서비스에서 많이 사용하며, 2023년 기준 (21 버전이 출시된) 가장 많은 사용자들이 선택한 JDK 벤더
- 프로젝트의 목적을 웹서비스 구현 사이클 경험으로 설정했기 때문에, 목적에 온전히 집중하기 위해 다른 요소들은 익숙하고 잘 다룰 수 있는 것을 선택해야 한다고 판단

## 🛠️ 프레임워크
- Spring Boot 3.5.3

### 결정 사유
- Servlet 및 기타 빈 설정을 자동화해주기 때문에 개발 사이클을 빠르게 가져갈 수 있음
- 공식 사이트에서 강조하는 4.x 버전대 이전 마지막 3.x 버전대이며, 공식적으로 가장 길게 지원 예정인 버전
- 프로젝트를 처음부터 직접 설정하고 개발을 시작하는 입장이기에 버그 픽스, 안정성을 보수한 가장 최신 버전을 사용하기로 함
- 주요 라이브러리 최신 버전과 호환됨

|라이브러리 | 3.5 호환 여부 | 비고|
| -- | -- | -- |
|Spring Security 6.x | ✅ | 기본 내장|
|Spring Data JPA 3.x | ✅ | Jakarta 기반 완전 전환|
|Jackson 2.16+ | ✅ | JSON 처리 기본 지원|
|Hibernate 6+ | ✅ | jakarta.persistence.* 기반|
|springdoc-openapi 2.x | ✅ | @OpenAPIDefinition, @Schema 등 최신 지원|
|Lombok | ✅ | 1.18.30 이상이면 문제 없음|
|QueryDSL 5.x | ✅ | jakarta.* 대응 가능 (apt 설정 필요)|

## 🛠️ 라이브러리
- Lombok

### 결정 사유
- 생산성 및 가독성 향상을 위함

## 🛠️ 빌드툴
- Gradle

### 결정 사유
- 일반적인 상황에서 Maven, Ant와 비교하여 빌드 속도 우위
- Spring 팀에서의 Gradle 선호도 (신뢰성 있는 자료의 양 차이)
- 세팅 파일의 문법 가독성 (Groovy 기반)
- 최근 Maven에서 Gradle로 사용률이 많이 넘어온 추세이므로 실제 참고 레퍼런스 양의 차이
- 팀원 모두가 경험해 본 빌드 도구이므로 문제 발생 시 대처에 유리

## 🛠️ 로깅
- Logback

### 결정 사유
- Spring Boot에 기본으로 탑재된 로깅 프레임워크로, 의존성 관리 측면에서 편리
- 로그 파일을 크기별, 날짜별로 자동으로 분리하여 저장하는 기능 지원

## 🛠️ 모니터링
- Spring Actuator
- Amazon CloudWatch

### 결정 사유
- Amazon CloudWatch는 AWS 서비스 중 하나로, Amazon EC2 인스턴스에 대한 지표를 기본적으로 제공
- Amazon SDK를 통해 Spring Actuator가 수집하는 지표를 간편하게 Amazon CloudWatch로 전송 가능
- Spring Actuator는 애플리케이션의 health check용 API 엔드포인트를 기본으로 제공
- 러닝커브가 낮고 설치만으로 각종 메트릭을 하나의 엔드포인트를 통해 제공하여, 빠른 모니터링 구축 가능