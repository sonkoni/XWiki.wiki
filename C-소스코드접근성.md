접근성
===================

## 전체공개
* 소스파일에 바로 적은 변수와 함수는 전역변수, 전역함수가 된다.
* 외부에서 extern 으로 접근할 수 있다.
* 이름이 중복되면 안 되므로, prefix 를 넣어준다.
```c
// hello.c 파일
int mcc_hello = 27;

void mcc_hello_func(int v) {
    printf("=> %d\n", v);
}
```
```c
// main.c 파일
#include <stdio.h>

extern int mcc_hello;
extern void mcc_hello_func(int v);

int main(int argc, char *argv[]) {
    printf("-->> %d\n", mcc_hello);
    mcc_hello_func(50);
    return 0;
}
// -->> 27
// => 50
```


## 파일제한
* 소스코드 파일에 바로 적은 매크로, 구조체, 이넘은 파일제한이다.
* 소스코드 파일에 static 을 붙여서 첫글자 대문자로 정의한 변수 HelloValue, 함수 HelloAdd 는 파일제한이다.
* 소스코드 파일에 바로 적은 mcc_hello_func 함수는 전역함수이다.
* 파일제한 선언은 다른 곳에서 이름이 겹쳐도 상관없다.
```c
// hello.c 파일
#define MAGIC_NUM   10

struct Box {
    int a;
    int b;
};

enum MagicNum {
    MagicNumOne     = 1,
    MagicNumTwo     = 2,
};

static int HelloValue = 27;

static struct Box HelloAdd(int v) {
    struct Box coco = {0,};
    coco.a = HelloValue * MAGIC_NUM;
    coco.b = v * MAGIC_NUM;
    return coco;
}

// 전역 공개 함수
void mcc_hello_func(int v) {
    struct Box result = HelloAdd(v);
    printf("=> %d, %d\n", result.a, result.b);
}
```
```c
// main.c 파일
#include <stdio.h>

extern int mcc_hello;
extern void mcc_hello_func(int v);

int main(int argc, char *argv[]) {
    printf("-->> %d\n", mcc_hello);
    mcc_hello_func(50);
    return 0;
}

// => 270, 500
```

## 헤더파일을 통해 전역 공개
* 헤더에 포함하는 매크로, 구조체, 이넘은 헤더를 받아야 보이지만 기본적으로 전역 설정이 된다. 따라서 헤더를 받는 것과는 상관없이 이름이 겹치면 안된다.
* 헤더에는 변수를 선언할 수 없다. 따라서 전역변수는 extern 으로 만들고 소스파일에 선언해야 한다.
* 읽기전용 변수를 선언하고 싶으면 `static const 스칼라형` 혹은 `static 포인터 const` 처럼 상수형 지역변수로 선언해야 한다. 이러면 컴파일되면서 헤더를 받는 각각 소스파일에 선언한 변수가 지역변수화 되어 삽입된다. 당연히 이름이 겹치면 안 된다.
* 헤더에 공개한 함수는 헤더를 받아야 보이지만 기본적으로 전역함수이다. 헤더를 받지 않는다면 extern 으로도 받을 수 있다.
```c
// hello.h 파일
#ifndef MCCHello_h
#define MCCHello_h

#include <stdio.h>

#define MCC_MAGIC_NUM   10
static const int MCCHelloValue = 27;
extern int MCCGlobalValue;

struct MCCBox {
    int a;
    int b;
};

enum MCCMagicNum {
    MagicNumOne     = 1,
    MagicNumTwo     = 2,
};

struct MCCBox mcc_helloAdd(int v);

#endif /* MCCHello_h */
```
```c
#include "MCCHello.h"

int MCCGlobalValue = 100;

struct MCCBox mcc_helloAdd(int v) {
    struct MCCBox coco = {0,};
    coco.a = MCCHelloValue * MCC_MAGIC_NUM;
    coco.b = v * MCC_MAGIC_NUM;
    return coco;
}

void mcc_hello_func(int v) {
    printf("=> %d : %d\n", v, MCCGlobalValue);
}
```
```c
// main.c 파일
#include <stdio.h>
#include "MCCHello.h"
extern void mcc_hello_func(int v);

int main(int argc, const char * argv[]) {
    struct MCCBox result = mcc_helloAdd(7);
    printf("=> %d, %d : %d\n", result.a, result.b, MCCGlobalValue);
    mcc_hello_func(50);
    return 0;
}

// => 270, 70 : 100
```

## 참고
* [[상수로 선언하기|C-상수-const]]
* [[상수와 포인터|C-상수-포인터]]