# 아이템56 공개된 API 요소에는 항상 문서화 주석을 작성하라
- API를 쓸모 있게 하려면 잘 작성된 문서도 곁들여야 한다. <br />
문서화 주석 작성 규칙은 공식 언어 명세에 속하지 않지만, 자바 프로그래머라면 알아야 하는 업계 표준 API다.


## 공개된 모든 클래스, 인터페이스, 메서드 필드 선언에 문서화 주석을 달아라
- 직렬화 할 수 있는 클래스는 `직렬화` 형태에 관해서도 적어라<br />
- 기본 생성자는 문서화 주석을 달 방법이 없기 때문에, 공개 클래스에는 기본 생성자를 사용하면 안된다.<br />
- 유지보수까지 고려한다면 공개되지 않은 클래스, 인터페이스, 생성자, 메서드 , 필드에도 문서화 주석 달기<br />

## 메서드용 문서화 주석에는 해당 메서드와 클라이언트 사이의 규약을 명료하게 기술하라
- 상속용 클래스의 메서드가 아니라면, how가 아닌 `what(무엇을 하는지)`을 기술하라
- 문서화 주석에는 클라이언트가 해당 메서드를 호출하기 위한 `전제조건(precondition)`을 모두 나열하라 
    - 일반적으로 전제조건은 `@throws 태그`로 비검사 예외를 선언하여 암시적으로 기술
    - 이는 비검사 예외 하나가 전제조전 하나와 연결되는 것
    - `@param 태그`를 이용해 그 조건에 영향받는 `매개변수`에 기술 할 수도 있음
    <br />
    
- 문서화 주석에는 메서드가 성공적으로 수행된 후 만족해야 하는 `사후조건(postcondition)`도 모두 나열하라
- 부작용 또한 문서화하라
    - 부작용이란 사후조건으로 명확히 나타나지는 않지만, 시스템 상태에 변화를 가져오는 것
<br />

- 메서드의 계약(contract)를 완벽히 기술하려면, <br />
모든 매개변수에  `@param` 태그를, <br />
반환 타입이 void가 아니라면 `@return` 태그를 <br />
발생 가능한 모든 예외에 `@throws` 태그를 달아라
<br />

- @return 태그의 설명이 메서드 설명과 같은 때 @return 태그를 생략 가능<br />

- 관례상 `@param`, `@return 태그`의 설명은 해당 매개변수 값이나 반환값을 설명하는 `명사구` 사용
    - 드물게 명사구 대신 `산술 표현식` 사용 ex)BigInteger API 문서
    <br />
- `@throws 태그`의 설명은 if로 시작해 해당 예외를 던지는 조건을 설명하는 절이 뒤따른다.
- 관례상 @param, @return, @throws 태그의 설명에는 `마침표 생략`
```java
/**
 * Returns the element at the specified position in this list.
 *
 * <p>This method is <i>not</i> guaranteed to run in constant
 * time. In some implementations it may run in time proportional
 * to the element position.
 *
 * @param  index index of element to return; must be
 *         non-negative and less than the size of this list
 * @return the element at the specified position in this list
 * @throws IndexOutOfBoundsException if the index is out of range
 *         ({@code index < 0 || index >= this.size()})
 */
E get(int index) {
    return null;
}
// 한글 버전 (334쪽)
// /**
//  * 이 리스트에서 지정한 위치의 원소를 반환한다.
//  *
//  * <p>이 메서드는 상수 시간에 수행됨을 보장하지 <i>않는다</i>. 구현에 따라
//  * 원소의 위치에 비례해 시간이 걸릴 수도 있다.
//  *
//  * @param  index 반환할 원소의 인덱스; 0 이상이고 리스트 크기보다 작아야 한다.
//  * @return 이 리스트에서 지정한 위치의 원소
//  * @throws IndexOutOfBoundsException index가 범위를 벗어나면,
//  * 즉, ({@code index < 0 || index >= this.size()})이면 발생한다.
//  */
// E get(int index) {
//     return null;
// }
```

## HTML 태그 
- 자바독 유틸리티는 문서화 주석을 HTML로 변환하므로 <br />
문서화 주석 안의 HTML 요소들은 최종 HTML 문서에 반영된다.<br />

- ` {@code} 태그`의 효과는 두 가지다. <br />
1. 태그로 감싼 내용을 코드용 폰트로 렌터링 <br />
2. 태그로 감싼 내용에 포함된 HTML 요소나 다른 자바독 태그를 무시
    - 덕분에 HTML 메타문자인 < 기호 등을 별다른 처리 없이 바로 사용 가능
    - 여러 줄로 된 코드 예시를 사용하려면 `{@code}`를 다시 `<pre> 태그`로 감싼다. <br />
    ```ex) <pre>{@code ... 코드 ...}</pre> ```
    <br />
- @ 기호에는 무조건 `탈출문자`를 붙여야 하니, 문서화 주석 안의 코드 에너테이션 사용은 주의하기
``` 
/**
* This is an "at" symbol: {@literal @}
*/ 
```

## this 
- 관례상 인스턴스 메서드의 문서화 주석에 쓰인 "this"는 호출된 메서드가 자리하는 객체를 가리킨다.  <br />
ex)Returns the element at the specified position in this list.

## 상속용 클래스
- 상속용 클래스 설계시 `자기사용 패턴(self-use pattern)`을 문서에 남겨 <br />
다른 프로그래머에게 그 메서드를 올바르게 재정의하는 방법을 알려라
    - 자기사용 패턴은 자바 8에 추가된 `@implSpec 태그`로 문서화함
    <br />
    
- `일반적인 문서화 주석`은 해당 `메서드와 클라이언트 사이의 계약`을, `@implSpec 주석`은 `해당 메서드와 하위 클래스 사이의 계약`을 설명
    <br />
    
- 이를 통해 하위 클래스들이 그 메서드를 상속하거나 super 키워드를 이용해 호출할 때, <br />
그 메서드의 동작을 명확히 인지하고 사용하게 함
<br />

- 자바 11까지도 자바독 명렬줄에서 -tag `implSpec:a:implementation Requirements:` 스위치를 켜주지 않으면 @impleSpect 태그를 무시한다


## HTML 메타문자
- API 설명에 <, >, & 등의 `HTML 메타문자`를 포함시키려면 특별한 처리를 해줘야 한다.
- 가장 좋은 방법은 `{@literal} 태그`로 감싸는 것
    -  HTML 마크업이나 자바독 태그를 무시하게 해줌
    <br />
    
- 앞서 본  {@code} 태그와 비슷하지만 코드 폰트로 렌더링하지는 않음 <br />
ex) * geometric series converges if {@literal |r| < 1}.


## 요약 설명(summary description)
- 각 문서화 주석의 첫 번째 문장은 해당 요소의 요약 설명 (summary description)으로 간주한다.
- 단, 완전한 문장이 아니라 메서드와 생성자의 동작을 설명는 (주어가 없는) 동사구
- 2인칭 문장(return the number)이 아닌 3인칭 문장(returns the number) 사용(한글은 차이 없음)
```
ArrayList(int initialCapacity): Constructs an empty list with the specified initial capacity.
지정한 초기 용량을 갖는 빈 리스트를 생성한다.

Collection.size(): Returns the number of elements in this collection
이 컬렉션 안의 원소 개수를 반환한다.
```

- 클래스, 인터페이스, 필드의 요약 설명은 대상을 설명하는 `명사절`
    -  설명하는 대상: 클래스, 인터페이스의 경우 그 인스턴스이고, 필드는 필드 자신

```
Instant: An instantaneous point on the time-line.
타임라인상의 특정 순간(지점)

Math.PI: The double value that is closer than any other to pi, the ratio of the circumference of a circle to its diameter.
원주율(pi)에 가장 가까운 double 값
```

- 요약 설명은 반드시 대상의 기능을 고유하게 기술해야함
    - '다중정의된 메스드'들의 설명은 같은 문장으로 시작하는 게 자연스럽겠지만 문서화 주석에서는 허용 x <br />
    
- 요약 설명에서는 `마침표(.)`에 주의하라
    - 문서화 주석의 첫 문장이 "Mrs. 피콕 같은 용의자."라면 첫 번째 마침표가 나오는 "Mrs."까지만 요약 설명됨
    - 요약 설명이 끝나는 판단기준은 처음 발견되는 {<마침표><공백><다음 문장 시작>} 패턴의 <마침표>까지임
    - `<공백은 >`스페이스, 탭, 줄바꿈이며, `<다음 문장 시작>`은 '소문자가 아닌' 문자
    - 가장 좋은 해결책은 의도치 않은 마침표를 포함한 텍스트를 {@literal}로 감싸주는 것
```java
/**
 * A suspect, such as Colonel Mustard or {@literal Mrs. Peacock}.
 */
 public enum Suspect {...}
```

- 자바 10부터는 {@summary}라는 요약 설명 전용 태그가 추가되어 한결 깔끔하게 처리 가능
```java
/**
 * {@summary A suspect, such as Colonel Mustard or Mrs. Peacock}.
 */
 public enum Suspect {...}
```

## HTML 문서 검색(색인) 기능
- 자바 9부터 자바독이 생성한 HTML 문서에 검색 기능 추가
    - API 문서 페이지 오른쪽 위에 있는 검색창에 키워드를 입력하면 관련 페이지들이 드롭다운 메뉴로 나타남
    - 클래스, 메서드, 필드 같은 API 요소의 색인은 자동으로 만들어지며, <br />
    {@index} 태그를 사용해 API에서 중요한 용어를 추가로 색인화 가능
```java
* This method complies with the {@index IEEE 754} standard.
```

## 제네릭, 열거 타입, 애너테이션은 특별히 주의

- 제네릭 타입이나 제네릭 메서드를 문서화할 때는 모든 `타입 매개변수`에 주석을 달자
```java
 /* 
 * An object that maps keys to values.  A map cannot contain duplicate keys;
 * each key can map to at most one value.
 *
 * @param <K> the type of keys maintained by this map
 * @param <V> the type of mapped values
 */
public interface Map<K, V> {
```
```java
 /* 
 * 키와 값을 매핑하는 객체, 맵은 키를 중복해서 가질 수 없다.
 * 즉, 키 하나가 가리킬 수 있는 값은 최대 1개다.
 *
 * @param <K> 이 맵이 관리하는 키의 타입
 * @param <V> 매핑된 값의 타입
 */
public interface Map<K, V> {
```

- 열거 타입을 문서화할 때는 `상수`들에도 주석을 달아라
    - `열거 타입 자체`와 그 열거 타입의 `public 메서드`도 달아야 하며, 
    <br />설명이 짤다면 주석 전체를 한 문장으로 써도 된다.
    
```java
/**
* 심포니 오케스트라의 악기 세션.
*/
public enum OrchestraSection {
    /** 플루트, 클라리넷, 오보 같은 목관악기. */
    WOODWIND,
 
 
    /** 프렌치 호른, 트럼펫 같은 금관악기. */
    BRASS,
 
 
    /** 탐파니, 심벌즈 같은 타악기. */
    PERCUSSION,
 
 
    /** 바이올린, 첼로 같은 현악기. */
    STRING;
}
```    

- 애너테이션 타입을 문서화할 때는 `멤버`들에도 모두 주석을 달아라
    - 애너테이션 `타입 자체`도 달아라
    - 애너테이션 타입의 요약 설명은 프로그램 요소에 이 애너테이션을 단다는 것이 어떤 의미인지 설명하는 `동사구`
    - 필드 설명은 `명사구`

```java
/**
 * 이 애너테이션이 달린 메서드는 명시한 예외를 던져야만 성공하는
 * 테스트 메서드임을 나타낸다.
 **/
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ExceptionTest{
    /*
     * 이 애너테이션을 단 테스트 메서드가 성공하려면 던져야 하는 예외.
     * (이 클래스의 하위 타입 예외는 모두 허용된다.)
     */
    Class<? extends Throwable> value();
}
```

## 패키지를 설명하는 문서화 주석
- `package-info.java` 파일에 작성
- 이 파일은 패키지 선언을 반드시 포함하며, 패키지 선언 관련 애너테이션을 추가로 포함 가능
- 자바 9부터 지원하는 `모듈 시스템`도 이와 비슷하며, 관련 설명은 `module-info.java` 파일에 작성

## API 문서화에서 자주 누락되는 설명 - 스레드 안전성과 직렬화 가능성
- 클래스 혹은 정적 메서드는 스레드 안전하든 안하든, `스레드 안전 수준`은 반드시 API 설명에 포함하라
- `직렬화`할 수 있는 클래스라면 직렬화 형태도 API 설명에 기술하라

## 자바독은 메서드 주석을 '상속'시킬 수 있다
- 문서화 주석이 없는 API 요소를 발견하면 자바독은 가장 가까운 문서화 주석을 찾는다
    - 상위 클래스 보다 그 클래스가 구현한 `인터페이스`를 먼저 찾는다
    - 상세한 검색 알고리즘은 자바독 참조 지침(The Javadoc Reference Guide) (Javadoc-ref)을 참고하자
    <br />
    
- `{@inheritDoc} 태그`를 사용해 사용해 상위 타입의 문서화 주석 일부를 `상속` 가능
    - 클래스는 자신이 구현한 인터페이스의 문서화 주석을 (복붙없이) 재사용할 수 있다는 뜻
    - 이 기능으로 거의 똑같은 문서화 주석 여러 개를 `유지보수하는 부담을 줄일 수 있다.` (but 사용하기 까다롭고 제약이 좀 있다.)
    - 자세한 내용은 오라클 공식 문서를 참조하자 <br /> https://docs.oracle.com/javase/6/docs/technotes/tools/solaris/javadoc.html#inheritingcomments
    
## 공개된 모든 API 요소에 문서화 주석을 달았더라도, 충분하지 않을 때  
- 여러 클래스가 상호작용하는 복잡한 API라면 문서화 주석 외에도 전체 `아키텍처 설명`이 필요할 수 있음
- 이런 설명 문서가 있다면 관련 클래스나 패키지의 문서화 주석에서 그 `문서의 링크`를 제공하자

## 자바독 문서 정확성 검사
- 자바독은 프로그래머가 자바독 문서를 올바르게 작성했는지 확인하는 기능을 제공
    - 이번 아이템에서 소개한 권장사항 중 상당수를 검사
   <br /> 
- 자바 7에서는 명령줄에서 `-Xdoclint 스위치`를 켜주면 이 기능이 활성화되고, 자바 8부터는 기본 작동<br />

- 체크스타일 같은 IDE 플러그인을 사용하면 더 완벽하게 검사됨<br />
- 자바독이 생성한 HTML 파일을 `HTML 유효성 검사기`로 돌리면 잘못된 HTML 태그를 찾아 주석 오류를 줄여줌
    - 로컬에 내려받아 사용할 수 있는 `설치형 검사기`, 웹에서 바로 사용 가능한 `W3C 마크업 검사 서비스`가 있음<br /> 
- 자바 9,10의 자바독은 기본적으로 HTML 4.01 문서를 생성하지만,<br />
    명렬줄에 `-html5 스위치`를 켜면 HTML 5 버전을 만듦

## 마무리
- 더 자세한 지침은 `문서화 주석 작성법(Javadoc-guide)`을 참고 
    - 쓰여진 지 15년이 지난 문서지만 여전히 API 문서 작성법의 정석
- 정말 잘 쓰인 문서인지 확인하는 `유일한 방법`은 자바독 유틸리티가 생성한 웹페이지를 읽어보는 길뿐
- 다른 사람이 사용할 API라면 반드시 모든 API 요소를 검토하라
    - 프로그램을 테스트하면 어김없이 수정할 코드가 나오듯이, 생성한 API 문서를 읽어보면 고쳐 써야 할 주석이 눈에 들어온다.

## 핵심 정리
- 문서화 주석은 API를 문서화하는 가장 훌룡하고 효과적인 방법
- 공개 API라면 빠짐없이 설명을 달자
- 표준 규약을 일관되게 지키자
- 문서화 주석에 임의의 HTML 태그를 사용할 수 있음을 기억하라. <br />
단, HTML 메타문자는 특별하게 취급하자
