### 메소드(Method)
- 다른 언어들에서는 보통 함수(function)라고 하는 기능의 집합
- 클래스가 할 수 있는 일들을 정의해 놓은 것
- 메소드는 호출되었을 때 실행됨
- 실행 후 리턴값이 있으면 호출한 곳으로 돌아가고, 없으면 호출된 곳 다음줄로 이동
- main 메소드는 JVM에서 호출되며 제일 먼저 실행되고 main메소드 종료 시 프로그램 종료
- 일반적으로 프로그램당 하나의 main()메소드가 존재
- 문법
```java
// [접근제어지시자] [static] return-type method-name ([parameter(s)]) {}
// 접근제어지시자: 메소드에 접근할 수 있는 권한 설정 public, protected, private
// static : 클래스멤버 여부를 지정하거나, main() 메소드가 있는 클래스에서는 항상 붙여야 함
// 리턴타입 : 메소드의 실행결과를 리턴할 것인지 여부와 리턴할 경우 리턴값의 데이터 타입을 지정 - (void)
// 메소드명 : 변수와 동일한 방법으로 이름을 지음
// getter method: get~()
// setter method: set~()

class MethodDefAdd 
{
	public static void main(String[] args) 
	{
		System.out.println("Program Start");
		hiEveryone(12);
		hiEveryone(33);
		System.out.println("Program Exit");
	}

	public static void hiEveryone(int num)
	{
		System.out.println("Still too hot.");
		System.out.println("I'm " + num + " years old.");
	}
}

### return 키워드
- 리턴값이 있는 메소드: 특정 값을 메소드를 호출한 곳으로 리턴
- 리턴값이 없는 메소드: 메소드를 강제로 종료
```
