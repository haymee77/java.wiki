#### String(문자열)

- 자바에서는 문자열을 클래스, 즉 객체로 취급
- java.lang 패키지에 들어있음
- String 객체는 인스턴스 생성 시 클래스 중 유일하게 변수와 동일한 방법을 사용할 수 있음
- String은 Value 변경이 안됨, 한 번 선언 후 변경 시 새로운 메모리에 생성(데이터 메모리의 제한이 없는 String의 특성 상 선언할 때 마다 새로운 메모리에 할당함..)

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
lastIndexOf() - 문자열의 끝에서부터 특정 문자나 문자열의 위치를 찾는 메소드로 찾지 못하면 -1을 리턴

boolean isEmpty() - 문자열이 비어있는지 여부
int length() - 문자열의 길이
String replace(char oldChar, char newChar) - 문자열에서 oldChar를 newChar로 변환
String replaceAll(String regex, String replacement) - regex 패턴에 해당하는 문자를 replacement로 변환
String[] split(String regex) - regex 기준으로 문자열배열 리턴
boolean startsWith(string prefix) - prefix로 시작하는지 여부
String substring(int beginIndex) - 문자열을 beginIndex부터 끝까지 잘라서 리턴
String substring(int beginIndex, int endIndex) - beginIndex부터 endIndex까지
String toLowerCase()

static String valueOf(Obj obj) - 매개변수의 데이터를 문자열로 변환
```java
// 데이터를 문자열로 변환하는 방법 1
String str1 = String.valueOf(123);

// 데이터를 문자열로 변환하는 방법 2
String str2 = 123 + "";

// 방법 1이 속도가 더 빠름.. 왜?
```

### StringBuffer와 StringBuilder
- 변경이 자주 일어나는 문자열을 위한 클래스
- 두 클래스는 사용법이 동일함
- StringBuffer는 Thread-safe 함
- StringBuilder는 Thread-safe 하지 않음(thread를 사용하지 않을 때 사용, 속도가 빠름)
- 메모리 효율이 강조되는 프로그램이나 문자열 변화가 자주 일어나는 경우에만 사용

#### StringBuilder/StringBuffer의 주요 메서드
StringBuilder/StringBuffer append(모든 종류의 데이터) : 맨 뒤에 덧붙임  
StringBuilder/StringBuffer delete(int start, int end) : start 부터 end 까지 삭제  
StringBuilder/StringBuffer deleteCharAt(int index) : index 의 문자 삭제  
StringBuilder/StringBuffer insert(int offset, 모든 종류의 데이터) : offset 부터 덧붙임  
StringBuilder/StringBuffer reverse() : 문자열 거꾸로 뒤집음  
String toString() : StringBuilder/StringBuffer를 String으로 변환하여 리턴  