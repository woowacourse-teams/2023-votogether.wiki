## 기술 스택
### Backend
- Spring Boot 3.1.1
- Java 17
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
Spring 3.1.1
Java 17
스프링 부트 3.x 버전부터는 Java17을 기반으로 작성된 프레임워크입니다. Java 17은 record, instanceOf, multiline 문자열 등 새로운 기능이 포함된 최신 LTS 버전이기 때문에 해당 기능들을 기본으로 가져갈 수 있다는 장점이 존재합니다.

Spring AOT
Spring AOT(Ahead Of Time) 엔진은 빌드 시 Spring 애플리케이션을 분석하고 최적화하는 도구이다. AOT 엔진은 GraalVM이 필요로 하는 설정을 생성해주는데, 해당 설정을 통해 자바 프로젝트이지만 네이티브 바이너리로 만들어 실행 시간과 메모리 사용량을 획기적으로 줄여줍니다.

요약하자면 기존 JVM 방식에서는 프로그램이 올라갈 때 바이트 코드를 컴파일하지만, AOT는 바이트코드를 분석하고 최적화해서 실행하기에 빠르고 메모리 효율적인 코드를 생성합니다.

따라서 성능 향상을 경험할 수 있다고 판단하였습니다.

지원 기간
스크린샷 2023-08-11 오후 2 09 20
우선 프로젝트를 진행할 시점에 3.1.x 버전이 출시된 상태였습니다. 비교 대상이었던 2.7.x 버전과 비교하였을 때 지원 기간이 상대적으로 길어서 장기적으로 오래 사용하기 위해 선택하였습니다.

프로젝트 생성
스크린샷 2023-08-11 오후 2 06 09
위의 사진에서는 확인할 수 없지만, 프로젝트를 시작할 시점에서는 [Spring Initializr](https://start.spring.io/) 사이트에서 가장 최근의 3.x 버전이 3.1.1 버전이었습니다. 따라서 3.1.1 버전으로 프로젝트를 생성하였습니다.

참고
https://start.spring.io/
https://spring.io/projects/spring-boot#support
https://post.dooray.io/we-dooray/tech-insight-ko/back-end/4173/
https://revf.tistory.com/260
https://velog.io/@jmjmjmz732002/Springboot-Spring-Boot-3.0-%EB%B2%84%EC%A0%84-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B8%B0