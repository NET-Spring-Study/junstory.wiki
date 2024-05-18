# Section 1. 프로젝트 환경설정
`start.spring.io` 에서 프로젝트 생성

>의존성
- Spring Web
- Thymeleaf
- Spring Data JPA
- H2 Database (개발할 때, 간단하게 웹 어플리케이션 실행할 때 좋음.)
- Lombok

## 라이브러리 살펴보기
CMD에서 `gradlew dependencies` 의존관계 확인.
spring-boot-starter-xxx들을 보면 logging(slf4j)도 있고, JPA에는 jdbc도 들어있는 것도 확인할 수 있음. 코어도 마찬가지.

핵심 라이브러리는
- 스프링 MVC
- 스프링 ORM
- JPA, 하이버네이트
- 스프링 데이터 JPA (스프링과 JPA에 대한 이해 필요,,)

## view 환경 설정
Thymeleaf

- 마크업을 깨지 않고 그대로 사용. 웹에서 열어도 열림.
- return으로 template이름 넣으면 알아서 매핑.

## JPA와 DB설정, 동작확인
쿼리 파라미터 확인하기 => `org.hibernate.type: trace`
더 자세히 보려면 `implementation 'com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.5.6'` 라이브러리 추가

