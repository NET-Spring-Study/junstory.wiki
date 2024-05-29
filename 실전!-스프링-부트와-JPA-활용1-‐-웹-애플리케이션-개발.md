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
jap persist로 저장을 하면 영속성 컨텍스트로 멤버 객체를 올림.
그때 id값이 key value. -> id값이 생성되어 있다는 것이 보장됨. (DB에 안들어가더라도..!)

> 중복 회원 검증

List.empty 보다는 개수를 세서 0이상일 때 처리를 해주면 더욱 최적화 될 것이다.

모든 데이터 변경이나 로직은 트랜잭션에서 실행되어야 하므로 @Transactional이 필요.
class에서 쓰면 public 메소드들은 모두 해당.
이때 spring과 javax(jakarta)가 있는데 spring을 쓰는 것이 나음. 쓸 수 있는 옵션이 많음.
*조회의 경우 @Transactional(readOnly = true)을 쓰면 좀 더 최적화. (쓰기라면 사용X 변경이 안됨.)

> 주의

동시에 등록한다면 동일한 이름이 등록될 수 있음.
따라서 DB에서 유니크 값으로 지정하여 한 번 더 막을 수 있도록 해주어야 함.

> @Autowired의 단점

- 변경을 못한다.
- 그래서 setter 인젝션을 사용함. -> 다른 사람이 바꿀 수 있음. (실제로 런타임에 바뀔 일은 없다..) -> 별로 안좋음,,

- 따라서 생성자 인젝션을 사용. 생성하면 이후에 바꿀 수 없음.
- `@Autowired`도 필요X - 생성자가 하나라면 자동 등록.
- `@AllArgsConstructor` 를 통해 생성자도 별도로 선언하지 않음.
- `@RequiredArgsConstructor` 를 통해 final인 arg만 가지고 생성자를 만듦. 현재 추천되는 방법.

MemberRepository에서도 생성자 인젝션 사용 가능.
- Spring JPA도 있다면 `@PersistenceContext`대신 `@Autowired` 가능.
- 결국 이전과 같이 `@RequiredArgsConstructor`로 표현 가능.

## 4.3 회원 기능 테스트
> 요구사항

- 회원가입 성공해함
- 가입시 중복이름 -> 예외 발생

persist만으로는 insert문이 나가지 않는다. commit을 해야 flush를 하면서 넘어감.
'@Transactional` 때문으로 @Rollback(false)`을 사용해서 확인할 수 있음. 혹은 `em`선언 후 `em.flush();`

오류가 나야하는 테스트라면
` @Test(expected = IllegalStateException.class)`로 기대 에러값을 넣을 수 있음.

*문제: 실제 DB로 테스트를 한다.
격리된 환경에서 할 수는 없을까? - 메모리 DB를 쓰자.
- application.yaml을 test/resoruces에 두고 경로를 (jdbc:h2:mem:test)으로 수정하면 된다.
- 사실은 설정이 모두 없어도 기본으로 in-memory로 동작함!

# Section 5. 상품 도메인 개발

//stock +, -
비즈니스 로직 : 엔티티 자체에서 해결할 수 있다면 그 안에 비즈니스 로직이 있는 것이 좋다. (관리 용이)

//item 저장
item은 jpa에 저장하기 전까지는 새로운 객체. 그렇다면 persist로 신규 등록. 아니라면 merge. 

//서비스
사실상 return으로 모든 걸 처리하므로 경우에 따라 controller에서 처리하는 건 어떨까 생각해볼 수 있음.

# ⭐Section 6. 주문 도메인 개발
구현 기능
- 상품 주문
- 주문 내역 조회
- 주문 취소

순서
- 주문 엔티티, 주문상품 엔티티 개발
- 주문 리포지토리 개발
- 주문 서비스 개발
- 주문 검색 기능 개발
- 주문 기능 테스트

## 6.1 주문, 주문상품 엔티티 개발
- 생성 메서드를 통해 추후에 변경이 필요하더라도 Order만 고치면 되도록 함.
- (비즈니스 로직)주문 취소 시 배송 상태를 확인하고 조건 충족시 원복하는 코드를 넣음. -> 원복함수는 OrderItem에서의 비즈니스 로직이 됨.

## 6.2 주문 리포지토리 개발
- EntityManager를 이용하여 save 및 find 하는 정도. findAll 검색은 다음 단계에서 확인.
## 6.3 주문 서비스 개발
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/f29d4717-fed3-4982-b371-099f514809ff)
위 부분을 위한 서비스 개발.

> 주문생성

```
public Long order(Long memberId, Long itemId, int count){
        Member member = memberRepository.findOne(memberId);
        Item item = itemRepository.findOne(itemId);

        //배송정보 생성
        Delivery delivery = new Delivery();
        delivery.setAddress(member.getAddress());

        //주문상품 생성
        //실제 가격이 item가격을 가져온다면  price를 나눌 필요는 없겠지만,
        // 실제로는 할인 or 이벤트로 가격이 달라질 수 있으므로 분리.
        OrderItem orderItem = OrderItem.createOrderItem(item, item.getPrice(), count);

        //주문 생성
        Order order = Order.createOrder(member, delivery, orderItem);

        //주문 저장
        //Cascade 옵션이 있어 이것만 저장해도 나머지들도 저장이 됨.
        //Cascade는 다른데서 참조하지 않으면서 private인 경우에 사용. 다른데서 참조를 많이 하는데 쓰면 타격이 큼. 연쇄적으로 삭제되어 오류가 난다거나,,
        orderRepository.save(order);
        return order.getId();
    }
```
`@NoArgsConstructor(access = AccessLevel.PROTECTED)` 혹은 
`protected OrderItem() { }`으로 누군가 생성자를 사용해서 개발하는 것을 막아야 오류를 피할 수 있음.

> 주문 취소

다른 DB(SQL로 구현하는)라면 값이 바뀐 경우 다시 업데이트 쿼리를 날려야 하지만  
JPA는 데이터를 바꾸면 알아서 더티체킹을 통해 변경된 내용을 알아서 바꿔줌(자동으로 쿼리를 날림)

*비즈니스 로직이 엔티티에 몰아넣는 것-> 도메인 모델 패턴

*서비스 계층에서 비즈니스 로직을 처리 -> 트랜잭션 스크립트 패턴

jpql을 문자로 해서 구현하자니 너무 길고 복잡하고,, 오류가 날 가능성이 크다.
-> 좀 더 나은 방법 JPA표준에서 권장하는 방법 JPA Criteria. (배열을 통해 동적쿼리를 깔끔하게 만들기)
But,, 치명적인 단점. 유지보수성 0

=> Querydsl 등장. 마지막에 적용할 예정.


# Section 7. 웹 계층 게발
## 7.1 홈 화면과 레이아웃
로그는 slf4j의 Logger Factroy를 사용하는데 어노테이션`@Slf4j`로 해결할 수 있음. 

thymeleaf의 layout 방법 중 include 스타일을 사용-> 매번 include 해주어야 하므로 좋지 않음.(반복)
- 중복을 없애려면 계층형 레이아웃을 적용.

## 7.2 회원 등록
`@NotEmpty` 사용을 위해 build.gradle에 `implementation 'org.springframework.boot:spring-boot-starter-validation'`추가!

엔티티를 컨트롤러로 바로 받을 수도 있지만 실무에서 그런 경우는 거의 없음.
코드가 더러워지므로 컨트롤러에 딱 맞는 그런 데이터를 따로 생성하는 것이 좋음.

## 7.α
엔티티를 리턴하지 말자.

> 변경 감지와 병합

준영속 엔티티
- 영속성 컨텍스트가 더는 관리하지 않는 엔티티
수정하려면?? -> `변경 감지 기능 사용` , `병합 사용`

병합. 모든 걸 바꿔치고 반환 -> 변경감지에 의해 반영. (변경감지는 원하는 것만 변경.)
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/e24866ef-28bf-455e-971c-7fa12613faad)

*반환된 아이템은 영속 상태로 변하지 않음.
*모두 바꾸기 때문에 값을 넣지 않으면 null로 바뀌는 문제가 발생할 수 있다. -> 실무에서는 변경감지가 나음.


