# 아이템 01. 생성자 대신 정적 패토리 메서드를 고려하라

클래스의 인스턴스를 얻는 전통적인 수단은 public 생성자이다. 그 외에 기법이 하나 더 있다. 정적 팩토리 메서드(static factory method)이다.
boolean 기본 타입의 박싱 클래스(boxed class)
```java
// boolean 값을 받아 Boolean 객체 참조로 변환
public static Boolean valueOf(boolean b) {
    return b ? Boolean.TRUE : Boolean.FALSE;
}
```

## 정적 팩터리 메서드에 흔히 사용하는 명명 방식들
`from` `of` `valueOf` `getInstance` `newInstance` `getType` `newType` `type`
- Date d = Date.from(instant);
```java
Instant instant = Instant.now();
Date date = Date.from(instant);
System.out.println(date);
```
- Set<Rank> faceCards = EnumSet.of(JACK, QUEEN, KING);
```java
enum days {
   SUNDAY, MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY
}
------------------------------------------------------------
Set<days> set = EnumSet.of(days.TUESDAY, days.WEDNESDAY);

Iterator<days> iter = set.iterator();
while (iter.hasNext())
   System.out.println(iter.next());
```
- BigInteger prime = BigInteger.valueOf(Integer.MAX_VALUE);
```java

```
- StackWalker luke = StackWalker.getInstance(options);
```java
Calendar mycal1 = Calendar.getInstance();
Calendar mycal2 = Calendar.getInstance();
mycal2.set(1996, 9 , 23);
System.out.println("mycal1 :" + mycal1.getTime());
System.out.println("mycal2 :" + mycal2.getTime());
if(mycal1.equals(mycal2))
{
    System.out.println("두개 인스턴스는 동일합니다.");
}
else{
    System.out.println("두개 인스턴스는 같지 않습니다.");
}
```
- Object newArray = Array.newInstance(classObject, arrayLen);
```java
String[][] strarr = (String[][]) Array.newInstance(String.class, 2,2);

Array.set(strarr[0], 0, "javaTpoint");
Array.set(strarr[1], 1, ".Net");

System.out.println("Array[0][0] = " + Array.get(strarr[0], 0));
System.out.println("Array[1][1] = " + Array.get(strarr[1], 1));
```
- FileStore fs = Files.getFileStore(path);
```java

Path path= Paths.get("D:\\effectivejava.txt");

try {

    FileStore fs
            = Files.getFileStore(path);

    System.out.println("드라이버명: " + fs.name());
    System.out.println("파일시스템: " + fs.type());
    System.out.println("전체 공간: \t\t" + fs.getTotalSpace() + " 바이트");
    System.out.println("사용 중인 공간: \t" + (fs.getTotalSpace() - fs.getUnallocatedSpace()) + " 바이트");
    System.out.println("사용 가능한 공간: \t" + fs.getUsableSpace() + " 바이트");

}
catch (IOException e) {
    e.printStackTrace();
}
```
- BufferedReader br = Files.newBufferedReader(path);
```java

```
- List<Complaint> litany = Collections.list(legacyLitany);
```java

```
 


## 장점과 단점

### 장점 1. 이름을 가질 수 있다.
```java
//"값이 소수인 Biginteger를 반환한다"는 의미를 더 잘 설명할 것 같은지 생각해보자.
BigInteger bi1 = new BigInteger(10, new Random());
BigInteger bi2 = BigInteger.probablePrime(10, new Random());

System.out.println("bi1 = " + bi1);
System.out.println("bi2 = " + bi2);
//요약, 한 클래스에 시그니처가 같은 생성자가 여러 개 필요할 것 같으면，
//생성자를 정적 팩터리 메서드로 바꾸고 각각의 차이를 잘 드러내는 이름을 지어주자.
```

### 장점 2. 호출될 때마다 인스턴스를 새로 생성하지는 않아도 된다.
```java
//대표적인예 - 객체를 아예 생성하지 않는다.
Boolean.valueOf(Boolean.FALSE)

//아마 아래는 객체를 생성하는데 위에는 생성하지 않는것 같다...
//new Boolean(Boolean.TRUE)
```
반복되는 요청에 같은 객체를 반환하는 식으로 인스턴스를 살아 있게 할지를 철저히 통제할 수 있다. (=instance-controlled class)
이로써 싱글턴(아이템 3 참고)으로 만들 수도, 인스턴스화 불가(noninstantiable, 아이템 4 참고)로 만들 수도 있다. 또한 불변 값 클래스에서 동치인 인스턴스가 단 하나뿐임을 보장할 수 있다(아이템 17 참고). 인스턴스 통제는 플라이웨이트 패턴의 근간이 되며, 열거 타입(아이템 34 참조)은 인스턴스가 하나만 만들어짐을 보장한다.

### 장점 3. 반환 타입의 하위 타입 객체를 반환할 수 있는 능력이 있다.
- 반환할 객체의 클래스를 자유롭게 선택할 수 있게 하는 '엄청난 유연성'을 준다.
- API를 만들 때, 이 유연성을 응용하면 **구현 클래스를 공개하지 않고**도 그 객체를 반환할 수 있어 **API를 작게 유지**할 수 있다. 인터페이스 기반 프레임워크 (아이템 20)를 만드는 핵심 기술이다.
- 자바 8 전에는 인터페이스에 정적 메서드를 선언할 수 없었다. 그렇기 때문에 이름이 Type인 인터페이스를 반환하는 정적 메서드가 필요하면, Types라는 (인스턴스화 불가인) 동반 클래스(companion class)를 만들어 그 안에 정의하는 것이 관례였다.
```java
//자바 8 이전
interface 인터페이스명{
   static 메소드명(); //정적 메소드 불가
}

class 동반클래스명{
   //인터페이스 필요한 정적메소드를 정의
}
```
- 자바 8부터는 인터페이스가 정적 메서드를 가질 수 없다는 제한이 풀렸다.

### 장점 4. 입력 매개변수에 따라 매번 다른 클래스의 객체를 반환할 수 있다.
- 반환 타입의 하위 타입이기만 하면 어떤 클래스의 객체를 반환하든 상관없다.
- 가령 EnumSet 클래스(아이템 36)는 public 생성자 없이 오직 정적 팩터리만 제공하는데, OperJDK에서는 원소의 수에 따라 두 가지 하위 클래스 중 하나의 인스턴스를 반환한다. (대다수에 해당하는) 원소가 64개 이하면 원소들을 long변수 하나로 관리하는 RegularEnumSet의 인스턴스를, 65개 이상이면 long 배열로 관리하는 JumboEnumSet의 인스턴스를 반환한다.
```java
//인터넷 팩토리 패턴 참고하였슴..
public static void main(String[] args) {	
      ShapeFactory shapeFactory = new ShapeFactory();

      Shape shape1 = shapeFactory.getShape("CIRCLE");
      shape1.draw();

      Shape shape2 = shapeFactory.getShape("RECTANGLE");
      shape2.draw();

      Shape shape3 = shapeFactory.getShape("SQUARE");
      shape3.draw();
}
------------------------------------------
public class ShapeFactory {
	
   public Shape getShape(String shapeType){
      if(shapeType == null){
         return null;
      }		
      if(shapeType.equalsIgnoreCase("CIRCLE")){
         return new Circle();
         
      } else if(shapeType.equalsIgnoreCase("RECTANGLE")){
         return new Rectangle();
         
      } else if(shapeType.equalsIgnoreCase("SQUARE")){
         return new Square();
      }
      
      return null;
   }
}
------------------------------------------
public interface Shape {
	void draw();
}
------------------------------------------
//동그라미
public class Circle implements Shape{
	@Override
	public void draw() {
		System.out.println("동그라미를 그린다...");
	}
}
//직사각형
public class Rectangle implements Shape{
	@Override
	public void draw() {
		System.out.println("직사각형를 그린다...");
	}
}
```

### 장점 5. 정적 팩터리 메서드를 작성하는 시점에는 반환할 객체의 클래스가 존재하지 않아도 된다.
- 서비스 제공자 프레임워크([service provider framework](https://www.baeldung.com/java-spi))를 만드는 근간이 된다. 
- 예를 들어, JDBC가 있고, 구현체들을 클라이언트에 제공하는 역할을 프레임워크가 통제하여，클라이언트를 구현체로부터 분리해준다.


### 단점
- 상속을 하려면 public이나 protected 생성자가 필요하니 정적 팩터리 메서드만 제공하면 하위 클래스를 만들 수 없다. 
- 정적 팩터리 메서드는 프로그래머가 찾기 어렵다.
  - 생성자처럼 API설명에 명확히 드러나지 않으니, 사용자는 정적 팩터리 메서드 방식 클래스를 인스턴스화할 방법을 알아내야 한다.

## 요약
- 정적 팩터리 메서드와 public 생성자는 각자의 쓰임새가 있으니, 상대적인 장단점을 이해하고 사용하는 것이 좋다. 
- 그런데... 정적 팩터리를 사용하는 게 유리한 경우가 더 많으므로 무작정 public 생성자를 제공하던 습관이 있다면 고치자.








































