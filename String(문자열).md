#### String(문자열)

- 자바에서는 문자열을 클래스, 즉 객체로 취급
- java.lang 패키지에 들어있음
- String 객체는 인스턴스 생성 시 클래스 중 유일하게 변수와 동일한 방법을 사용할 수 있음

```java
// 예) 일반적인 방법
String str = new String("abc");

// 예) String만 가능한 방법
String str = "abc";
```

#### String의 주요 메소드
char charAt(int index) - 지정된 index의 한 글자 리턴
int compareTo(String, anotherString) - 두 개의 문자열 비교, 같으면 0, 다르면 양수 또는 음수 리턴
boolean endWith(String suffix) - suffix 로 끝나는지 검사
boolean equals(Object anObject) - 두 문자열 비교하여 같으면 true, 다르면 false 리턴

indexOf() - 문자열에서 특정 문자 또는 문자열의 시작 위치값, 없으면 (-1) 리턴
int indexOf(int ch) - 문자열에서 특정 문자(ch)를 찾아 index 리턴
int indexOf(int ch, int fromIndex) - fromIndex부터 ch를 찾아 index 리턴
int indexOf(String str) - 문자열에서 문자열(str)을 찾아 index 리턴
int indexOf(String str, int fromIndex) - fromIndex부터 문자열(str) 찾아 index 리턴
