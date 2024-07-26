함수 포인터 배열
====================
```c
#include <stdio.h>

int Add(int a, int b) {
    return a + b;
}

int Mul(int a, int b) {
    return a * b;
}

int Sub(int a, int b) {
    return a - b;
}

int Div(int a, int b) {
    return a / b;
}

int main(int argc, char *argv[]) {
    int funcNum;
    int num1, num2;
    int (*fp)(int, int) = NULL;

    printf("함수번호 수1 수2 : ");
    scanf("%d %d %d", &funcNum, &num1, &num2);

    switch (funcNum) {
        case 1: fp = Mul;   break;
        case 2: fp = Sub;   break;
        case 3: fp = Div;   break;
        default: fp = Add;  break;
    }

    printf("=> %d\n", fp(num1, num2));

    return 0;
}
// 함수번호 수1 수2 : 0 5 4
// => 9
```

## 함수 포인터 배열
```c
#include <stdio.h>

int Add(int a, int b) {
    return a + b;
}

int Mul(int a, int b) {
    return a * b;
}

int Sub(int a, int b) {
    return a - b;
}

int Div(int a, int b) {
    return a / b;
}

int main(int argc, char *argv[]) {
    int funcNum;
    int num1, num2;

    int (*fp[4])(int, int); // 함수 포인터 배열
    fp[0] = Add;
    fp[1] = Mul;
    fp[2] = Sub;
    fp[3] = Div;
    // 위의 함수 포인터 배열의 할당은 아래처럼 해도 된다.
    // int (*fp[4])(int, int) = {Add, Mul, Sub, Div};

    printf("함수번호 수1 수2 : ");
    scanf("%d %d %d", &funcNum, &num1, &num2);

    printf("=> %d\n", fp[funcNum](num1, num2));

    return 0;
}
// 함수번호 수1 수2 : 0 5 4
// => 9
```