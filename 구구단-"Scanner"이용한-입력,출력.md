## Scanner

* 입력
> "Scanner"라는 클래스를 이용해 숫자를 입력받았다.

* 출력
> 입력받은 숫자를 "System.out.println();"이용해 출력하였다.

* 소스코드
> "Scanner"클래스를 추가해서 이용하였다.
숫자를 입력하면, 그 숫자에  1~9를 곱해서 화면에 나오게 하였다.

```
package hello;

import java.util.Scanner;

public class 구구단3 {
	public static void main(String[] args) {
		Scanner scan = new Scanner(System.in);
		
		System.out.println(" 숫자를 입력하시오.");
		int input = scan.nextInt();
		System.out.println("ㅡㅡㅡㅡㅡㅡㅡㅡ");
		System.out.println(input * 1);
		System.out.println(input * 2);
		System.out.println(input * 3);
		System.out.println(input * 4);
		System.out.println(input * 5);
		System.out.println(input * 6);
		System.out.println(input * 7);
		System.out.println(input * 8);
		System.out.println(input * 9);

	}
	

}
```