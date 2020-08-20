# 아이템 31. 한정적 와일드카드를 사용해 API 유연성을 높이라

## 제네릭은 불공변
- 매개변수화 타입은 불공변(invariant)
    - Type1과 Type2가 있을 때, List\<Type1\>은 List\<Type2\>의 하위 타입 또는 상위 타입이라는 관계가 성립될 수 없다.
    - List\<Object\>에는 어떠한 객체도 넣을 수 있지만 List\<String\>에는 문자열만 넣을 수 있다. 
    - 즉 List\<String\>이 List\<Object\>의 기능을 제대로 수행하지 못하므로 하위 타입이라고 말할 수 없다. 
    
## 생산자 와일드 카드
```java
import java.util.Arrays;

class Stack<E> {
    private Object[] elements;
    private int size = 0;
    private static final int DEFAULT_INITIAL_CAPACITY = 16;

    public Stack() {
        elements = new Object[DEFAULT_INITIAL_CAPACITY];
    }

    public void push(E e) {
        ensureCapacity();
        elements[size++] = e;
    }

    private void ensureCapacity() {
        if (elements.length == size)
            elements = Arrays.copyOf(elements, 2 * size + 1);
    }

    public void pushAll(Iterable<E> src) {
        for (E e : src) {
            push(e);
        }
    }
}

class Item28Test {
    public static void main(String[] args) {
        Stack<Number> numberStack = new Stack<>();
        Iterable<Integer> integers = Arrays.asList(
                Integer.valueOf(1), Integer.valueOf(2));

        numberStack.pushAll(integers);
    }
}
```
- 컴파일은 정상적으로 수행
- Number 타입으로 선언된 Stack 객체의 메서드에 Integer 타입의 매개변수를 전달하면 컴파일 오류 발생
- Integer는 Number의 하위 타입이니 정상적으로 잘 동작할 것만 같지만 
incompatible types... Iterable<Integer> cannot be converted to Iterable<Number>와 같은 오류가 발생
- 제네릭의 매개변수화 타입은 불공변이기 때문에 상위-하위 자료형의 관계가 없다.

```java
// Integer 클래스는 Number를 상속한 구현체
public void pushAll(Iterable<? extends E> src) {
    for (E e : src) {
        push(e);
    }
}
```

## 소비자와 와일드카드
```java
class Stack<E> {
    private Object[] elements;
    private int size = 0;
    private static final int DEFAULT_INITIAL_CAPACITY = 16;

    public Stack() {
        elements = new Object[DEFAULT_INITIAL_CAPACITY];
    }

    public void push(E e) {
        ensureCapacity();
        elements[size++] = e;
    }

    private void ensureCapacity() {
        if (elements.length == size)
            elements = Arrays.copyOf(elements, 2 * size + 1);
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public E pop() {
        if (size == 0)
            throw new EmptyStackException();
        @SuppressWarnings("unchecked") E result =
                (E) elements[--size];

        elements[size] = null; 
        return result;
    }
    
    public void pushAll(Iterable<? extends E> src) {
        for (E e : src) {
            push(e);
        }
    }
    
    public void popAll(Collection<E> dst) {
        while(!isEmpty()) {
            dst.add(pop());
        }
    }
}

class Item28Test {
    public static void main(String[] args) {
        Stack<Number> numberStack = new Stack<>();
        Collection<Object> objects = Arrays.asList(new Object());
        
        numberStack.popAll(objects);
    }
}
```
- Collection의 요소 타입과 Stack의 요소 타입이 일치하면 오류는 발생하지 않으나, 타입이 일치하지 않으면 컴파일 에러가 발생

```java
public void popAll(Collection<? super E> dst) {
    while(!isEmpty()) {
        dst.add(pop());
    }
}
```
- popAll 메서드의 매개변수 타입은 E의 컬렉션이 아니라 E의 상위 타입인 Collection 이라고 선언
![](https://user-images.githubusercontent.com/5352548/90752914-efc80100-e312-11ea-9c4f-9e421823a118.png)

##PECS
- Producer-Extends-Consumer-Super...
- 메서드의 매개변수 타입이 생산자를 나타내면 <? extends T>를 사용, 소비자의 역할을 한다면 <? super T>를 사용
- pushAll 메서드를 살펴보면 매개변수 src은 stack이 사용할 인스턴스를 생산하므로 생산자(Producer) 역할
- popAll 메서드의 dst 매개변수는 stack의 원소들을 모두 소비하므로 소비자(Consumer) 역활

```java
//JAVA 9
public class Union {
    public static <E> Set<E> union(Set<? extends E> s1, Set<? extends E> s2) {
        Set<E> result = new HashSet<>(s1);
        result.addAll(s2);
        return result;
    }

    public static void main(String[] args) {
        Set<Double> doubleSet = Set.of(1.0, 2.1);
        Set<Integer> integerSet = Set.of(1, 2);
        Set<Number> unionSet = union(doubleSet, integerSet);
    }
}
```
- 메서드를 사용하는 main 메서드를 보면 와일드카드 타입을 전혀 신경쓰지 않아도 되고 생산자 와일드 카드

```java
// JAVA 8이전
public class Union {
    public static <E> Set<E> union(Set<? extends E> s1, Set<? extends E> s2) {
        Set<E> result = new HashSet<>(s1);
        result.addAll(s2);
        return result;
    }

    public static void main(String[] args) {
        Set<Double> doubleSet = new HashSet<>(Arrays.asList(1.0, 2.1));
        Set<Integer> integerSet = new HashSet<>(Arrays.asList(1, 2));
        Set<Number> unionSet = Union.<Number>union(doubleSet, integerSet);
    }
}
```
- 명시적으로 타입 인수를 지정 

```java
class RecursiveTypeBound {
    public static <E extends Comparable<E>> E max(Collection<E> collection) {
        if (collection.isEmpty()) {
            // Exception Handling
        }

        E result = null;
        for (E e : collection) {
            if (result == null || e.compareTo(result) > 0) {
                result = Objects.requireNonNull(e);
            }
        }
        return result;
    }
}

class Item28Test {
    public static void main(String[] args) {
        List<Integer> integerList = Arrays.asList(1, 3, 2);
        System.out.println(RecursiveTypeBound.max(integerList));
    }
}
```

```java
public static <E extends Comparable<? super E>> E max(Collection<? extends E> collection)
```
- 매개변수는 foreach 루프에서 E 인스턴스를 생산하는 Producer 이므로 매개변수 선언 부분은 extends 적용 
- Comparable 은 E 인스턴스를 소비하는 소비자이므로 super 적용

## 타입 매개변수 VS 와일드카드
```java
public static void swap(List<?> list, int i, int j) {
    list.set(i, list.set(j, list.get(i))); 
}
```
- 방금 꺼낸 원소를 리스트에 다시 넣을 수 없어서 에러가 발생하는데 그 이유는 `List<?>에는 null 외에는 어떤 값도 넣을 수 없기 때문
![](https://user-images.githubusercontent.com/5352548/90753661-d4a9c100-e313-11ea-884b-285b8eba85d1.png)

```java
class swapTest {
    public static <E> void typeArgSwap(List<E> list, int i, int j) {
        list.set(i, list.set(j, list.get(i)));
    }

    public static void wildcardSwap(List<?> list, int i, int j) {
        wildcardSwapHelper(list, i, j);
    }

    private static <E> void wildcardSwapHelper(List<E> list, int i, int j) {
        list.set(i, list.set(j, list.get(i)));
    }
}
```
- 비한정적 타입 매개변수라면 비한정적 와일드카드로 바꾸고, 한정적 타입 매개변수라면 한정적 와일드카드로 바꿔라
- 참고 : http://local.okjsp.pe.kr:8080/article/549764