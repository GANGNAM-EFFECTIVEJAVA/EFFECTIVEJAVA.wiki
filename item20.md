# 아이템 20. 추상 클래스보다는 인터페이스를 우선하라

## 인터페이스와 추상 클래스
- 자바가 제공하는 다중 구현 메커니즘은 인터페이스와 추상 클래스 두 가지
    - 인터페이스(interface) : 다중 상속, 구현하는 모든 클래스에 대해 특정한 메서드가 반드시 존재하도록 강제하는 역할
    - 추상클래스(abstract) : 단일 상속, 동일한 부모를 가지는 클래스를 묶는 개념으로 상속을 받아서 기능을 확장시키는 것이 목적
    
## 인터페이스의 장점
- 다중 상속 가능
- 기존 클래스에도 손쉽게 새로운 인터페이스를 구현해 넣을 수 있다.
- 인터페이스는 믹스인(mixin) 정의에 안성맞춤 
- 인터페이스로는 계층 구조가 없는 타입 프레임 워크를 만들 수 있다.

![추상클래스](https://user-images.githubusercontent.com/5352548/87653008-e4bc0700-c78f-11ea-9de1-73f0b0a39f9d.png)   

![인터페이스](https://user-images.githubusercontent.com/5352548/87652992-dc63cc00-c78f-11ea-889b-fbb5bec6aebf.png)

- 래퍼 클래스 관용구와 함께 사용하면 인터페이스는 기능을 향상 시키는 안전하고 강력한 수단이 된다. (Item.18참고)
    - 타입을 추상클래스로 정의했을 때 : 기능 추가 방법은 상속뿐이다. -> 활용도가 떨어지고 쉽게 깨진다
    
## 인터페이스의 디폴트 메서드 제약
- 디폴트 메서드를 제공할 때는 @implSpec 을 붙여 문서화
- equals와 hashCode는 디폴트 메서드로 정의하면 안된다.
- 인터페이스는 인스턴스 변수를 가질 수 없다.
    - 즉 인터페이스에 선언된 모든 메서드는 public이고 abstract이다.
    - 또한 인터페이스에 선언된 모든 필드(영역)는 public이고 static이며 final이다.

![](https://user-images.githubusercontent.com/5352548/87653949-3b761080-c791-11ea-919d-16fe2ea88d16.png)

## 골격 구현을 사용해 완성한 구체 클래스
- 인터페이스(타입+디폴트 메서드) + 골격구현 클래스(나머지 메서드 까지 구현)
- 템플릿 메서드 패턴
    - 인터페이스와 추상 골격 구현(skeletal implement) 클래스를 함께 제공하는 방법
    - 인터페이스로는 타입을 정의하고 필요에 따라 디폴트 메서드 제공
    - 골격 구현 클래스는 나머지 메서드들 구현
    - 관례상 이름은 AbstractInterface
- 추상 클래스처럼 구현을 도와주는 동시에, 추상클래스로 타입을 정의할 때 따라오는 심각한 제약에서 자유롭다.
```java
package .interfaces;

import java.util.AbstractList;
import java.util.Collections;
import java.util.List;
import java.util.Objects;

// 코드 20-1 골격 구현을 사용해 완성한 구체 클래스 (133쪽)
public class IntArrays {
    static List<Integer> intArrayAsList(int[] a) {
        Objects.requireNonNull(a);

        // 다이아몬드 연산자를 이렇게 사용하는 건 자바 9부터 가능하다.
        // 더 낮은 버전을 사용한다면 <Integer>로 수정하자.
        return new AbstractList<Integer>() {
            @Override
            public Integer get(int i) {
                return a[i];  // 오토박싱(아이템 6)
            }

            @Override
            public Integer set(int i, Integer val) {
                int oldVal = a[i];
                a[i] = val;     // 오토언박싱
                return oldVal;  // 오토박싱
            }

            @Override
            public int size() {
                return a.length;
            }
        };
    }

    public static void main(String[] args) {
        int[] a = new int[10];
        for (int i = 0; i < a.length; i++)
            a[i] = i;

        List<Integer> list = intArrayAsList(a);
        Collections.shuffle(list);
        System.out.println(list);
    }
}
```
- 골격 구현 클래스를 우회적으로 이용하는 방식
```java
public interface Vending {
    void start();
    void chooseProduct();
    void stop();
    void process();
}

public abstract class AbstractVending implements Vending {
    @Override
    public void start() {
        System.out.println("vending start");
    }

    @Override
    public void stop() {
        System.out.println("stop vending");
    }

    @Override
    public void process() {
        start();
        chooseProduct();
        stop();
    }
}

public class VendingManufacturer {
    public void printManufacturerName() {
        System.out.println("Made By JavaBom");
    }
}

public class SnackVending extends VendingManufacturer implements Vending {
    InnerAbstractVending innerAbstractVending = new InnerAbstractVending();

    @Override
    public void start() {
        innerAbstractVending.start();
    }

    @Override
    public void chooseProduct() {
        innerAbstractVending.chooseProduct();
    }

    @Override
    public void stop() {
        innerAbstractVending.stop();
    }

    @Override
    public void process() {
        printManufacturerName();
        innerAbstractVending.process();
    }

    private class InnerAbstractVending extends AbstractVending {

        @Override
        public void chooseProduct() {
            System.out.println("choose product");
            System.out.println("chocolate");
            System.out.println("cracker");
        }
    }
}
```

## 정리
- 일반적으로 다중 구현용 타입으로는 인터페이스가 가장 적합하다.
- 복잡한 인터페이스라면 구현하는 수고를 덜어주는 골격 구현을 함께 제공하는 방법을 꼭 고려해보자.
- 골격 구현은 ‘가능한 한’ 인터페이스의 디폴트 메서드로 제공하여 그 인터페이스를 구현한 모든 곳에서 활용하도록 하는 것이 좋다.
- ‘가능한 한’이라고 한 이유는, 인터페이스에 걸려 있는 구현상의 제약 때문에 골격 구현을 추상 클래스로 제공하는 경우가 더 흔하기 때문이다.