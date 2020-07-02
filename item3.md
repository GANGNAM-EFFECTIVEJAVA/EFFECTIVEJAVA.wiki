# 아이템 03. private 생성자나 열거 타입으로 싱글턴임을 보증하라

## 싱글턴이란?
- 인스턴스를 오직 하나만 생성할 수 있는 클래스를 말한다.
- 전형적인 예
    - stateless 객체 - 함수
    - 객체 설계상 유일해야 하는 시스템 컴포넌트
- Mock 객체를 만들 수 없으므로 테스트가 어렵다는 단점이 있다.

## 싱글턴을 만드는 첫 번째 방법 - public static final 필드 방식의 싱글턴
```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    private Elvis() {...}
    
    public void leaveTheBuilding() {...}
}
```
```java
Elvis el = new Elvis(); // 불가능
Elvis el = Elvis.INSTANCE; //가능
Elvis el2 = Elvis.INSTANCE; // 가능
```
- private 생성자를 통해 객체를 생성한다.
    - public / protected 생성자가 없기 때문에 상속이 불가하고 따라서 시스템 내에 이 클래스의 객체는 하나 뿐임을 보장할 수 있다.
- 장점
    - 인스턴스가 final 이므로 해당 클래스가 싱글턴임이 API에 확실히 드러난다.
    - 간결함
- 하지만, 구멍이 있다.
    - 리플렉션 API 의 AccessibleObject.setAccessible 메서드를 사용해 private 생성자를 호출할 수 있다.
    - 이러한 단점을 해결하려면 생성자를 수정하여 두 번째 객체가 생성되려 할 때 예외를 던지면 된다.<br/>
```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();
    
    static int count = 0;
    
    private Elvis() {
        count++;
        if(count>1) {
            throw new ...
        }
    }
}

```

## 싱글턴을 만드는 두 번째 방법 - 정적 팩터리 메서드를 public static 멤버로 제공한다.<br/>
```java
public class Elvis {
    public static final Elvis INSTANCE = new Elvis();

    private Elvis() {...}
    
    public static Elvis getInstance() {return INSTANCE;}
    
    public void leaveTheBuilding() {...}
}
Elvis el = Elvis.getInstance();
```
- public 정적 메서드인 getInstance 를 통해 항상 같은 인스턴스를 반환받을 수 있다.
- 장점
    - API를 바꾸지 않고도 싱글턴이 아니게 변경할 수 있다.
    - 원한다면 정적 팩터리를 제네릭 싱글턴 팩터리로 만들 수 있다. - 아이템 30 참조
    - 정적 팩터리의 메서드 참조를 공급자 (supplier) 로 사용할 수 있다. - 아이템 43, 44 참조

## 싱글턴 객체의 직렬화와 역 직렬화
- 만약 직렬화의 대상이 될 가능성이 있는 객체라면
    - Serializable 구현
    - 모든 인스턴스 필드를 transient로 선언
    - readResolve 메서드를 제공한다.
- 위와 같은 방법을 사용하면 직렬화 → 역직렬화를 했을 때 새로운 인스턴스가 생성되는 것을 막을 수 있다.<br/>
```java
private static final transient Elvis INSTANCE = new Elvis();

private Object readResolve() {
    return INSTANCE;
}
```

## 싱글턴을 만드는 세 번째 방법 - 원소가 하나인 열거 타입 ( enum )<br/>
```java
public enum  Elvis {
    INSTANCE; //인스턴스는 하나만 만 들 수 있음
    
    public String getName() {
        return "sunyoung"
    }
}
```
- 장점
    - public 필드 방식과 비슷하지만 더 간결하다.
    - 위 두 방식과 달리 추가 노력 없이 직렬화할 수 있다.
    - 리플렉션 공격에 대해서도 제 2의 인스턴스가 생기는 일을 완벽히 막아준다.
- 단점
    - 만들려는 싱글턴이 enum 외의 다른 클래스를 상속해야 한다면 이 방법은 사용할 수 없다.
  







