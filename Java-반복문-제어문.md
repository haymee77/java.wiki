### 프로그램 흐름의 제어
- 기본적으로 프로그램은 위에서 아래로, 왼쪽에서 오른쪽으로 실행
- 경우에 따라 특정 부분은 건너뛰거나, 반복해서 실행해야 하는 경우가 있음
- 실행문이 한 줄 일 경우 중괄호 생략 가능

### 분기문/제어문
- 조건에 따라 실행을 다르게 함
- if, switch, 삼항(조건)연산자
- 모든 분기문/제어문은 if로 대체 가능

#### if문
- 조건을 주어 조건이 참인 경우 실행문을 실행함, 제어문으로 여러개의 조건을 줄 수 있음
- else 문이 없을 경우 조건에 따라 실행을 전혀 안 할 수도 있음
- else 문이 있을 경우 반드시 하나의 실행문을 실행

```java
class IfBasic
{
	public static void main(String args[])
	{
		int num = 10;

		// num 이 0보다 크면
		if (num > 0) {

			System.out.println("num은 0보다 크다");	

		}

		// num 이 짝수이면
		if (num % 2 == 0) {

			System.out.println("num은 짝수");		

		// num 이 홀수이면
		} else {

			System.out.println("num은 홀수");

		}

		num = 120;

		// num 이 0보다 작으면
		if (num < 0) {

			System.out.println("0 미만");

		// num 이 0보다 크거나 같으면
		} else {
			
			// num 이 100보다 작으면
			if (num < 100) {
				System.out.println("0 이상 100 미만");

			// num 이 100보다 크면
			} else {
				System.out.println("100 이상");
			}
		}
	}
}
```
#### 삼항연산자
- if문을 간단하게 대치할 수 있는 연산자
- 실행문은 반드시 숫자값이어야 하며, 하나만 가능
- 문법
```java
(condition) ? true : false;

// 예제
class CondOp
{
	public static void main(String[] args) {
		int num1 = 50, num2 = 100;
		int big, diff;

		// num1 이 num2 보다 크면 num1을, 작으면 num2를 big 변수에 넣어라.
		big = (num1 > num2) ? num1 : num2;
		System.out.println("더 큰 놈: " + big);

		// num1 이 num2 보다 크면 num1 에서 num2 를 뺀 값을, 
		// 작으면 num2 에서 num1 을 뺀 값을 big 변수에 넣어라.
		diff = (num1 > num2) ? num1 - num2 : num2 - num1;
		System.out.println("차: " + diff);

	}
}
```
#### switch 문
- 조건이 아닌 특정값을 이용하여 값에 따라 실행문을 지정할 수 있는 분기문
- default문은 if문의 else 와 비슷한 기능을 하여 모든 case 가 false 이면 처리되는 실행문
- case 중 하나에 걸리면 break를 만날 때 까지 계속 실행됨
- case를 한 줄에 여러 개 사용할 수 있음
- 문법
```java
switch (n) {
    case n1 :
        // action
        break;
    case n2 :
        // action
        break;
    case n3 :
        // action    
        break;
    defalut :
        // action
        break;
}

// 예제
class SwitchBasic {
	public static void main(String[] args) {
		int num = 2;

		switch (num) {
			case 1:
				System.out.println("1st");
				break;

			case 2:
				System.out.println("2nd");
				break;

			case 3:
				System.out.println("3rd");
				break;

			case 4:
				System.out.println("4th");
				break;

			default:
				System.out.println("default");		
		}

        // JDK 1.7 이상에서는 문자열도 switch 문에서 사용 가능
        String str = "abc";

        switch (str) {
            case "aaa":
                System.out.println("case aaa");
                break;
            case "bbb":
                System.out.println("case bbb");
                break;
            case "abc":
                System.out.println("case abc");
                break;
            default:
                System.out.println("case default");
                break;
        }
    }
}
```

### 반복문
- 특정 조건에 따라 실행문(들)을 반복하여 실행시키는 제어문
- for, while, do~while 3가지 존재
- 반복 횟수를 아는 경우 for문, 모르는 경우 while/do~while문 사용
- 반복문을 빠져나올 조건이 완벽한지 항상 확인해야 함

#### for문
- 숫자값을 지정하여 그 숫자가 특정 숫자가 될 때 까지 반복하는 반복문
- for문 안에서 변수를 선언하여 사용할 수 있음
- 배열이나 컬렉션 등의 기능에서 주로 사용
- 문법
```java
for (변수 선언 및 초기화; 조건; 증감식) {
    // 실행문
}

// 예제
class ForBasic
{
	public static void main(String[] args) {
		// int형 변수 i에 1을 넣고 i가 5보다 작거나 같으면 실행문을 실행하고,
		// i를 1증가시킴(변수선언 및 초기화 -> 조건 -> 실행 -> 증감식 -> 조건 -> 실행 -> 증감식 -> ...
		// for문에서 선언한 변수는 for문이 종료되면 소멸됨
		for (int i = 1; i <= 5; i++) {

			System.out.println("i : " + i);
		}	
	}
}
```

#### while문
- 조건을 주고, 그 조건이 참인 동안 루프를 돌면서 실행되는 반복문
- DB데이터에 대한 처리에 주로 사용됨
- 문법

```java
while (조건) {
    // 실행문;
    // 조건변화식;
}
```

#### do~while문
- 조건을 주고, 그 조건이 참인 동안 루프를 돌면서 실행되는 반복문
- DB데이터에 대한 처리에 주로 사용됨
- 실행문을 먼저 실행 후 조건 판단, 따라서 최소 1행은 실행됨
- 문법

```java
do {
    // 실행문;
    // 조건변화식;
} while (조건식);
```

#### break 키워드
- 현재 속해있는 루프문의 실행을 멈추고 바로 빠져나옴
- 루프문의 강제종료 명령어

```java
// 예
class BreakBasic 
{
	public static void main(String[] args) {
		int num = 1;
		boolean search = false;

		// 5와 7의 최소 공배수
		while (num < 100) {
			if (num % 5 == 0 && num % 7 == 0) {
				search = true;
				break;
			}
			num++;
		}

		if (search) {
			System.out.println("찾는 정수: " + num);
		} else {
			System.out.println("찾지 못했습니다.");
		}

	}
}
```

#### continue 키워드
- 실행되는 순간 continue보다 아래쪽 실행문은 실행하지 않고, 루프문의 조건으로 올라감
- 루프를 모두 돌지만, 모든 실행문을 실행하지는 않음