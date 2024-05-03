# ◎Section 0
강의 소개 부분 - Pass
# ◎Section 1 프로젝트 환경설정

## 프로젝트 생성
- 자바17
- IDE는 IntelliJ를 설치함. (Education version.)

프로젝트 생성은 https://start.spring.io 에서 기본 틀을 생성함.

> Maven? Gradle?

공통적으로 둘 다 빌드 관리 도구이다. 초기 자바 빌드도구인 Apache Ant의 불편함을 해결하기 위해 Maven이 나왔고 이후 둘을 섞어 Gradle이 나왔다. Gradle로 많이 넘어온 상태
[링크 참고](https://velog.io/@alicesykim95/Maven%EA%B3%BC-Gradle%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90)

![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/c639839d-c675-4efd-b20c-dab9563250c4)
위와 같이 구성하여 InteliJ로 시작했다.

![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/f868a028-94b6-465e-b3a8-0f8c28090ce7)

열어보면 테스트를 위한 폴더가 이미 생성된 것과 build.gradle을 통해 처음 사이트에서 설정한 내용들을 확인할 수 있다. 

실행하기 전에 자바 버전을 맞추기 위해 Files->Project Structure 에 들어가서 SDK를 17로 맞추었다.
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/c80cb33a-2ab3-4b10-9055-d99de118338f)
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/e6141bed-c426-4d91-913b-09a0712acfdf)

간단히 main을 실행해주면 아래와 같이 실행되는 것을 볼 수 있다.
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/1ed6fb17-93e4-424d-b2ac-aebb7202ee2b)

마지막으로 실행을 좀 더 빠르게 하기 위해서  File-> Settings 에서 gradle을 검색하고
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/ba6079cb-c2ac-4484-b577-84754533f7e0)

Build and run using ... 부분과 Run tests ...부분을 gradle에서 IntelliJ로 바꿔준다. IntelliJ로 이렇게 하면 굳이 Gradle을 거치지 않고 IntelliJ로 바로 빌드하게 되어 좀 더 빠르다.



## View 환경설정
기본적으로 정적 리소스들은 main/resource/static에 들어간다.
그런데 정적이기만 한 것보다는 입력에 따라 작동할 수 있도록 thymeleaf라는 template engine을 사용한다.
* 이때 spring-boot-devtools 라이브러리를 추가하면 서버 재시작 없이 view 파일이 변경된다. [참고](https://velog.io/@bread_dd/Spring-Boot-Devtools)
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/619838a9-50f6-45f6-bab3-0f8025054425)


간단히 설명하자면 
- /hello에 접속했을 때 컨트롤러의 @GetMapping을 통해 hello를 캐치하고 값을 반환한다.
- View Resolver가 리턴값을 보고 화면을 매핑한다. hello가 리턴이라면 ./templates/+{리턴값/ViewName}.html로 매핑한다.
- 이때 추가한 Attribute가 template에 알아서 들어가 변환되어 웹에 표시된다.

## 빌드&실행
- gradlew build
- cd build/libs
- ~~.jar 에 배포파일이 담긴다.
- java -jar ~~~.jar로 실행한다.

=> 즉 서버를 올릴 때, 하위의 필요한 엔진, 서버 등을 별도로 설치하지 않고도 .jar파일 하나만 있으면 서버를 돌릴 수 있게 된 것이다.

# ◎Section 2 스프링 웹 개발 기초

## 유저에게 화면을 보이는 방법 3가지
### 정적컨텐츠
index.html 처럼 작성한 코드가 그대로 보여지기만 하는 것이다. 
사용자에게 화면을 보여줄 때, 정적 컨텐츠의 경우, 접속한 사람에 맞게 적절한 화면을 보여주기가 어렵다.
ex) 로그인 시 A님 안녕하세요~ B님 안녕하세요~ 등의 맞춤 페이지를 보일 수 없는 것이다.

스프링에서는..
들어온 주소에 대한 컨트롤러가 없다면 resource/static에서 찾아 보여준다.
=> 없다면 Error!

### MVC & Template Engine
때문에 MVC라고 하는 Model View Controller 모델과 템플릿 엔진을 통해 Section 1에서 한 것 처럼 html을 조금 바꾸어 동적으로 보여줄 수 있다.
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/78593396-57fb-48aa-a34a-b1c336a5db9f)


### API
React, Swift처럼 사용자에게 보여지는 부분은 알아서 그리고 필요한 데이터만 서버에 요청해서 화면을 꾸민다.



# ◎Section 3 회원 관리 예제 - 백엔드 개발
테스트 부분이 생소할 수 있는데 Spring에서 테스트는 순서를 보장하지 않는다. 따라서 매 테스트 이후에 비우는 과정이 있어야 한다.
```
public void clearStore(){
        store.clear();
    }
```

테스트를 하는 방법으로는 다음의 세 가지가 있다.
```
 System.out.println("result = "+ (result == member));

 Assertions.assertEquals(member, result);

 Assertions.assertThat(member).isEqualTo(result);
```
1번의 경우 단순히 출력과 Equal 연산을 통해 값을 확인하는 것이고 나머지 두 개는 Assertion을 이용한다.

이때 2번은 junit, 3번은 assertj다. 

3번을 사용하는 것이 직관적이여서 좋고 Assertions는 `import static org.assertj.core.api.Assertions.*;` 를 선언해서 없앨수도 있다.

테스트 진행을 할 때 매번 새로운 repository를 만들면 결국 각각 다른 repository를 사용하는 것이므로 동일한 MemberRepository를 갖도록 Service Constructor에서 MemeberRepository 동일한 repo를 갖도록 해줍니다. (DI라고 함.)

### 자주 사용하는 단축기
- 주석처리 Ctrl + Shift + T
- 기능추가, 줄이기 Alt + Enter
- Refactor Ctrl + Shift + Alt + T
- Ctrl + Alt + v 변수 만들기.
- 이전 코드 재실행 Shift + F10

# ◎Section 4 스프링 빈과 의존관계
Service의 코드의 경우 많은 기능이 있지 않다. 그런 상황에서 컨트롤러가 매번 new를 통해 service를 계속 만들어야 할 이유는 없다. (@Controller 어노테이션을 통해 Controller 컨테이너를 생성한다.)

따라서 생성자를 만들고 @Autowired를 사용하면 스프링이 존재하는 Service와 연결을 시켜준다.
이때 Service도 컨테이너에 등록이 되어야 한다. -> 빈등록이 필요하다! (그렇지 않으면 그저 자바 클래스일 뿐이다.)
빈등록은 @Service를 달아준다.

### 빈등록방법
- 컴포넌트 스캔 & 자동 의존관계 설정

 @어노테이션으로 해준 게 컴포넌트 스캔이다. @Component 어노테이션에 Controller Service Repository 등등이 존재한다.
그렇다고 아무 곳에서나 되는 것은 아니고 메인을 포함한 하위에 있어야 한다.
- 직접 빈 등록

SpringConfigure파일에 아래와 같이 직접 빈을 추가할 수 있다. 이때 컨트롤러는 어쩔 수 없다. 서비스를 등록하는 것.
```
@Configuration
public class SpringConfig {
    @Bean
    public MemberService memberService(){
        return new MemberService();
    }
}
```

> 참고

- 일반적인 상황이라면 어노테이션으로 간단히 등록하지만 그렇지 않은 경우라면 직접 등록해주어야 한다.

- 스프링은 스프링 빈을 등록할 때 기본적으로 싱글톤으로 등록한다. (설정으로 바꿀 수 있긴 함.)

# ◎Section 5 회원 관리 예제 - 웹 MVC 개발
## 뷰 우선순위
Controller를 찾고 없으면 Static을 찾는다.

@GetMapping 과 @PostMapping을 이용해서 html method에 따라 다르게 작동하는 것을 볼 수 있다.

템플릿 엔진을 사용해서 좋은 점을 확인할 수 있었는데
```
<tr th:each="member : ${members}">
    <td th:text="${member.id}"></td>
    <td th:text="${member.name}"></td>
</tr>
```
위와 같이 작성해주면 알아서 members의 수에 맞게 테이블이 늘어난다.

But,, 지금까지 한 모든 데이터들은 저장이 되지 않아서 서버를 재시작하면 사라진다.

# ◎Section 6 스프링 DB 접근 기술
## H2 DB설치
https://www.h2database.com/html/main.html 에 접속하여 운영체제에 맞게 설치를 진행한다.
![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/d5185d63-61e2-4ce5-9002-6c1a99dfe2c4)

## 순수JDBC
과거의 DB기술.
`build.gradle`파일에 관련 라이브러리를 추가한다.
```
implementation 'org.springframework.boot:spring-boot-starter-jdbc' 
runtimeOnly 'com.h2database:h2
```
application.properties에는 아래와 같이 username이 필요하다. (없으면 오류가 생길 수 있다.)
```
spring.datasource.url=jdbc:h2:tcp://localhost/~/test
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
```

주어진 코드를 사용하여 새로운 db repository를 만들었다. 이를 빈에 등록하기 위해 각각에 작업을 해야하는 것이 아닌 이전에 사용하던 수동으로 등록한 MemoryMemberRepository의 return 값을 아래와 같이 바꿔주면 끝이다.
```
@Bean
    public MemberRepository memberRepository(){
        return new JdbcMemberRepository(dataSource);
    }
```
DB테스트를 위해 아래의 어노테이션을 사용한다.
@SpringBootTest - Spring을 올려서 동작하도록 한다.
@Transactional - 테스트 실행시 트랜잭션을 시작하고 테스트가 끝나면 롤백하여 이전에 사용한 데이터가 사라지도록 한다.

## JDBC Template
JDBC의 중복된 코드를 줄임. SQL은 여전히 작성해야 함. Template인 이유는 Template디자인 패턴을 많이 사용했기 때문이다.

그 결과
```
@Override
    public Optional<Member> findById(Long id) {
        String sql = "select * from member where id = ?";
        Connection conn = null;PreparedStatement pstmt = null;
        ResultSet rs = null;
        try {
            conn = getConnection();
            pstmt = conn.prepareStatement(sql);
            pstmt.setLong(1, id);
            rs = pstmt.executeQuery();
            if(rs.next()) {
                Member member = new Member();
                member.setId(rs.getLong("id"));
                member.setName(rs.getString("name"));
                return Optional.of(member);
            } else {
                return Optional.empty();
            }
        } catch (Exception e) {
            throw new IllegalStateException(e);
        } finally {
            close(conn, pstmt, rs);
        }
    }
```
위 코드를 아래와 같이 간결하게 표현할 수 있게 되었다.
```
 @Override
    public Optional<Member> findById(Long id) {
        List<Member> result = jdbcTemplate.query("select * from member where id = ?", memberRowMapper());
        return result.stream().findAny();
    }
```
## JPA
SQL쿼리도 자동으로 생성해볼까?
JPA는...
- 기본 SQL을 생성해준다.
- 반복 코드도 줄여준다.

국내는 마이바티스가 많이 쓰이긴 하지만 세계로 보면 JPA를 압도적으로 많이 쓴다.

@Entity를 통해 JPA가 관리하는 객체로 등록한다.
@GeneratedValue는 DB가 자동으로 만들어내는 ID를 생각하면 된다. IDENTITY에 바로 그 값이 담긴다.

이를 이용하면 이전의 아래와 같은 코드를 
```
SimpleJdbcInsert jdbcInsert = new SimpleJdbcInsert(jdbcTemplate);
        jdbcInsert.withTableName("member").usingGeneratedKeyColumns("id");
        Map<String, Object> parameters = new HashMap<>();
        parameters.put("name", member.getName());
        Number key = jdbcInsert.executeAndReturnKey(new
                MapSqlParameterSource(parameters));
        member.setId(key.longValue());
        return member;
```
다음과 같이 단 두 줄로 표현할 수 있게 된다.
```
em.persist(member);
        return member;
```

여기에 스프링 데이터 JPA가 더해지면 단순한 반복, 중복들이 확실히 줄어들게 된다.

인터페이스를 생성하면 extend에 있는 Jpa를 보고 공통 기능을 가지고 온다. 
만약 겹치는 기능이 아니라면 선언을 하는데 이때 이름을 통해 해결한다.

# ◎Section 7 AOP
Aspect Oriented Programming
- 모든 메소드의 호출 시간을 측정하고 싶다!
- 공통 관심 사항 vs 핵심 관심 사항
시간측정은 공통 관심 사항이고 실제 구하고 싶은 기능이 핵심 관심 사항. 둘이 섞여 있다보니 유지보수가 어려움.

> 참고 

각 메소드마다 시간 측정을 넣으면 처음에는 로딩에 의해 좀 오래 걸리고 그 다음부터 제대로 측정이 됨.
큰 서버의 경우 warm up시간을 갖곤 함.

이를 해결하기 위해 AOP가 등장하게 된다.
- 시간 측정 로직을 만들어두고 필요한 곳에 지정하자!

@Aspect : AOP지정
` @Around("execution(* hellospring.hellospring..*(..))")` 을 이용해 측정 대상을 선정하여 시간을 측정한다.


# ◎Section 8 다음으로
- PASS

![image](https://github.com/NET-Spring-Study/junstory/assets/67246681/d5a87ca2-6fbc-4105-b06e-8c399188f7e8)
