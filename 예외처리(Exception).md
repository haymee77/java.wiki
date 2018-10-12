### 예외처리

- 실행문들을 중간에 끊어짐 없이 한 번에 입력할 수 있음
- 예외 발생시 처리해야 할 실행문들을 모아서 작업하므로 가독성이 높음
- 하나의 try에 여러개의 catch문이 들어갈 수 있음
- catch 문을 여러개 사용할 경우 하위클래스 순으로 선언해야 함
- (Exception 클래스는 마지막에 사용해야 함)

```java
// Exception Sample
public class FinallyTest {

    public static void main(String[] args) {
        boolean divOK = divider(4, 2);
        
        if (divOK) {
            System.out.println("Divide Success");
        } else {
            System.out.println("Divide Failed");
        }
        
        divOK = divider(4, 0);
        
        if (divOK) {
            System.out.println("Divide Success");
        } else {
            System.out.println("Divide Failed");
        }
    }
    
    public static boolean divider(int n1, int n2) {
        try {
            int result = n1 / n2;
            System.out.println("Result divided: " + result);
            
            return true;
        } catch (Exception e) {
            System.out.println(e.getMessage());
            return false;
        } finally {
            System.out.println("Finally..");
        }
    }
}

```

#### finally
- 예외 발생 여부와 상관없이 실행되는 영역

#### 사용자 Exception Handler
- Exception 클래스를 상속받아 예외처리를 사용자화할 수 있음
