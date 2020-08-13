# 아이템 45 스트림은 주의해서 사용하라

스트림API :  다량의 데이터 처리 작업을 돕고자 자바8에 추가
핵심은 다음 2가지임
* 스트림은 데이터 원소의 유한 혹은 무한 시퀀스를 의미
* 스트림 파이프라인은 이 원소들로 수행하는 연산단계를 표현하는 개념

스트림의 원소들은 어디서부터든 올 수 있다. 대표적으로
* 컬렉션
* 배열
* 파일
* 정규표현식
* 난수 생성기
* 다른 스트림

ex)
```
List<String> myList =
    Arrays.asList("a1", "a2", "b1", "c2", "c1");
Stream mystream = myList.stream();
```
스트림 안의 데이터 원소들은 객체 참조나 기본 타입(int, long. double)을 지원한다.
* Stream : 객체 참조타입에 대한 Stream
* IntStream : int 타입에 대한 Stream
* LongStream : long 타입에 대한 Stream
* DoubleStream : double 타입에 대한 Stream

## 스트림 파이프라인(Stream Pipeline)
스트림 파이프 라인은 소스 스트림에서 시작해 종단연산으로 끝나며,
그 사이에 하나 이상의 중간 연산이 있을 수 있다.

* 종단 연산 : 반환하는 기능을 가진 함수(forEach, count(), max(), min(), sum(), average())
* 중간 연산 : 골라내기, 그룹핑하기, 정렬 등등

## 스트림의 지연 평가
스트림에 대한 평가는 종단 연산이 호출될 때 이뤄지며, 종단 연산에 쓰이지 않는 데이터 원소는 계산에 쓰이지 않는다.
쉽게말해, 종단 연산이 없는 스트림 파이프라인은 아무 일도 일어나지 않는다.


Stream 예제 - 아나그램
```java
public static void main(String[] args) {
    File dectionary = new File(args[0]);
    int minGroupSize = Integer.parseInt(args[1]);

    Map<String, Set<String>> groups = new HashMap<>();
    try (Scanner s = new Scanner(dectionary)) {
        while(s.hasNext()) {
            String word = s.next();
            groups.computeIfAbsent(alphabetize(word), 
                                   (unused) -> new TreeSet<>()).add(word);
        }
    } catch (FileNotFoundException e) {
        e.printStackTrace();
    }
    
    for(Set<String> group : groups.values()) { 
        if(group.size() >= minGroupSize) {
            System.out.println(group.size() + ": " + group);
        }
    }
}

// staple = aelpst = petals = return aelpst(asc)
private static String alphabetize(String s) {
    char[] a = s.toCharArray();
    Arrays.sort(a);
    return new String(a);
}
```
* computeIfAbsent : 맵 안에 키가 있는지 찾은 다음, 있으면 단순히 그 키에 매핑된 값을 반환한다.


#### Stream을 과도하게 사용한 경우
```java
public static void main(String[] args) throws IOException {
    File dectionary = new File(args[0]);
    int minGroupSize = Integer.parseInt(args[1]);

    try(Stream<String> words = Files.lines(dectionary.toPath())) {
        words.collect(
            groupingBy(word -> word.chars().sorted()
                       .collect(StringBuilder::new,
                                (sb, c) -> sb.append((char) c),
                                StringBuilder::append).toString()))
            .values().stream()
            .filter(group -> group.size() >= minGroupSize)
            .map(group -> group.size() + ": " + group)
            .forEach(System.out::println);
    }
}
```

#### Stream을 적절하게 사용한 코드
```java
public static void main(String[] args) throws IOException {
    File dectionary = new File(args[0]);
    int minGroupSize = Integer.parseInt(args[1]);

    try(Stream<String> words = Files.lines(dectionary.toPath())) {
        words.collect(groupingBy(word -> alphabetize(word)))
            .values().stream()
            .filter(group -> group.size() >= minGroupSize)
            .forEach(group -> System.out.println(group.size() + ": " + group));
    }
}
```
* 연산에 적절한 이름을 지어 주고 도우미 메서드를 적정히 활용하는 것은 일반 반복코드보다 스트림 파이프라인에서 훨씬 크다

### 코드블럭 vs 람다
* 코드블럭에서는 범위 안의 지역변수를 읽고 수정할 수 있다.
* 람다에서는 final이거나 사실상 final인 변수만 읽을 수 있다. (캡처) 지역 변수를 수정하는 것은 불가능하다.
* 코드 블럭에서는 return을 이용해 메서드를 빠져나갈 수 있다.
* 코드 블럭에서는 break, continue문을 통해 블럭 바깥의 반복문을 종료 할 수 있다.
* 메서드 선언에 명시된 예외(Exception)을 던질 수 있다.
* 하지만 람다로는 모든 것이 불가능하다.

### 스트림이 적합한 경우
* 원소들의 시퀀스를 일관되게 변환한다.
* 원소들의 시퀀스를 필터링한다.
* 원소들의 시퀀스를 하나의 연산을 사용해 결합한다. (더하기, 연결하기, 최소값 등..)
* 원소들의 시퀀스를 컬렉션에 모은다
* 원소들의 시퀀스에서 특정 조건을 만족하는 원소를 찾는다.

### 메르센 소수 출력하기
```java
static Stream<BigInteger> primes() {
    return Stream.iterator(TWO, BigInteger::nextProbablePrime); //nextProbablePrime() : 현재 숫자의 다음 소수값을 반환하는 함수
}
```
* 무한 스트림을 반환하는 메서드
* 종단 연산이 없기 때문에 실행되지는 않음
```java
//iterator 사용 예시
Stream<Integer> iteratedStream = 
  Stream.iterate(30, n -> n + 2).limit(5); // [30, 32, 34, 36, 38]
```

```java
// 메르센 소수를 20개를 출력하는
public static void main(String[] args) {
    primes().map(p -> TWO.pow(p.intValueExact().subtract(ONE)))
            .filter(mersenne -> mersenne.isProbablePrime(50))
            .limit(20)
            .forEach(System.out::println);
}
```

### 데카르트 곱을 반복하는 것을 이용한 것
```java
private static List<Card> newDeck() {
    List<Card> result = new ArrayList<>();
    for(Suit suit : Suit.values()) //무늬
        for(Rank rank : Rank.values()) //숫자
            result.add(new Card(suit, rank));
    return result;
}
```
* 카드는 숫자(rank)와 무늬(suit)를 묶은 불변 값 클래스이거 숫자와 무늬는 열거타입이다.
* for-each를 통해 스트림을 모르는 개발자라도 쉽게 알아 볼 수 있음
```java
private static List<Card> newDeck() {
    return Stream.of(Suit.values())
    .flatMap(suit -> Stream.of(Rank.values())
                      .map(rank -> new Card(suit, rank)))
    .collect(toList());
}
```
* Stream을 중첩하여 만든 코드

## 요약
* 스트림과 함수형 프로그래밍에 익숙한 프로그래머라면 스트림방식이 좀 더 명확하다
* 스트림을 사용할 때가 있고, 반복을 사용할 때가 있다.
* 스트림과 반복 중 어느 쪽이 나은지 확신하기 어렵다면 둘 다 해보고 더 나은 쪽을 택하는 것이 좋다.