### Generics(제너릭)

- 자료형의 제한을 지정하는 기능
- jdk1.5에서 추가된 기능

#### 사용법
1. 클래스에서 사용
class 클래스명<Generic Parameter> { ... }

2. 메소드에서 사용
접근제어지시자 <Generic Parameter> 리턴타입 메소드명(Params) { ... }
- 메소드 호출 시 Generic 에 사용할 자료형(클래스)을 지정하여 작업
  예) shower.<Aa>showInstType(aa);
- 메소드 호출 시 자료형을 생략해도 작업 가능
  예) shower.showInstType(aa);
- 기본적으로 Generic 메소드 내에서는 Generic으로 선언된 참조변수를 통해 Object 클래스에
  정의된 메소드만 사용 가능
- Generic 자료형에 extends 키워드를 이용하여 필요한 클래스나 인터페이스를 상속받으면 상속받은
  클래스/인터페이스의 메소드도 사용 가능