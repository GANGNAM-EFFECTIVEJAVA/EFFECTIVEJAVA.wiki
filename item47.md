

# item 47 반환 타입으로는 스트림보다 컬렉션이 낫다

> **핵심정리**
>
> 원소 시퀀스를 반환하는 메서드를 작성할 때는, 이를 **스트림으로 처리하기를 원하는 사용자**와 **반복으로 처리하길 원하는 사용자**가 모두 있을 수 있음을 떠올리고, 양쪽을 다 만족시키려 노력하자. **Collection**을 반환할 수 있다면 그렇게 하라. 반환 전부터 이미 원소들을 컬렉션에 담아 관리하고 있거나 컬렉션을 하나 더만들어도 될 정도로 원소 개수가 적다면 ArrayList 같은 표준 컬렉션에 담아 반환하자. 그렇지 않으면 멱집합의 예처럼 전용 컬렉션을 구현할지 고민하라. 컬렉션을 반환하는게 불가능 하다면 **Stream**과 **Iterable** 중 자연스러운것은 반환하자. 만약 나중에 스트림 인터페이스가 이터러블을 지원하도록 자바가 수정된다면, 그때는 안심하고 스트림을 반환하면 될 것이다(스트림처리와 반복문에 모두 사용할 수 있으니). 

원소를 반환하는 메서드는 많다. Collection,  Set, List 컬렉션 인터페이스 그리고 Iterable이나 배열. (보통 Collection 메서드 구현할 수 없을때 Iterable 사용했었음)

자바 8 스트림 개념이 나오고 선택이 복잡한 일이 되었다.

for-each 사용하길 원하는 사용자를 위해 스트림과 반복을 조합하여 API를 만들자. (**Stream이 Iterable을 extend 하지 않았기에, for-each로 스트림을 반복할 수 없다.**)

```java
//자바 타입 추론에 의해 컴파일이 되지 않는다.
for (ProcessHandle ph : ProcessHandle.allProcesses()::iterator) {
    // Process the process
}
```

메서드 참조 -> 매개변수화된 Iterable (적절히 형변환해야 한다. 아래코드.) 하지만 스트림을 반환하는 allProcesses()를 우회하기 위한 **끔찍한 방법**이다.

```java
// Hideous workaround to iterate over a stream
for (ProcessHandle ph : (Iterable<ProcessHandle>)
     ProcessHandle.allProcesses()::iterator)
```

이터러블 또는 스트림만 반환할 경우, (변환) 어댑터를 사용하자.

```java
// Adapters from stream to iterable and vice-versa 
public class Adapters {
    // 스트림 -> 이터러블 
    public static <E> Iterable<E> iterableOf(Stream<E> stream) {
        return stream::iterator;
    }

    // 이터러블 -> 스트림
    public static <E> Stream<E> streamOf(Iterable<E> iterable) {
        return StreamSupport.stream(iterable.spliterator(), false);
        ProcessHandle.allProcesses()::iterator
    }
}
```

> 공개 API를 작성할 때는 스트림 파이프라인을 사용하는 사람과 반복문에서 쓰려는 사람 모두 배려해야한다.

시퀀스 크기 작다면 ArrayList, HashSet이 최선일 수 있고, (메모리 배려) 큰데 표현을 간결하게 만들 수 있으면 전용 컬렉션을 구현하자. 

전용 컬렉션 예, **멱집합** {a,b,c}->{{}, {a}, ... {a,b}, ... {a,b,c}}.  
최고의 선택 : 각 원소 인덱스를 **비트벡터 사용**한다. 왜냐? -> 2의 n승이 멱집합의 개수가 된다. 
(e.g. {a,b}=2의 2승, {a,b,c}=2의 3승)

```java
// 멱집합 = power set
public class PowerSet { 
    // Returns the power set of an input set as custom collection 
    public static final <E> Collection<Set<E>> of(Set<E> s) {
        List<E> src = new ArrayList<>(s);
        // int의 MAX는? = 2의 30승
        if (src.size() > 30)
            throw new IllegalArgumentException("집합에 원소가 너무 많습니다 " + s);
        return new AbstractList<Set<E>>() {
            // AbstractList 사용시 size, contains 추가 구현
            @Override public int size() {
                return 1 << src.size(); // 멱집합 크기에서 만큼 거듭제곱, 2의 n승
            }

            @Override public boolean contains(Object o) {
                return o instanceof Set && src.containsAll((Set)o);
            }

            @Override public Set<E> get(int index) {
                Set<E> result = new HashSet<>();
                for (int i = 0; index != 0; i++, index >>= 1)
                    if ((index & 1) == 1)
                        result.add(src.get(i));
                return result;
            }
        };
    }

    public static void main(String[] args) {
        String[] strings = {"a","b","c"};
        Set s = new HashSet(strings);
        System.out.println(PowerSet.of(s));
    }
}

//-------------결과-------------
//[[], [a], [b], [a, b], [c], [a, c], [b, c], [a, b, c]]
```

> 스트림이나 Iterable에 대비적인 Collection 단점.
>
> Collection의 size 기본 메서드가 int를 반환하므로 2의 31승으로 제한된다. 

(반복이 시작되기 전에는 시퀀스의 내용을 확정할 수 없는 등의 사유로) contatins와 size를 구현하는 게 불가능할 때는 컬렉션보다는 스트림이나 Iterable을 반환하는게 낫다. 이해가 안되나, 스트림, 이터블과 컬렉션 각 쓰임새가 있다는거 같다.

위 멱집합처럼 전용 컬렉션을 구현하는 것은 지루하다. 특히 자바는 이럴때 쓸만한 골격 Iterable를 제공하지 않으니 지루함이 더 심해진다. 

(입력 리스트의 모든 부분리스트를 반환하는) 스트림을 구현해보자.

prefix와 suffix를 예로 들 것이다. 
{a,b,c} -> a가 들어가는 모든리스트 = 프리픽스
{a,b,c} -> c가 들어가는 모든리스트 = 서픽스

```java
// Two ways to generate a stream of all the sublists of a list 
public class SubLists {
    // Returns a stream of all the sublists of its input list
    public static <E> Stream<List<E>> of(List<E> list) {
        //concat: 빈리스트 추가
        //flatMap: 모든 프리픽스와 서픽스로 구성된 하나의 스트림 생성
        return Stream.concat(Stream.of(Collections.emptyList()),
                prefixes(list).flatMap(SubLists::suffixes));
    }

    private static <E> Stream<List<E>> prefixes(List<E> list) {
        return IntStream.rangeClosed(1, list.size())
                .mapToObj(end -> list.subList(0, end));
    }

    private static <E> Stream<List<E>> suffixes(List<E> list) {
        //반환된 연속된 정수값을 매핑해 스트림 생성
        return IntStream.range(0, list.size())
                .mapToObj(start -> list.subList(start, list.size()));
    }

    public static void main(String[] args) {
        String[] strings = {"a","b","c"};
        List<String> list = Arrays.asList(strings);
        SubLists.of(list).forEach(System.out::println);
    }
}

//-------------결과-------------
//[]
//[a]
//[a, b]
//[b]
//[a, b, c]
//[b, c]
//[c]
```

`IntStream.range()`, `IntStream.rangeClosed()` : 반환하는 연속된 정숫값들을 매핑해 스트림을 만든다. 표준 for 반복문의 스트림 버전이라는 것. 취지 비슷.

```java
// for문이 었다면 이렇게 됐을것
for (int start = 0; start < src.size(); start++)
    for (int end = start + 1; end <= src.size(); end++)
        System.out.println(src.subList(start, end));
```

이 반복문은 그대로 스트림으로 변환할 수 있다.

```java
// 입력 리스트의 모든 부분리스트를 스트림으로 반환
public static <E> Stream<List<E>> of(List<E> list) {
    return IntStream.range(0, list.size())
        .mapToObj(start ->
                  IntStream.rangeClosed(start + 1, list.size())
                  .mapToObj(end -> list.subList(start, end)))
        .flatMap(x -> x);
}
```

바로 앞의 for 반복문처럼 이코드도 빈 리스트를 반환하지 않는다. 이 부분을 고치려면 앞에서 처럼 concat을 사용하거나 rangeClosed 호출 코드의 1을 (int) Math.signum(start)로 고쳐주면 된다.

스트림을 반환하는 두가지 구현을 알아 보았는다. 반복을 사용하는게 더 자연스러운 상황에서도 사용자는 스트림을 이터러블로 변환해주는 어탭터를 이용해야 했다. 이러한 어댑터는 클라이언트 코드를 어수선하게 만들고 (저자컴퓨터) 2.3배가 느렸다. 직접 구현한 전용 Collection을 사용하니 코드는 지저분했는데, 스트림을 보다 1.4배가 빨라졌다.



