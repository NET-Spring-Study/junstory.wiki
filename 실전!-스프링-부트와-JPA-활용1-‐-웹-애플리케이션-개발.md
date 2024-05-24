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

# Section 2. 도메인 분석 설계
> 요구사항
- 회원 등록/조회
- 상품 등록/수정/조회
- 주문 주문/조회/취소
- 기타
    - 상품 재고 관리
    - 상품 종류 : 도서, 음반, 영화
    - 상품은 카테고리로 구분 가능
    - 상품 주문시 배송 정보 입력 가능

## 2.2 도메인 모델과 테이블 설계


![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/c30b5100-0a00-4ef8-a55d-69d6a1cb230d)

N 대 N 관계는 사용하지 않아야 함. 거의 사용하지 않음. 쥬문 상품이라는 엔티티를 추가해서 N:1관계로 풀어야 함.
회원과 주문의 경우에 1:N의 관점보다는 주문을 위해 회원이 필요하다고 보는게 맞음. + 양방향 연관 관계는 쓰지 않는 것이 좋음.

아래DB설계를 보면 중간 테이블을 통해 1대다로 바꿔준 모습

![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/740a7411-21d1-4663-87e5-6b8945236c5e)


> 연관관계 분석

회원과 주문 : 1:N의 양방향 관계에서는 외래 키가 있는 '주문'을 연관관계의 주인으로 정하는 것이 좋다.

주문 상품과 주문 :  1:N 단방향 관계. 외래 키가 있는 주문 상품이 연관관계의 주인.

주문상품과 상품: 1:N 단방향 관계. 주문 상품이 연관관계의 주인.

주문과 배송: 1:1 양방향 관계다. 외래 키와 매핑.

카테고리와 상품: @ManyToMany 를 사용해서 매핑한다.(실무에서 @ManyToMany는 사용하지 말자. 다대다 관계를 예제로 보여주기 위해 추가했을 뿐)

## 2.3 엔티티 클래스 개발1
Getter와 Setter를 기본적으로 열고 진행하지만 
실제 실무에서는 Getter는 열고 Setter는 꼭 필요한 경우에만 사용하기.

> Member

- @Embedded , @Embeddable은 하나만 써도 되지만 보통 둘 다 써줌.
- Order에서는 Order를 기준으로 @ManyToOne , Member에서는 Member를 기준으로 @OneToMany
- FK는 누가 업데이트 하지? FK를 갖고 있는 테이블.

> Item

- `@Inheritance(strategy = InheritanceType.SINGLE_TABLE)`JOIN가장 정교화된 스타일 / SINGLE_TABLE한테이블에 모두 / table per class 클래스마다 테이블
- @Enumerated(EnumType.ORDINAL)타입에 주의. ORDINAL은 숫자로 들어감. 다른 상태가 생기면 망함.
- 따라서 String사용!
- Order와 Item의 경우 1:1관계. 누가 주인이 될까? 액세스를 많이 하는 곳.

## 2.4 엔티티 클래스 개발2

> DB
- @JoinTable(name = "category_item")를 통해 N:N 관계를 연결
- 데이터를 바로 등록하는게 아닌 추가 처리 과정이 있으므로 실제로 사용하지는 않음.

자신의 경우도 다른 엔티티와 하는 것 처럼 작성.
```
    @ManyToOne
    @JoinColumn(name = "parent_id")
    private Category parent;

    @OneToMany(mappedBy = "parent")
    private List<Category> child = new ArrayList<>();
```
*mapped 되는 것은 연결되는 타입의 변수명.. 헷갈리지 말기

*외래키를 꼭 해야하나?
중요한 데이터라면 고려할만함. 실시간 트래픽이 중요하다면 인덱스만 잘 잡아주면 됨.

*Getter와 Setter
실무에서 데이터 조회할 일은 많고 단순히 조회는 값 변경에 영향을 주지 않으므로
Getter는 열어둬도 상관이 없다. 그러나 Setter의 경우 언제 호출하는지 추적하기 어려워지므로 변경이 명확하도록 비즈니스 메서드를 두는 것이 좋다.

## 2.5 엔티티 설계시 주의점
- Setter를 사용하지 말자
- 모든 연관관계는 지연로딩(Lazy)!
    - XToOne관계는 기본이 즉시로딩(EAGER)이므로 변경 필요함.
    - 즉시 로딩은 언제 어떤 SQL이 실행되는지/문제인지 추적이 어렵다. (JPQL 실행시 N+1문제)
    - 연관 엔티티도 조회하고 싶다면 fetch join/ 엔티티 그래프 사용
- 컬렉션은 필드에서 초기화 하기
    - null문제에서 안전
    - 하이버네이트는 엔티티를 영속화할 때 내장 컬렉션으로 변경함. 컬렉션은 처음 생성한 그대로 사용하기
- 테이블, 컬럼명 생성 전략
    - 스프링 부트 신규 설정(SpringPhysicalNamingStrategy)
    - 1.   카멜 케이스 언더스코어(memberPoint    member_point)
    - 2.   .(점)    _(언더스코어)
    - 3.   대문자 소문자

*연관관계 편의 메서드
- 하나를 호출하면 알아서 다른하나도 set이 되도록하여 실수가 없도록 도와주는 메서드

# Section 3. 애플리케이션 구현 준비
> 구현 요구사항
- 회원 등록/조회
- 상풍 등록/수정/조회
- 주문 주문/조회/취소

*로그인/권한 관리 X
*파라미터 검증 예외처리 단순화
*상품은 도서만
*카테고리/배송정보  X
핵심 비즈니스 메서드 구현에 초점.

>애플리케이션 아키텍처

계층형 구조 사용
- controller, web: 웹 계층
- service: 비즈니스 로직, 트랜잭션 처리
- repository: JPA를 직접 사용하는 계층, 엔티티 매니저 사용 
- domain: 엔티티가 모여 있는 계층, 모든 계층에서 사용
*컨트롤러는 리포지토리에 접근 가능(유연하게)

![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/adef374a-704e-4bfe-9fce-11e23b854dbb)

# Section 4. 회원 도메인 개발
## 4.1 회원 리포지토리 개발
@PersistenceContext : 스프링이생성한 엔티티매니저 주입받음.
순수JPA라면 직접 꺼내고 해야하지만 스프링이 해결!
## 4.2 회원 서비스 개발
## 4.3 회원 기능 테스트