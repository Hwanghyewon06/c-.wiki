전체적으로 이 코드는 **C 언어의 메모리 영역(stack, heap, global/data)과 관련된 예제들**로 구성되어 있습니다.

## 📌 메모리 영역 요약

| 메모리 영역               | 생성/삭제 시점           | 예시 데이터               | 특징                        |
| -------------------- | ------------------ | -------------------- | ------------------------- |
| **Stack**            | 자동 생성/삭제           | 지역 변수                | 함수 호출 시 생성, 종료 시 자동 삭제    |
| **Heap**             | 사용자 생성/삭제 (**중요**) | `malloc`, `free`로 관리 | 명시적으로 `malloc`, `free` 필요 |
| **GD (Global/Data)** | 프로그램 시작/종료 시       | 전역 변수, 정적 변수, 상수     | 프로그램 전체에서 접근 가능           |




### 🧠 `#include <stdlib.h>` 이게 뭐야?

이건 **"필요한 도구를 꺼내오겠다!"** 라고 말하는 거야.

C 언어에서 `#include <stdlib.h>`는 **특별한 기능들을 사용할 수 있게 해주는 상자**를 여는 거야.
--

### 📦 무슨 도구가 들어있는데?

여기에는 **컴퓨터 메모리 빌리기**, **숫자 뽑기(랜덤)** 같은 도구가 들어있어!


### 🔧 제일 중요한 두 가지 도구는?

| 도구 이름      | 뭐 하는 도구야?                       |
| ---------- | ------------------------------- |
| `malloc()` | "컴퓨터야, 나한테 잠깐 메모리 좀 빌려줘!"라고 말해  |
| `free()`   | "고마워\~ 이제 다 썼어, 메모리 돌려줄게!"라고 말해 |



### 🎒 비유로 쉽게 설명하면?

| 프로그래밍      | 현실에서 비유           |
| ---------- | ----------------- |
| `malloc()` | 학교에서 책상 빌리기       |
| `free()`   | 수업 끝나고 책상 다시 돌려주기 |



### 🧪 예시 코드 (아주 쉬운 설명)

```c
#include <stdio.h>
#include <stdlib.h> // 도구 상자 열기!

int main() {
    int* box = malloc(sizeof(int)); // 작은 상자 하나 빌림

    *box = 10; // 상자에 숫자 10 넣기
    printf("내 상자 안에는: %d\n", *box); // 상자 안에 뭐 들었는지 보기

    free(box); // 상자 다 썼으니까 반납!

    return 0;
}
```

### ✨ 한 줄 요약:

`#include <stdlib.h>`는 **메모리 빌리기** 같은 특별한 기능을 쓰기 위해 **"도구 상자"를 여는 것**이야!



### ✅ 코드 1: 힙 메모리 할당 및 해제

```c
#include <stdio.h>  // printf
#include <stdlib.h> // malloc, free

int main()
{
    double d = 5.5;
    double* pk = malloc(sizeof(double));

    *pk = 100.1;       // 힙 메모리 주소에 100.1 저장
    pk[0] = 299.2;     // 같은 주소를 배열처럼 접근해서 299.2로 덮어씀

    free(pk);          // 힙 메모리 해제. 이제 메모리 사용 불가
                      // 하지만 299.2로 변경, main 함수 종료되면 299.2 삭제
}
```

🔍 **해석**:

* `malloc(sizeof(double))`을 통해 힙에 `double` 크기만큼 메모리를 동적 할당.
* `*pk = 100.1`은 해당 주소에 100.1 저장.
* `pk[0] = 299.2`는 동일 주소를 배열처럼 접근해 값 변경.
* `free(pk)`로 힙 메모리를 해제.



### ✅ 코드 2: double 배열 2개 할당

```c
#include <stdio.h>  // printf
#include <stdlib.h> // malloc, free

int main()
{
    double d = 5.5;
    double* pk = NULL;
    pk = malloc(sizeof(double) * 2);  // double 2개 크기만큼 메모리 할당

    if (pk == NULL) {
        printf("pk NULL일 수 없다.\n");
        return -1;
    }

    pk[0] = 1.1;
    pk[1] = 2.2;

    for (int i = 0; i < 2; ++i)
        printf("double: %g\n", pk[i]);

    free(pk);  // 메모리 해제
}
```

🔍 **해석**:

* `double` 2개 공간 동적 할당.
* 값 할당 후 출력.
* `free()`로 메모리 해제.



### ✅ 코드 3: NULL 체크 생략한 버전

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    double d = 5.5;
    double* pk = malloc(sizeof(double) * 2);

    pk[0] = 1.1;
    pk[1] = 2.2;

    for (int i = 0; i < 2; ++i)
        printf("double: %g\n", pk[i]);

    free(pk);
}
```

🔍 **해석**:

* 위 코드에서 `NULL` 체크만 빠졌을 뿐 기능은 동일.



### ✅ 코드 4: int 배열 4개 동적 할당

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int* p = malloc(sizeof(int) * 4); // int 4개 공간 확보

    p[0] = 10;
    p[1] = 20;
    p[2] = 30;
    p[3] = 40;

    printf("data : %d\n", p[0]);
    printf("data : %d\n", p[1]);
    printf("data : %d\n", p[2]);
    printf("data : %d\n", p[3]);

    free(p);
}
```

🔍 **해석**:

* `int` 4개 공간을 할당.
* 값 입력 후 출력.



### ✅ 코드 5: 정수 1개만 동적 할당

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int* p = malloc(sizeof(int));

    *p = 10;
    printf("data : %d\n", *p);

    free(p);
}
```

🔍 **해석**:

* 정수 하나만 동적 할당.
* 포인터로 접근해서 출력.



### ✅ 코드 6: `malloc(4)` 사용

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
    int* p = malloc(4);  // sizeof(int) 대신 4 사용

    *p = 10;
    printf("data : %d\n", *p);

    free(p);
}
```

🔍 **해석**:

* 위 코드와 같지만 `sizeof(int)` 대신 4 사용.
* 위험할 수 있으므로 가독성을 위해 `sizeof(int)` 권장.



### ✅ 코드 7: 전역 변수 및 포인터

```c
#include <stdio.h>

int g = 10;
int* pg = &g;

void Print()
{
    // printf("local: %d %d\n", n, *pn); // 오류: n, pn은 지역 변수 아님
    // printf("global: %d %d\n", g, *pg); // 가능
}

int main()
{
    int n = 10;
    int* pn = &n;

    printf("local: %d %d\n", n, *pn);
    printf("global: %d %d\n", g, *pg);
}
```

🔍 **해석**:

* 전역 변수 `g`와 포인터 `pg` 선언.
* 지역 변수 `n`, `pn` 선언 및 출력.
* `Print()` 함수에서 지역 변수 접근 시 오류 발생.




### ✅ 코드 8: 함수 호출 순서

```c
#include <stdio.h>

void a()
{
    int n1 = 10;
    printf("n1: %d\n", n1);
}

void b()
{
    int n2 = 10;
    printf("n2: %d\n", n2);
}

void c()
{
    int n3 = 10;
    printf("n3: %d\n", n3);
    a();  // c에서 a 호출, a 호출하고 return하면 b 호출, b 호출하고 return하면 main으로
    b();
}

int main()
{
    a();
    b(); 
    c();
}
```

🔍 **해석**:

* 함수 `a()`, `b()`, `c()`가 각각 호출되며, 호출 순서가 중요한 코드.
* `c()`에서 `a()`를 호출하고 그 후 `b()`를 호출.
* 각 함수에서 `n1`, `n2`, `n3` 값을 출력.



### ✅ 코드 9: 정수 출력 함수

```c
#include <stdio.h>

void PrintInteger(int data)
{
    printf("data: %d\n", data);
}

int main()
{
    int n = 10;

    PrintInteger(n);  // PrintInteger 함수 호출
    PrintInteger(n);  // 같은 값 출력
    PrintInteger(n);  // 같은 값 출력
}
```

🔍 **해석**:

* `PrintInteger()` 함수는 인자 `data`를 받아 출력.
* `main()`에서 함수 호출을 3번 해도 같은 값인 `n` (10)을 출력.



### ✅ 코드 10: 포인터를 통한 값 출력

```c
#include <stdio.h>

int main()
{
    // 메모리, 변수, 상수
    int n = 10;
    int* pn = &n;  // n의 주소를 pn에 할당

    printf("%d %d\n", n, *pn);  // n과 *pn(주소를 통해 접근한 값)을 출력
}
```

🔍 **해석**:

* `n` 변수와 `pn` 포인터를 사용하여 값을 출력.
* `*pn`은 `n` 변수의 값 10을 출력.



### ✅ 코드 11: 문자열 리터럴과 배열

```c
#include <stdio.h>

int main()
{
    char* s1 = "ABC";  // 문자열 리터럴 "ABC"
    char s2[] = "ABC";  // 문자 배열에 "ABC" 저장, 배열 크기는 자동으로 4로 설정 (마지막 '\0' 포함)

    printf("%s %s %s\n", s1, s2, "ABC");  // 문자열 출력
}
```

🔍 **해석**:

* `s1`은 문자열 리터럴로 "ABC"를 가리키는 포인터.
* `s2`는 문자 배열로 "ABC"를 저장.
* 세 개의 문자열을 `printf()`로 출력.



### ✅ 코드 12: 포인터로 접근한 문자열

```c
#include <stdio.h>

int main()
{
    //char* p = "ABC";  // 문자열 리터럴
    //char p[4] = "ABC";  // 문자 배열로 "ABC" 저장
    //char p[4] = { 'A', 'B', 'C', '\0' };  // 명시적으로 '\0'을 추가
    // "ABC"와 { 'A', 'B', 'C', '\0' }는 동일, { 'A', 'B', 'C' }는 '\0'을 자동으로 추가
    //char p[4] = { 'A', 'B' };  // 마지막 문자는 '\0'으로 초기화
    //char p[3] = { 'A', 'B', 'C' };  // 오류 발생 (배열 크기 초과)

    printf("string : %s\n", p);  // 문자열 출력
    printf("string : %s\n", &p[0]);  // 첫 번째 문자부터 출력
    // 'A' 'B' 'C'
    printf("%c\n", p[0]);  // 첫 번째 문자 'A' 출력
    printf("%c\n", p[1]);  // 두 번째 문자 'B' 출력
    printf("%c\n", p[2]);  // 세 번째 문자 'C' 출력
}
```

🔍 **해석**:

* 문자열 리터럴과 문자 배열의 차이점을 보여주는 코드.
* `p`는 "ABC" 문자열을 가리키는 포인터.
* `&p[0]`을 사용해 첫 번째 문자를 접근.
* 배열 `p[0]`, `p[1]`, `p[2]`를 출력하여 각 문자 출력.



### ✅ 코드 13: 문자 배열을 사용한 문자열 처리

```c
#include <stdio.h>

int main()
{
    //char* p = "ABC";  // 문자열 리터럴을 포인터로 가리킴
    char p[4] = "ABC";  // 문자 배열로 "ABC" 저장, 크기는 4 (마지막 '\0' 포함)

    printf("string : %s\n", p);  // 문자열 출력
    printf("string : %s\n", &p[0]);  // 첫 번째 문자부터 출력
    // 'A' 'B' 'C'
    printf("%c\n", p[0]);  // 첫 번째 문자 'A' 출력
    printf("%c\n", p[1]);  // 두 번째 문자 'B' 출력
    printf("%c\n", p[2]);  // 세 번째 문자 'C' 출력
}
```

🔍 **해석**:

* `char p[4] = "ABC";`는 "ABC" 문자열을 저장하는 배열.
* 배열을 포인터처럼 다루어 문자열을 출력.
* `p[0]`, `p[1]`, `p[2]`를 각각 출력하여 'A', 'B', 'C'를 출력.



### ✅ 코드 14: 문자열 리터럴과 포인터

```c
#include <stdio.h>

int main()
{
    char* p = "ABC";  // 문자열 리터럴

    printf("string : %s\n", p);  // 문자열 리터럴 출력
    printf("%c\n", p[0]);  // 'A'
    printf("%c\n", p[1]);  // 'B'
    printf("%c\n", p[2]);  // 'C'
}
```

🔍 **해석**:

* `p`는 문자열 리터럴 `"ABC"`를 가리키는 포인터.
* `printf()`를 사용하여 `p`가 가리키는 문자열을 출력.
* `p[0]`, `p[1]`, `p[2]`를 통해 각 문자를 출력.



### ✅ 코드 15: 최종 정리

```c
#include <stdio.h>

int main()
{
    char* p = "ABC";  // 문자열 리터럴

    printf("string : %s\n", p);  // 문자열 출력
    printf("%c\n", p[0]);  // 'A'
    printf("%c\n", p[1]);  // 'B'
    printf("%c\n", p[2]);  // 'C'
}
```

🔍 **해석**:

* `p`는 `"ABC"` 문자열 리터럴을 가리키는 포인터로, 이를 `printf()`로 출력.
* 각 문자를 하나씩 출력하는 예시.

