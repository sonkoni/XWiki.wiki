매크로 함수
====================
매크로를 함수처럼 쓸 수 있다. 간단한 경우에만 이렇게 하자. 요즘은 인라인 함수로 대체되는 분위기다.
```c
// 함수 모양으로 매크로 정의         // 숫자를 출력하는 PRINT_NUM 매크로 정의
#define 매크로이름(x) 함수(x)       #define PRINT_NUM(x)    printf("%d\n", x)

#define 매크로이름(x) 코드조합      // do while (0)을 이용하여 매크로 안에서 변수 선언.
                               // if, else에서 컴파일 에러 방지
                                #define SWAP(a, b, type)    do {type temp; \
                                                                temp = a;  \
                                                                a = b;     \
                                                                b = temp;} while (0)
```

## 변수를 받아 함수 치환
```c
#include <stdio.h>

#define PRINT_NUM(__x__)    printf("%d\n", __x__)

int main(int argc, char *argv[]) {
    PRINT_NUM(10);
    return 0;
}
// 10
```

## 매크로와 자료형의 변신
함수로 하면 타입 때문에 동일한 처리를 하는 여러 가지 함수를 만들어야 하는 경우가 있다. int 를 처리하는 함수, float 을 처리하는 함수 등등. 이걸 매크로로 하면 간편한 경우가 많다.

아래는 type 제네릭 구현과 변수 트릭이다.

#### 첫타는 무조건 실행되는 do while 을 이용한 트릭
```c
#include <stdio.h>
#define SWAP(a, b, type)    do { \
                                type temp; \
                                temp = a;  \
                                a = b;     \
                                b = temp;  \
                            } while (0)

int main(int argc, char *argv[]) {
    int a = 3;
    int b = 7;
    SWAP(a, b, int);
    printf("a:%d, b:%d\n", a, b);
    return 0;
}
// a:7, b:3
```

#### 그냥 블럭(`{}`)으로 싸면 안 되는 이유
```c
#include <stdio.h>
#include <stdbool.h>
#define SWAP(a, b, type)    {type temp; \
                             temp = a;  \
                             a = b;     \
                             b = temp;}

int main(int argc, char *argv[]) {
    int a = 3;
    int b = 7;
    bool isRun = true;
    
    // 조건문을 중괄호 없이 사용했으니 코드가 꼬이게 된다.
    if (isRun)
        SWAP(a, b, int);
    else
        printf("NO : ");
    
    printf("a: %d, b: %d\n", a, b);
    
    return 0;
}
// a:7, b:3
```
조건문은 다음처럼 바뀐다.
```c
    if (isRun)
        {type temp; temp = a; a = b; b = temp;};  // 여기에 있는 세미콜론 때문에 컴파일 에러가 발생함.
    else
        printf("NO : ");
```
이건 if-else 구문에 반드시 {} 를 적는다면 이 문제를 피해갈 수 있다. 그러나 실수하면 버그 찾는데 애먹는다. 차라리 do-while 트릭으로 어디에서나 문제없이 하는 게 낫겠다.
