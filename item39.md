# 39 명명패턴보다 애너테이션 사용


### 애너테이션 살펴보기
- 자바5부터 추가되었고 소스코드에 추가정보를 주는 것이다.
- 용도
  - 컴파일러에게 코드 작성 문법 에러를 체크하도록 정보를 제공 
  - (예, @Override 재정의 잘됬는지)
  - 소프트웨어 개발 툴이 빌드나 배치시 코드를 자동으로 생성할 수 있도록 정보를 제공
  - (예, **XML 설정 파일**을 자동생성하거 배포를 위한 **JAR 압축 파일** 자동 생성)
  - 실행시(런타임) 특정기능을 실행하도록 정보를 제공
  - (예, 객체가 애플리이션 내부에서 해야할 역할을 정의(서블릿, 컨트롤러 등))
- 정의>사용>실행

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface PrintAnnotation{
    String value() default "-";
    int number() default 15;
}
----------------------------------------
public class Service {
    @PrintAnnotation
    public void m1(){
        System.out.println("실행중1");
    }
    @PrintAnnotation(value="*")
    public void m2(){
        System.out.println("실행중2");
    }
    @PrintAnnotation(value="#",number=20)
    public void m3(){
        System.out.println("실행중3");
    }
}
----------------------------------------
public class PrintAnnotationExample {
    public static void main(String[] args) throws InvocationTargetException, IllegalAccessException {
        Method[] declaredMethods = Service.class.getDeclaredMethods();
        for(Method m : declaredMethods){
            if(m.isAnnotationPresent(PrintAnnotation.class)) {
                PrintAnnotation printAnnotation = m.getAnnotation(PrintAnnotation.class);
                System.out.println("메서드명: "+m.getName());
                System.out.println("value: "+printAnnotation.value());
                System.out.println("number: "+printAnnotation.number());

                for( int i=0 ; i<printAnnotation.number() ; i++ ){
                    System.out.print(printAnnotation.value());
                }
                System.out.println();
                m.invoke(new Service());// Service service = new Service; service.m1();
                System.out.println();
                System.out.println();
            }
        }
    }
}
```
![image](https://user-images.githubusercontent.com/49010295/89403004-a7c1af80-d752-11ea-82b9-19ae6478d627.png)

### 명명방식 문제점

1 tsetSafetyOverride -> 오타 때문에 JUnit3은 무시 -> 실패, 통과 여부 모름. [링크](https://jhouse0317.tistory.com/entry/JUnit3-example) <br /> 
2 메서드가 아닌 클래스 TestSafetyMechanisms은 JUnit에서 관심이 없다. <br />
3 프로그램 요소를 매개변수로 전달할 마땅한 방법이 없다. 뭔말?  <br />

JUnit4에서 모든 문제를 해결 -> 애너테이션이 등장 

애너테이션 동작 방식을 보여주고자 직접 제작한 작은 테스트 프레임워크 사용할 것이다.

Test 애너테이션을 정의해보자.

```java
// 자동으로 수행되는 간단한 테스트용 애너테이션, 예외 발생되면 실패 처리.
import java.lang.annotation.*;
/**
 * 테스트 메서드임을 선언하는 애너테이션
 * 매개변수 없는 정적 메서드 전용
 */
@Retention(RetentionPolicy.RUNTIME) // JVM 실행시 감지할 수 있게 해주는 어노테이션
@Target(ElementType.METHOD)
public @interface Test {
}
```

메타 애너테이션 - 애너테이션의 애너테이션

```java
@Retention(RetentionPolicy.RUNTIME) // @Test가 런타임에도 유지되어야 한다 = 컴파일 이후에도 JVM에 의해 참조가 가능
@Target(ElementType.METHOD) // @Test가 받드시 메서드 선언에서만 사용. 클래스나 필드 선언 x
```
**@Retention**
- 어노테이션 유지 정책(SOURCE, CLASS, RUNTIME - 소스상에서만/바이트코드까지/리플렉션을 이용해 런타임도). 런타임 많이 쓴다.
- 리플렉션: 런타임에 클래스의 메타정보 읽는 기능

**@Target 설명**
- TYPE : 클래스, 인터페이스, 열거 타입에 적용
- ANNOTATION_TYPE : 어노테이션에 적용
- FIELD : 필드에 적용
- CONSTRUCTOR: 생성자에 적용
- METHOD: 메서드에 적용
- LOCAL_VARIABLE: 로컬 변수에 사용
- PACKAGE: 패키지에 사용

[@Target - 복수 가능](https://docs.oracle.com/javase/8/docs/api/java/lang/annotation/ElementType.html#METHOD)

```java
@Service
public class MemberService implements IMemberService {
	
	@Autowired
	MemberDao dao;

	@Override
	public void memberRegister(...){...}
}

```

> 주석에 매개변수 없는 정적 메서드 전용
>
> javax.annotation.processing API 문서를 참조하여 적절한 애너테이션 처리기를 통해 구현해야 한다.


이제 @Test 애너테이션을 적용해보자. <br />
특징, marker 애너테이션 = 아무 매개변수 없이 단순히 대상에 마킹한다는 뜻. <br />
Test 이름에 오타나 메서드 선언 외의 프로그램 요소에 달면 컴파일러 오류를 내준다.  <br />

문제 - 여기서 성공, 실패, 잘못 사용한 경우를 뽑아내시오.

```java
// 마커 어노테이션
public class Sample {
    @Test
    public static void m1() { }        
    public static void m2() { } 
    @Test public static void m3() {    
        throw new RuntimeException("Boom");
    }
    public static void m4() { }  
    @Test public void m5() { }  
    public static void m6() { }
    @Test public static void m7() {   
        throw new RuntimeException("Crash");
    }
    public static void m8() { } 
}
```

현재 사용된 @Test는 Sample 클래스에 의미적으로 직접 영향을 주진 않고 애너태이션에 관심있는 프로그램에게 추가 정보를 제공할 뿐이다.  <br />

그 이유는 아래를 보자.

```java
public class RunTests {
    public static void main(String[] args) throws Exception {
        int tests = 0;
        int passed = 0;
        Class<?> testClass = Class.forName(args[0]);
        // getDeclared~는 Method[] Field[] Constructors[]이 넘어온다.
        for (Method m : testClass.getDeclaredMethods()) { // Sample 안에 메서드들. getFields() / getConstructors()도 있다.
            // 실행할 메서드를 찾는다. 즉, @Test가 Sample에 적용되어 있는지 알아낸다.
            if (m.isAnnotationPresent(Test.class)) { 
                tests++;
                try {
                    m.invoke(null); // Sample sample = new Sample(); sample.m1();과 같은것
                    passed++;
                } catch (InvocationTargetException wrappedExc) { // 예외 던질 경우
                    Throwable exc = wrappedExc.getCause();  // 원래 예외에 담긴 실패정보를 추출
                    System.out.println(m + " failed: " + exc);
                } catch (Exception exc) {
                    System.out.println("Invalid @Test: " + m);
                }
            }
        }
        System.out.printf("Passed: %d, Failed: %d%n",
                passed, tests - passed);
    }
}
```

- isAnnotationPresent -> 실행할 메서드를 찾는다.
- 테스트 메서드 예외 던질 경우 -> InvocationTargetException으로 감싸서 다시 던져준다. 
- getCause - InvocationTargetException로 부터 원래 예외에 담긴 실패정보를 추출해 출력해준다.

>>> 인수 넣기 위해 인텔리제이 설정 사진

InvocationTargetException 이외 예외 -> 인스턴스 메서드, 매개변수가 있는 메서드, 호출할 수 없는 메서드에 달았을 경우 생김. 위 Boom, Crash.  <br />

특정 예외를 던져야만 성공하는 테스트를 지원하도록 추가해보자.  

```java
// Annotation type with a parameter
import java.lang.annotation.*;
/**
 * 명시한 예외를 던져야만 성공하는 테스트
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Throwable> value(); // element member 추가 
}
```

Throwable을 확장한 클래스의 객체를 던지는 즉, 모든 예외(와 오류) 타입을 수용한다. ( = 한정적 타입토큰 )  <br />

[ArithmeticException](https://docs.oracle.com/javase/7/docs/api/java/lang/ArithmeticException.html) devided by zero

```java
// 매개변수 하나짜리 애너테이션을 사용한 프로그램
// 예외를 던져야만 성공하는 테스트
public class Sample2 {
    @ExceptionTest(ArithmeticException.class)
    public static void m1() {  // 성공 
        int i = 0;
        i = i / i;
    }
    @ExceptionTest(ArithmeticException.class)
    public static void m2() {  // 실패 (wrong exception)
        int[] a = new int[0];
        int i = a[1];
    }
    @ExceptionTest(ArithmeticException.class)
    public static void m3() { }  // 실패 (no exception)
}
```

메인에 추가할 사항

```java
// getAnnotation : 지정한 어노테이션이 적용되어 있으면 어노테이션을 리턴하고 아니면 null 리턴. 적용된 @이 몇개인지 모르니 사용.
Class<? extends Throwable> excType =
    m.getAnnotation(ExceptionTest.class).value(); 
if (excType.isInstance(exc)) {
    passed++;
```

```java
public class RunTests {
    public static void main(String[] args) throws Exception {
        int tests = 0;
        int passed = 0;
        Class<?> testClass = Class.forName(args[0]);
        for (Method m : testClass.getDeclaredMethods()) {
            if (m.isAnnotationPresent(Test.class)) {
                tests++;
                try {
                    m.invoke(null);
                    passed++;
                } catch (InvocationTargetException wrappedExc) {
                    Throwable exc = wrappedExc.getCause();
                    System.out.println(m + " 실패: " + exc);
                } catch (Exception exc) {
                    System.out.println("잘못 사용한 @Test: " + m);
                }
            }

            if (m.isAnnotationPresent(ExceptionTest.class)) {
                tests++;
                try {
                    m.invoke(null);
                    System.out.printf("테스트 %s 실패: 예외 던지지 않음%n", m);
                } catch (InvocationTargetException wrappedEx) {
                    Throwable exc = wrappedEx.getCause();        
                    //중요 - 추가된 코드
                    //애너테이션 매개변수의 값을 추출하여 
                    //테스트 메서드가 올바른 예외를 던지는지 확인
                    Class<? extends Throwable> excType =
                        m.getAnnotation(ExceptionTest.class).value(); 
                    if (excType.isInstance(exc)) {
                        passed++;
                    } else {
                        System.out.printf(
                            "테스트 %s 실패: 기대한 예외 %s, 발생 예외 %s%n",
                            m, excType.getName(), exc);
                    }
                } catch (Exception exc) {
                    System.out.println("잘못 사용한 @ExceptionTest: " + m);
                }
            }
        }

        System.out.printf("성공: %d, 실패: %d%n",
                          passed, tests - passed);
    }
}
```

m1, m2, m3 결과를 보자  <br />

>>> 사진  <br />

> 해당 예외의 클래스 파일이 컴파일타임에는 존재했으나 런타임에 존재하지 않을 경우 TypeNotPresentException이 발생할 것이다. 

복수개 예외 매개변수로 사용시. 애너테이션.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest {
    Class<? extends Exception>[] value(); // [] 배열 사용
}
--------------------------------------------------------------------------------
// 배열 파라미터 사용
public class Sample3 {   
    // ...
    @ExceptionTest({ IndexOutOfBoundsException.class,
                     NullPointerException.class })
    public static void doublyBad() {   // 성공
        List<String> list = new ArrayList<>();

        // 자바 API에 따르면
        // IndexOutOfBoundsException or NullPointerException 던질 수 있음
        list.addAll(5, null);
    }
}
--------------------------------------------------------------------------------   
public class RunTests {
    public static void main(String[] args) throws Exception {
        //...
        for (Method m : testClass.getDeclaredMethods()) {
            if (m.isAnnotationPresent(Test.class)) {
                //...
            }
            
            if (m.isAnnotationPresent(ExceptionTest.class)) {
                tests++;
                try {
                    m.invoke(null);
                    System.out.printf("Test %s failed: no exception%n", m);
                } catch (Throwable wrappedExc) {
                    Throwable exc = wrappedExc.getCause();
                    int oldPassed = passed;
                    Class<? extends Throwable>[] excTypes =
                            m.getAnnotation(ExceptionTest.class).value();
                    for (Class<? extends Throwable> excType : excTypes) {
                        if (excType.isInstance(exc)) {
                            passed++;
                            break;
                        }
                    }
                    if (passed == oldPassed)
                        System.out.printf("Test %s failed: %s %n", m, exc);
                }
            }
        }
        System.out.printf("Passed: %d, Failed: %d%n",
                passed, tests - passed);
    }
}

```

자바 8에선 여러개 값을 받는 애너테이션을 다른 방식으로도 만들 수 있다. 배열 매개변수 대신 @Repeatable 메타애너테이션 사용하면 된다.  <br />

주의할점은,   <br />
- @Repeatable 반환하는 컨테이너 애너테이션 하나더 정의 후 @Repeatable에 이 컨테이너 애너테이션의 클래스 객체를 매개변수로 전달한다. 
- 내부 애너테이션 타입의 배열을 반환하는 value 메서드를 정의해야 한다.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@Repeatable(ExceptionTestContainer.class) // 추가
public @interface ExceptionTest {
    Class<? extends Throwable> value();
}
------------------------------------------------
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTestContainer {
    ExceptionTest[] value();
}
------------------------------------------------
public class Sample4 {
    //...
    @ExceptionTest(IndexOutOfBoundsException.class)
    @ExceptionTest(NullPointerException.class)
    public static void doublyBad() {
        List<String> list = new ArrayList<>();      
        list.addAll(5, null);
    }
}
```

반복 가능 애너테이션을 여러번 단 다음 isAnnotationPresent로 반복 가능 애너테이션이 달렸는지 검사한다면 "그렇지 않다"라고 알려준다 (컨테이너때문). 그결과 애너테이션을 여러번 단 메서드들을 모두 무시하고 지나친다. 같은 이유 isAnnotationPresent로 컨테이너 애너테이션이 달렸는지 검사한다면 반복 가능 애너테이션을 한번만 단 메서드를 무시하고 지나간다. 그래서 달려있는 수와 상관없이 모두 검사하려면 둘을 따로따로 확인해야 한다.  <br />

따라서 반복 가능 애너테이션을 다루기 위한 코드는 다음과 같다

```java
public class RunTests {
    public static void main(String[] args) throws Exception {
        int tests = 0;
        int passed = 0;
        Class testClass = Class.forName(args[0]);
        for (Method m : testClass.getDeclaredMethods()) {
            if (m.isAnnotationPresent(Test.class)) {
                //...
            }

            // 따로따로 확인!
            if (m.isAnnotationPresent(ExceptionTest.class)
                    || m.isAnnotationPresent(ExceptionTestContainer.class)) {
                tests++;
                try {
                    m.invoke(null);
                    System.out.printf("테스트 %s 실패: no exception%n", m);
                } catch (Throwable wrappedExc) {
                    Throwable exc = wrappedExc.getCause();
                    int oldPassed = passed;
                    ExceptionTest[] excTests =
                            m.getAnnotationsByType(ExceptionTest.class);
                    for (ExceptionTest excTest : excTests) {
                        if (excTest.value().isInstance(exc)) {
                            passed++;
                            break;
                        }
                    }
                    if (passed == oldPassed)
                        System.out.printf("테스트 %s 실패: %s %n", m, exc);
                }
            }
        }
        System.out.printf("성공: %d, 실패: %d%n",
                          passed, tests - passed);
    }
}
```
반복가능 애너테이션을 사용해 코드 가독성을 높였다. 그러나 코드가 복잡해질 우려는 있다. 트레이드오프.

다른 프로그래머가 소스코드에 추가 정보를 제공할수 있는 도구를 만드는 일을 한다면 적당한 애너테이션 타입도 함께 정의해 제공하자. 도구 제작자를 제외하고는, 일반 프로그래머가 애너테이션 타입을 직접 정의할 일은 거의 없다. 하지만 프로그래머라면 자바가 제공하는 애너테이션 타입들은 잘 사용하자. (item 47,27)