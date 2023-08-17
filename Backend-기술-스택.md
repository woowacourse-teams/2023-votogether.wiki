## 기술 스택
### Backend
- Java 17
- Spring Boot 3.1.1
- Swagger
- Lombok
- Spring Data JPA
- H2 Database
- MySQL
- JWT
- RestAssuredMockMvc
### Infra
- Github Action
- Jenkins
- Docker
- Nginx
--- 
## 📄 Java 17 & Spring 3.1.1
스프링 부트 3.x 버전부터는 Java17을 기반으로 작성된 프레임워크입니다. Java 17은 record, instanceOf, multiline 문자열 등 새로운 기능이 포함된 최신 LTS 버전이기 때문에 해당 기능들을 기본으로 가져갈 수 있다는 장점이 존재합니다.

### Spring AOT

`Spring AOT(Ahead Of Time)` 엔진은 빌드 시 Spring 애플리케이션을 분석하고 최적화하는 도구이다. AOT 엔진은 `GraalVM`이 필요로 하는 설정을 생성해주는데, 해당 설정을 통해 자바 프로젝트이지만 네이티브 바이너리로 만들어 실행 시간과 메모리 사용량을 획기적으로 줄여줍니다.

요약하자면 기존 JVM 방식에서는 프로그램이 올라갈 때 바이트 코드를 컴파일하지만, AOT는 바이트코드를 분석하고 최적화해서 실행하기에 빠르고 메모리 효율적인 코드를 생성합니다.

따라서 성능 향상을 경험할 수 있다고 판단하였습니다.

### 지원 기간

<img width="991" alt="스크린샷 2023-08-11 오후 2 09 20" src="https://github.com/woowacourse-teams/2023-votogether/assets/78212016/c94637c3-372a-4c19-80ed-db5016a48596">

우선 프로젝트를 진행할 시점에 `3.1.x` 버전이 출시된 상태였습니다. 비교 대상이었던 `2.7.x` 버전과 비교하였을 때 지원 기간이 상대적으로 길어서 장기적으로 오래 사용하기 위해 선택하였습니다.

### 프로젝트 생성

<img width="743" alt="스크린샷 2023-08-11 오후 2 06 09" src="https://github.com/woowacourse-teams/2023-votogether/assets/78212016/be626846-b0a9-482d-a298-792d572a5f80">

위의 사진에서는 확인할 수 없지만, 프로젝트를 시작할 시점에서는 [Spring Initializr](https://start.spring.io/) 사이트에서 가장 최근의 `3.x` 버전이 `3.1.1` 버전이었습니다. 따라서 `3.1.1` 버전으로 프로젝트를 생성하였습니다.

### 참고

- https://start.spring.io/
- https://spring.io/projects/spring-boot#support
- https://post.dooray.io/we-dooray/tech-insight-ko/back-end/4173/
- https://revf.tistory.com/260
- https://velog.io/@jmjmjmz732002/Springboot-Spring-Boot-3.0-%EB%B2%84%EC%A0%84-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B8%B0

---
## 📄 Swagger

`Swagger`는 API를 문서화하고 테스트할 수 있는 오픈 소스 프레임워크입니다. 테스트를 기반으로 문서화를 진행하는 `Spring REST Docs`와 달리 어노테이션을 통해 간편하게 API 문서를 자동으로 만들 수 있습니다. 또한 자체적으로 사용자 친화적인 UI도 제공해 주고 있으므로 문서를 쉽게 읽고 테스트할 수 있습니다.

문서화에 사용되는 어노테이션이 프로덕션 코드에 존재하기에 가독성을 떨어뜨린다는 단점도 존재합니다. API 스펙이 변했을 때 어노테이션 메타 데이터를 적절하게 바꿔주지 않으면 잘못된 정보를 전달할 수 있습니다.

저희 팀에서 Spring REST Docs와 비교하여 Swagger를 선택한 이유는 다음과 같습니다.

### 1. 개발 속도

스프린트마다 빠르게 개발을 진행해야만 하는 상황이었기 때문에 복잡한 설정과 학습 난도가 있는 Spring REST Docs보다는 간편하게 API 문서화가 가능한 Swagger를 사용하기로 하였습니다.

### 2. 사용자 친화적인 UI

Swagger는 Spring REST Docs와 달리 사용자 친화적인 UI를 제공하기에 문서화에 있어 큰 장점으로 다가왔습니다.

### 3. 단점 보완

컨트롤러에 붙어 있는 어노테이션은 컨트롤러 인터페이스를 생성해서 해당 위치로 옮길 수 있습니다. 이를 통해 실제 로직이 담겨있는 코드의 가독성을 높일 수 있도록 개선할 수 있습니다.

현재는 위와 같은 장점으로 인해 Swagger를 선택하였지만, 추후 Swagger의 단점을 직접 경험하게 되었을 때 Spring REST Docs로 기술을 바꿔보는 과정도 직접 경험해보고자 합니다.

---