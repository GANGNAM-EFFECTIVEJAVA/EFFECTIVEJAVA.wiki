# item-46 스트림에서는 부작용 없는 함수를 사용하라
#### 정리
    스트림은 하나의 API 가 아닌 함수형 프로그래밍에 기초한 패러다임이다.
    스트림 패러다임의 핵심은 계산을 일련의 변환으로 재구성하는 부분이다.
    각 변환 단계는 가능한 이전 단계의 결과를 받아 처리하는 순수 함수여야 한다.
    순수 함수란 다른 가변 상태를 참조하지 않고, 함수 스스로도 다른 상태를 변경하지 않는 함수다.
    
    흔히 사용하는 for-each 반복문과 비슷한 forEach 종단 연산을 객체를 변경하는데 사용할 때가 있는데,
    forEach 연산은 스트림 계산 결과를 보고할 때만 사용하고, 계산하는데는 사용하지 않는 것이 좋다.
    위에서 말한 순수 함수를 사용하라는 말에 어긋난다.
    
    수집기로는 Collectors 의 메서드 중 대표적으로 toList, toSet, toMap, groupingBy, joining 이 자주 사용된다.
    
    https://docs.oracle.com/javase/10/docs/api/java/util/stream/Collectors.html

```java
public class StreamParadigm {
    Map<String, Long> freq = new HashMap<>();

    private void notStreamCode() throws FileNotFoundException {
        File file = new File("");
        try (Stream<String> words = new Scanner(file).tokens()) {
            words.forEach(word -> freq.merge(word.toLowerCase(), 1L, Long::sum));
        }
    }

    private void notStreamCode_Refactor() throws FileNotFoundException {
        File file = new File("");
        try (Stream<String> words = new Scanner(file).tokens()) {
            freq = words
                    .collect(Collectors.groupingBy(String::toLowerCase, Collectors.counting()));
        }

    }

    private void getTopTenWord() {
        List<String> topTen = freq.keySet().stream()
                .sorted(Comparator.comparing(freq::get).reversed())
                .limit(10)
                .collect(Collectors.toList());
    }

    private void ListToMap() {
        List<Album> albumList = new ArrayList<>();
        Stream<Album> albums = albumList.stream();
        Map<Artist, Album> topHits = albums.collect(
                Collectors.toMap(Album::artist, a -> a, Collectors.maxBy(Album::sales))
        );
    }

}
```