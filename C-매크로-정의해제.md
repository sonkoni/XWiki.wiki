매크로 정의와 해제
====================
매크로의 주된 기능은 치환이다.
```c
// 값을 매크로로 정의                    // 10을 COUNT로 정의
#define 매크로이름 값                   #define COUNT 10

// 여러 줄을 매크로로 정의                // printf 세 줄을 PRINT_NUM3으로 정의
#define 매크로이름 코드1 \              #define PRINT_No3    printf("No\n"); \
                코드2 \                                   printf("NO\n"); \
                코드3                                     printf("nO\n");

// 값을 붙이는 매크로 정의(##)            // a와 b를 붙이는 CONCAT 매크로 정의
#define 매크로이름(a, b) a##b          #define CONCAT(a, b) a##b

// 문자열로 만드는 매크로(#)
#define PRINT(s)    printf(#s)      ==>> PRINT(hello);
                                    ==>> printf("hello"); 로 대치. 즉, 변수를 따옴표로 싸준다.

// 정의한 매크로 해제               // COUNT 매크로 해제
#undef 매크로이름                 #undef COUNT
```

## 일반 치환 정의 및 해제
```c
#include <stdio.h>

#define HELLO_NUM  10

int main(int argc, char *argv[]) {

    printf("%d ", HELLO_NUM);

#undef HELLO_NUM
#define HELLO_NUM  20

    printf("%d\n", HELLO_NUM);

    return 0;
}
// 10 20
```

## 매크로의 대치
```c
#include <stdio.h>

#define DEFAULT_ARRAY_SIZE  ARRAY_SIZE  /* 매크로가 선행 정의되지 않아도 대치 가능하다 */
#define ARRAY_SIZE          10

int main(int argc, char *argv[]) {
    char s1[ARRAY_SIZE];
    for (int i = 0; i < ARRAY_SIZE; i++) {
        s1[i] = 97 + i;
    }

    for (int i = 0; i < DEFAULT_ARRAY_SIZE; i++) {
        printf("%c", s1[i]);
    }

    return 0;
}
// abcdefghij
```

## 여러 줄 매크로
제일 마지막을 제외한 줄내림 부분에 `\`를 넣으면 된다.
```c
#include <stdio.h>

#define PRINT_No3    printf("No\n"); \
                     printf("NO\n"); \
                     printf("nO\n");

int main(int argc, char *argv[]) {
    PRINT_No3;
    return 0;
}
// No
// NO
// nO
```

## 단순히 붙이기 (##)
닥치고 그냥 둘을 붙여버린다.
```c
#include <stdio.h>

#define CONCAT(a, b)    a##b

int main(int argc, char *argv[]) {
    int num = CONCAT(3, 5);
    printf("%d\n", num);
    return 0;
}
// 35
```
이 붙이기 문법은 조건에 따라 여러 함수 호출에 자주 쓰인다
```c
#include <stdio.h>

#define EXE(__x__)   hello##__x__()

void hello1(void) {
    printf("hello1\n");
}

void hello2(void) {
    printf("hello2\n");
}

int main(int argc, char *argv[]) {
    EXE(1);
    EXE(2);
    return 0;
}
// hello1
// hello2
```


## 문자열로 만들기 (#)
그냥 변수값을 `""`로 싸버리는 역할을 한다.
```c
#include <stdio.h>

#define PRINT(s)    printf(#s)

int main(int argc, char *argv[]) {
    PRINT(hello);
    return 0;
}
// hello
```


## 특정 함수를 먹통으로 만들기
빈 매크로 트릭이다. 전처리기가 C보다 먼저 작동하므로, 해당 함수를 코드에서 지워버린다.
```c
#include <stdio.h>

#define printf

int main(int argc, char *argv[]) {
    printf("Hello");
    return 0;
}
```