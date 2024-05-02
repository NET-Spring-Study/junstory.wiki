# ◎Section 0
강의 소개 부분 - Pass
# ◎Section 1 프로젝트 환경설정

## 프로젝트 생성
- 자바17
- IDE는 IntelliJ를 설치함. (Education version.)

프로젝트 생성은 https://start.spring.io 에서 기본 틀을 생성함.

> Maven? Gradle?

공통적으로 둘 다 빌드 관리 도구이다. 초기 자바 빌드도구인 Apache Ant의 불편함을 해결하기 위해 Maven이 나왔고 이후 둘을 섞어 Gradle이 나왔다. Gradle로 많이 넘어온 상태
[자세히는 추후,, 링크 참고](https://velog.io/@alicesykim95/Maven%EA%B3%BC-Gradle%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90)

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

# ◎Section 4