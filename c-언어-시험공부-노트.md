```
#include <stdio.h>

int main()
{
    printf("정수 입력:");
    int n;
    scanf_s("%d", &n);
    printf("정수: %d\n", n);
}
```
```
라인별 설명:
1. #include <stdio.h>
stdio.h는 Standard Input Output Header의 줄임말로, printf, scanf 같은 입출력 함수를 쓰기 위해 꼭 필요해요.

2. int main() { ... }
C 프로그램이 시작하는 메인 함수예요.

여기서부터 실행이 시작돼요.

3. printf("정수 입력:");
화면에 "정수 입력:"이라는 글자를 출력해요.

사용자에게 정수를 입력하라고 알려주는 메시지죠.

4. int n;
정수형 변수 n을 선언해요.

사용자가 입력한 값을 여기에 저장할 거예요.

5. scanf_s("%d", &n);
사용자로부터 정수를 입력받아서 n에 저장해요.

%d는 정수를 입력받겠다는 뜻이에요.

&n은 n의 주소를 넘기는 거예요. (scanf는 입력받은 값을 변수에 넣어주려면 주소가 필요해요.)

scanf_s는 보안 강화 버전이에요. Visual Studio 같은 일부 컴파일러에서 권장하는 방식이에요.

scanf랑 거의 똑같지만, 문자열 입력 시 추가 인자(버퍼 크기)가 필요해요. 정수일 땐 추가 인자 없이도 사용 가능해요.

6. printf("정수: %d\n", n);
입력받은 정수 n을 화면에 출력해요.

예를 들어 사용자가 25를 입력했다면 출력은:

정수: 25

```

```

#include <stdio.h>

int main()
{
    printf("ABC 100\n");
    printf("ABC %d\n", 100);
    printf("ABC %d %d\n", 100, 200);
    printf("ABC %d %g\n", 100, 200.12);
}
```
```
라인별 해석:
1. #include <stdio.h>
표준 입출력 함수들을 사용하기 위해 stdio.h 헤더파일을 포함해요.

2. printf("ABC 100\n");
문자열 "ABC 100"을 그대로 출력해요.

\n은 줄 바꿈을 의미해요.

출력 결과:


ABC 100

3. printf("ABC %d\n", 100);
%d는 정수 (decimal)를 출력하는 포맷 문자예요.

100이라는 정수가 %d 자리에 들어가서 출력돼요.

출력 결과:

ABC 100

4. printf("ABC %d %d\n", 100, 200);
두 개의 %d가 있으니까, 정수 2개를 차례로 출력해요.

첫 번째 %d에 100, 두 번째 %d에 200이 들어가요.

출력 결과:


ABC 100 200

5. printf("ABC %d %g\n", 100, 200.12);
%d: 정수

%g: 실수를 간단하게 출력할 때 쓰는 포맷 문자예요. (%f보다 깔끔하게 표현)

100은 정수로 출력, 200.12는 실수로 출력돼요.

출력 결과:

ABC 100 200.12

전체 출력 결과:

ABC 100
ABC 100
ABC 100 200
ABC 100 200.12
```
```
#include <stdio.h>
int main()
{
	printf("ABC %d %d\n", 100, 200);
	printf("ABC %d %d\n", 100, 200);
	printf("ABC %d %d\n", 100, 200);
	printf("ABC %d %d\n", 100, 200);
	printf("ABC %d %d\n", 100, 200); // 정수 100과 200을 그대로 출력하는 코드예요
	int a = 100;
	int b = 200;  // 변수 a에는 100, b에는 200을 저장해요.
	printf("ABC %d %d\n", a, b); // 변수 a, b의 값을 출력해요. 위에서 100, 200으로 저장했으니까
	a = 1500;                    // 변수 a의 값을 1500으로 변경했어요 이제 a = 1500, b = 200
	printf("ABC %d %d\n", a, b);  // 이제부터 출력되는 값은 모두 a = 1500, b = 200
	printf("ABC %d %d\n", a, b);
	printf("ABC %d %d\n", a, b);
	printf("ABC %d %d\n", a, b);
	printf("ABC %d %d\n", a, b);
	printf("ABC %d %d\n", a, b); // 총 6번 반복
}
```
```
요약
printf는 값을 직접 넣을 수도 있고, 변수를 사용할 수도 있어요.

변수는 중간에 값을 바꿔줄 수 있고, 그 이후 출력에는 바뀐 값이 반영돼요.

이 코드는 그걸 반복해서 보여주는 거예요!

```

```
#include <stdio.h>
int main()
{
	printf("%d\n", 10);
	int n = 10; // 변수 n의 값을 10을 저장
	printf("%d\n", n);  // 출력되는 값은 10
}
```

* 요약

변수 | 계산 | 결과
-- | -- | --
n | 10 | 10
a | 1 + 2 | 3
b | 10 / 3 | 3 (소수점 버림)

```

#include <stdio.h>
int main()
{
	int n = 10;
	int a = 1 + 2;
	int b = 10 / 3; // 정수끼리 나누면 소수점은 버려지고 정수 부분만 저장, 정수형 변수이므로 b = 3
	printf("%d\n", n);
	printf("%d\n", a);
	printf("%d\n", b);

}
```
```
#include <stdio.h>
int main()
{
	int n = 10;
	int a = 1 + 2;
	int b = 10 / 3; 
	printf("%d %d\n", n, sizeof(n)); 
	printf("%p %d\n", &n, sizeof(&n)); // %p: 포인터(주소)를 출력하는 포맷, sizeof(&n) → 주소 자체의 크기 (포인터 크기)
	printf("%d\n", a);                 // 보통 64비트 시스템이면 포인터는 8바이트
	printf("%d\n", b);

}
```
* 요약

항목 | 의미 | 결과 (예시)
-- | -- | --
sizeof(n) | int 변수 크기 | 4 (바이트)
&n | n의 주소 | ex) 0x7ffee98c6abc
sizeof(&n) | 포인터 크기 | 8 (64비트 시스템 기준)
a | 1 + 2 | 3
b | 10 / 3 | 3 (소수점 버림)

# 주소도 데이터다? 네!

C 언어에서 주소 자체도 데이터예요.
그리고 이 주소는 포인터(pointer) 변수에 저장되는데, 이 포인터도 메모리에 저장되기 때문에 크기(byte 수)가 있어요.


시스템 종류 | 주소 길이 | 포인터 크기
-- | -- | --
32비트 시스템 | 4바이트 주소 | 4바이트 (sizeof(&n) → 4)
64비트 시스템 | 8바이트 주소 | 8바이트 (sizeof(&n) → 8)

# 산술 연산자

```
#include <stdio.h>
int main()
{
  //산술연산자
  int a = 10;
  int b = 3;

  printf("%d\n", a + b);  
  int result = a + b; //a + b 계산 결과인 13을 변수 result에 저장
  printf("%d\n", result); //변수 result 값 출력 → 13

  printf("%d\n", a - b); //출력: 7
  printf("%d\n", a * b); // 출력: 30
  printf("%d\n", a / b); // 출력: 3
  printf("%d\n", a % b); // 출력: 1
}
```

* 요약

연산자 | 의미 | 예시 결과
-- | -- | --
+ | 덧셈 | 10 + 3 = 13
- | 뺄셈 | 10 - 3 = 7
* | 곱셈 | 10 * 3 = 30
/ | 나눗셈(몫) | 10 / 3 = 3
% | 나머지 | 10 % 3 = 1

```
#include <stdio.h>
int main()
{
	//단항 연산자(++, --)
	int a = 10;
	int b = 3;

	++a; // ++a;전위 증가 연산자 a의 값을 1 증가시켜요.즉, a = 11이 돼요.
	printf("%d\n", a);
	a = a + 1;   // a에 다시 1을 더해요. a = 11 + 1 = 12
    printf("%d\n", a);
}
```
# 단항 연산자

* 요약

표현 | 설명 | 결과
-- | -- | --
++a; | a를 1 증가 | a = 11
a = a + 1; | a에 1 더해서 저장 | a = 12

```

#include <stdio.h>
int main()
{
  int a = 10;
  int b = 0;

  b = ++a; //전위 증가 연산자 → 먼저 a를 1 증가시킨 후, 그 값을 b에 대입 a = 11, b = 11
 //b = a++; 후위 증가 연산자 먼저 a의 현재 값(10)을 b에 대입 b = 10,  a를 1 증가시킴 → a = 11
  printf(" %d %d\n ", a, b);
}
```


* 요약

코드 | 실행 순서 | 결과 (a, b)
-- | -- | --
b = ++a; | a 먼저 증가 → 그 값 b에 저장 | 11, 11
b = a++; | a 먼저 사용해서 b에 저장 → 그 후 증가 | 11, 10

# 논리 연산자

```
#include <stdio.h>
int main()
{
  //논리 연산자(값)
  int a = 1;
  int b = 0;

  printf("%d\n", a && b); //and 둘 중 하나라도 거짓이면 결과는 거짓 (0)
  printf("%d\n", a || b); //or 하나라도 참이면 결과는 참 (1)
  printf("%d\n", !a); //not 참을 반대로 뒤집으면 → 거짓 (0)
  printf("%d\n", !b); //not 거짓을 반대로 뒤집으면 → 참 (1)
}
```


* 요약

연산 | 결과 | 이유
-- | -- | --
a && b | 0 | 둘 다 참이 아니니까 false
a || b | 1 | 둘 중 하나라도 참이면 trun
!a | 0 | a는 참(1), NOT → false(0)
!b | 1 | b는 거짓(0), NOT → true(1)

```
#include <stdio.h>
int main()
{
  int n = 10;

  printf("%d , %d\n", sizeof(int), sizeof(n));
}
```

* 요약

항목 | 의미 | 결과 (보통)
-- | -- | --
sizeof(int) | int 타입의 크기 | 4 bytes
sizeof(n) | 변수 n의 실제 크기 | 4 bytes


표현 | 의미 | 값
-- | -- | --
sizeof(int) | int라는 자료형이 차지하는 크기 | 4 바이트 (보통)
sizeof(n) | n 변수는 int 타입이니까 역시 4 바이트 | 4 바이트

# 다른 자료형 크기

자료형 | 크기 (일반적인 시스템 기준)
-- | --
char | 1 byte
short | 2 bytes
int | 4 bytes
float | 4 bytes
double | 8 bytes
long | 4 or 8 bytes (환경에 따라 다름)

```
#include <stdio.h>

int main()
{
  char c = 10;
  short s = 10;
  int n = 10;
  long l = 10;
  float f = 10;
  double d = 10;

  printf("%d , %d\n", sizeof(char), sizeof(c));
  printf("%d , %d\n", sizeof(short), sizeof(s));
  printf("%d , %d\n", sizeof(int), sizeof(n));
  printf("%d , %d\n", sizeof(long), sizeof(l));
  printf("%d , %d\n", sizeof(float), sizeof(f));
  printf("%d , %d\n", sizeof(double), sizeof(d));
}
```
# 한 줄씩 쉽게 해석

변수 | 자료형 | 저장 값 | 의미
-- | -- | -- | --
c | char | 10 | 1바이트 문자 자료형 (정수도 저장 가능)
s | short | 10 | 2바이트 정수형 (작은 정수 저장용)
n | int | 10 | 기본 정수형
l | long | 10 | 큰 정수 저장용
f | float | 10.0 | 실수형 (단정도, 소수점)
d | double | 10.0 | 실수형 (배정도, 더 정밀한 소수)

# 정리 요약


표현 | 의미 | 결과 (보통)
-- | -- | --
sizeof(char) | char 타입의 크기 | 1 byte
sizeof(c) | 변수 c의 크기 (char니까) | 1 byte
sizeof(short) | short 타입의 크기 | 2 bytes
sizeof(int) | int 타입의 크기 | 4 bytes
sizeof(long) | long 타입의 크기 (64비트면 8 bytes) | 8 bytes
sizeof(float) | float 타입의 크기 | 4 bytes
sizeof(double) | double 타입의 크기 | 8 bytes

```
#include <stdio.h> 

int main() 
{ 
  char n = 10; 
 
  printf("%p , %d\n", &n, n); 
  printf("%p , %d\n", &n+1, n+1); 
}
```
* 요약 표

표현 | 의미 | 예시 결과
-- | -- | --
&n | 변수 n의 주소 | 0x1000 (예시 주소)
n | 변수 n의 값 | 10
&n + 1 | n의 주소에서 1바이트 뒤 | 0x1001
n + 1 | 값 10에 1 더한 결과 | 11

# if문

```
#include <stdio.h> 
int main() 
{ 
  if (1) 
  { 
    printf("Hello True\n"); 
  } 
  if (0) 
  { 
    printf("Hello False\n"); 
  } 
}
```
* 요약

조건 | 의미 | 실행 여부 | 출력 내용
-- | -- | -- | --
if (1) | 항상 참 | 실행함 | Hello True
if (0) | 항상 거짓 | 실행 안 함 | (아무 것도 없음)

# 참고

값 | 판단
-- | --
0 | 거짓 (false)
1 | 참 (true)
-1 | 참 (true)
100, 9999, ... | 전부 참 (true)

# if - else문

```
#include <stdio.h> 
int main() 
{ 
  if (1) 
  { 
    printf("Hello True\n"); 
  } 
  else 
  { 
    printf("Hello False\n"); 
  } 
}
```
* 요약

조건 | 실행되는 부분 | 출력 내용
-- | -- | --
참 | if 블록 실행 | Hello True
거짓 | else 블록 실행 | Hello False

# 참고


표현 | 의미
-- | --
if (1) | 참 → 실행
if (0) | 거짓 → 실행 안 함
if (a > b) | a가 b보다 크면 실행

```
#include <stdio.h> 
int main() 
{ 
  int a = 10; 
  int b = 5;

  if ( a < b ) 
  {
    printf("Hello True\n"); 
  } 
  if ( a >= b ) 
  { 
    printf("Hello False\n"); 
  } 
}
```
* 요약

조건식 | 결과 | 실행 여부
-- | -- | --
a < b | false (거짓) | 실행 안 됨
a >= b | true (참) | 실행됨

# 비교 연산자

```
#include <stdio.h>
int main()
{
	//비교연산자
	int a = 10;
	int b = 3;

	printf("%d\n", a == b);
	printf("%d\n", a != b); 
	printf("%d\n", a > b); 
	printf("%d\n", a < b); 
	printf("%d\n", a >= b);
	printf("%d\n", a <= b);
}
```

연산자 | 의미
-- | --
< | 작다
> | 크다
<= | 작거나 같다
>= | 크거나 같다
== | 같다
!= | 같지 않다

```
#include <stdio.h> 
int main() 
{ 
  switch (5) 
  { 
  case 1: 
    printf("Hello : %d\n", 1); 
    break; 
  case 2: 
    printf("Hello : %d\n", 2); 
    break; 
  case 3: 
    printf("Hello : %d\n", 3); 
    break; 
  default: 
    printf("default\n"); 
    break; 
  } 
}
```
```
switch (값) {
  case 값1:
    // 실행할 코드
    break;
  case 값2:
    // 실행할 코드
    break;
  ...
  default:
    // 위에 아무것도 해당 안 될 때 실행
    break;
}
```


