조건문 if else
====================
```
if (조건식) { }
if (조건식) { } else { }
if (조건식) { } else if (조건식)
if (조건식) { } else if (조건식) { } else { }
```
조건식이 참이면 블럭이 실행된다. CPU 명령 중 어셈블리 jz(jump zero)와 jnz(jump not zero) 명령어가 있다. C언어의 참/거짓은 이 명령어에 대응하도록 설계되었다.
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    // 조건식에 맞지 않으면 거짓, 맞으면 참
    int num = 5;
    if (num == 5) {
        printf("Hello\n");
    }

    // `0` 은 거짓, `0 아 아닌 수` 는 참이다.
    int isTrue = 0;
    if (isTrue) {
       printf("맞아\n");
    }
    return 0;
}
```
```
거짓일 경우 바로 다음 구문으로 점프한다.      참일 경우 블럭 내부 구문이 실행된다.
     ┌──── if (x == 1) {    ─────────────┐
     │         printf("x is 1\n");    ◀──┘
     │         if (y == 1) {
     │             printf("y is 1\n");
     │         }
     │     }
     └──▶  printf("END\n");

거짓일 경우 바로 다음 구문으로 점프한다.      참일 경우 블럭 내부 구문이 실행된다.
     ┌──── if (x == 1) {    ─────────────┐
     │         printf("x is 1\n");    ◀──┘
     │     }
     └──▶  if (y == 1) {
               printf("y is 1\n");
           }
           printf("END\n");
```

### 세미콜론(;) 주의
```c
if (num == 10); /*** WRONG: if 에 세미콜론을 붙이면 안 된다. **/
{
    printf("Hello\n");
}
```

### 간단한 것은 중괄호 생략 가능
하나의 조건만 있고, 처리 구문도 한 줄일 때에는  `{ }` 를 생략할 수 있다. 하지만 실무에서 이렇게 쓰는 경우는 없다.
```c
// { } 생략
if (num < 10)
    printf("Hello\n");

// 참 처리 구문이 2줄 이상이면 생략이 불가능하다.
if (num < 10)
    printf("Hello\n");
    printf("World\n");  /*** WRONG: if 문과는 별개로 항상 실행된다 ***/

// 아얘 한 줄로 씀
if (num < 10) printf("Hello\n");
```

### 조건식을 여러 개 추가하기
if 구문에 논리 연산자를 사용할 수 있다.
```c
if (x == 1 && y == 5) {
    printf("x는 1 이고 y도 1이다.\n");
}

// if 조건 내에 if를 또 사용한 것과 동일하다.
if (x == 1) {
    if (y == 5) {
      printf("x 는 1이면서 y 는 10 보다 작아\n");
    }
}
```

## else
if 구문 뒤에 쓸 수 있는 것으로, 앞의 if 조건이 참이 아니면 실행된다. if 구문과 마찬가지로 구문에 세미콜론`;`을 붙이지 않아야 한다.
```c
if (num == 5) {
    printf("5 맞아요\n");
} else {
    printf("5 아니네\n");
}
```
위의 코드는 조건식이 한 개이기 때문에 `{ }`가 생략 가능하다. 그러나 실무에서는 생략하지 않는다.
```c
if (num == 5)
    printf("5 맞아요\n");
else
    printf("5 아니네\n");

// 혹은 아래처럼도 가능하다.
if (num == 5) printf("5 맞아요\n"); else printf("5 아니네\n");
```

## else if
else 의 조건을 한 번 더 붙이는 형태이다. `else if` 는 여러 번 더 쓸 수 있다.
```c
if (num == 1) {
    printf("1입니다.\n");
} else if (num == 2) {
    printf("2입니다.\n");
} else if (num == 3) {
    printf("3입니다.\n");
} else {
    printf("1도 아니고 2도 아니고 3도 아닙니다.\n");
}
```
