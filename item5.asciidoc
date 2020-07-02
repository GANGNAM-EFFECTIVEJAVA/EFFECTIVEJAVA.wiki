자원을 직접 명시하지 말고 의존 객체 주입을 사용하라

코드 5-1 정적 유틸리티를잘못 사용한 예 - 유연하지 않고 테스트하기 어렵다.
public classs SpellChecker {
    private static final Lexicon dictionary = ...;

    private SpellCheck() {} // 객체 생성 방지

    public static boolean isValid(String word) { ... }
    public static List<String> suggestions(String typo) { .... }
}

싱글턴(아이템 3)으로 구현하는 경우도 흔하다.
코드 5-2 싱글턴을 잘못 사용한 예
public classs SpellChecker {
    private final Lexicon dictionary = ...;

    private SpellCheck(...) {} // 객체 생성 방지
    public static SpellChecker INSTANCE = new SpellChecker(...);

    public boolean isValid(String word) { ... }
    public List<String> suggestions(String typo) { .... }
}

단 하나의 사전만 사용하는건 문제. 실전에서는 어휘용 사전을 별도로 두기도 한다.
dictionary 필드에서 final 한정자를 제거하고 다른 사전으로 교체하는 메소드를 추가
할수 있지만 오류를 내기 쉬우므로 사용하는 자원에 따라 동작이 달라지는 클래스에는
정적 유틸리티 클래스나 싱글턴 방식이 적합하지 않다.

코드 5-3 의존 객체 주입은 유연성과 테스트 용이성을 높여준다.

public classs SpellChecker {
    private final Lexicon dictionary;

    public SpellCheck(Lexicon dictionary) {
        this.dictionary = Objects.requireNonNull(dictionary);
    }

    public boolean isValid(String word) { ... }
    public List<String> suggestions(String typo) { .... }
}

스프링 같은 의존 객체 주입 프레임워크를 사용하면 이런점을 해소할 수 있다.

*핵심정리*
클래스가 내부적으로 하나 이상의 자원에 의존하고, 그 자원의 클래스 동작에
영향을 준다면 싱글턴과 정적 유틸리티 클래스는 사용하지 않는 것이 좋다.
이 자원들을 클래스가 직접 만들게 해서도 안 된다. 대신 필요한 자원을 생성자에
넘겨주자. 의존 객체 주입이라 하는 이 기법은 클래스의 유연성, 재사용성, 테스트
용이성을 개선해준다.


