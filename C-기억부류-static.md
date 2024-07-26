정적변수 정적함수 static
====================
```
키워드        저장장소                        범위           초기값         수명주기
------------------------------------------------------------------------------
extern      데이터(초기화O), BSS(초기화X)      프로그램        0             프로그램 종료 시까지
static      데이터(초기화O), BSS(초기화X)      프로그램/파일    0             프로그램 종료 시까지
auto        스택                           블록           초기화안됨       블록 끝까지
register    CPU레지스터                     블록           초기화안됨       블록 끝까지
```

## 정적 지역변수
* 정적 지역변수는 스택에 올라가지 않고 데이터 영역에 올라간다. 따라서 블록 스코프를 벗어나더라도 존재한다.
* 최초 실행 후에는 코드에 보이지도 않는다.
* 초기화 하지 않으면 0 이 들어간다.
* 전역변수와는 다르게 선언된 블록에서만 접근 가능하다. 따라서 `extern` 으로도 잡을 수 없다.
* static 변수는 매개변수로 사용할 수 없다. 매개변수는 일반 auto 나 register 변수로서 라이브사이클이 블록 범위이다.
```c
#include <stdio.h>

void increaseNum(void) {
    static int num = 0;  // 정적변수 선언 및 값 초기화
    printf("%d\n", num);
    num++;
}

int main(int argc, char *argv[]) {
    for (int i = 0; i < 5; i++) {
        increaseNum();
    }
    return 0;
}
```

## 정적파일변수 정적파일함수
```c
/*** hello.h ***/
#ifndef hello_h
#define hello_h
void    hello(int n);
#endif /* hello_h */
```
```c
/*** hello.c ***/
#include <stdio.h>
#include "hello.h"

// static 으로 시작하면 fileprivate 이다. 
// 따라서 hello.c 파일 내에서만 접근 가능하며 외부에서 extern 으로도 잡을 수 없다.
// fileprivate 변수
// 보통은 이렇게 하지 않고 함수 내부에서만 접근할 수 있게 위 예시코드처럼 정적 지역변수 형태로 선언한다.
static int num; // 정적변수를 초기값을 지정하지 않으면 0 이 들어간다.

// fileprivate 함수
// 내부 캡슐화를 위해 굉장히 많이 사용한다.
// 내부에서만 접근할 수 있고, extren 으로도 호출할 수 없다.
// 함스포인터에 집어넣으면 외부에서도 간접적으로 내부 함수를 호출할 수 있다. 이 형태는 굉장히 많이 쓰인다.
static void Print(void) {
    printf("%d) ", num++);
}

void hello(int n) {
    Print();
    printf("Hello: %d\n", n);
}
```
```c
/*** main.c ***/
#include <stdio.h>
#include "hello.h"

int main(int argc, char *argv[]) {
    for (int i = 0; i < 5; i++) {
        hello(i);
    }
    return 0;
}

// 10) Hello: 0
// 11) Hello: 1
// 12) Hello: 2
// 13) Hello: 3
// 14) Hello: 4
```

## 외부에서 함수포인터로 내부의 정적파일함수 사용하기
```c
/*** hello.h ***/
#ifndef hello_h
#define hello_h
typedef void (*PrFunc)(void);
void    hello(int n);
PrFunc  world(void);
#endif /* hello_h */
```
```c
/*** hello.c ***/
#include <stdio.h>
#include "hello.h"

// fileprivate 변수
static int num = 10;

// fileprivate 함수
static void Print(void) {
    printf("%d) ", num++);
}

void hello(int n) {
    Print();
    printf("Hello: %d\n", n);
}

PrFunc  world(void) {
    return Print;  // 함수포인터를 반환한다.
}
```
```c
/*** main.c ***/
#include <stdio.h>
#include "hello.h"

int main(int argc, char *argv[]) {
    for (int i = 0; i < 5; i++) {
        hello(i);
    }
    PrFunc f = world();  // 함수포인터를 받는다.
    for (int i = 0; i < 5; i++) {
        f();
        printf("\n");
    }
    return 0;
}

// 10) Hello: 0
// 11) Hello: 1
// 12) Hello: 2
// 13) Hello: 3
// 14) Hello: 4
// 15)          ─┐
// 16)           │
// 17)           │ hello.c 내부에 있는 정적파일함수를 소환하여 실행한 결과
// 18)           │
// 19)          ─┘
```