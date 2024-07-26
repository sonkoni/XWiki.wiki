for 반복문의 실행순서와 구조
====================

반복문 for 는 조건식이 참일 경우 루프를 반복하고, 거짓이면 블록을 빠져나간다.
```
※ 변화식은 코드 실행 후 루프를 돌아 다시 왔을 때 실행된다.
             ┌─────┐
             ▼     │
       1     2     │
for (초기식; 조건식; 변화식) {
            ▼      ▲ 4
         ...3...   │
} ─────────────────┘
    
```

```c
#include <stdio.h>
int main(int argc, char *argv[]) {

    // 옛날방식. for 구문 시작 전에 변수가 선언되어 있어야 함.
    // for 구문 밖에서도 변수 j 를 사용할 수 있음
    int j;
    for (j = 0; j < 10; j++) {
        printf("-> %d. World\n", j);
    }
    printf("===>> %d\n", j);


    // C99 방식. 초기식에 지역변수 할당 가능.
    // 변수 i는 for 구문 내부에서만 사용 가능.
    for (int i = 0; i < 10; i++) {
        printf("-> %d. Hello\n", i);
    }

    return 0;
}
```

## 중괄호 생략
반복할 코드가 1줄 이라면 중괄호를 생략할 수 있다. 그러나 이런 방법은 실무에서 잘 쓰지 않는다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {

    for (int i = 0; i < 10; i++) printf("-> %d. Hello\n", i);

    for (int i = 0; i < 10; i++)
        printf("-> %d. World\n", i);

    return 0;
}
```

## 세미콜론에 주의
세미콜론이 있으면 `{ }` 는 평가되지 않는다. 정상문법이니 컴파일러 경고가 없으니 주의해야 한다. 실수로 이렇게 사용하면 안 된다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    for (int i = 0; i < 10; i++); {  /*** WRONG ***/
        printf("-> World\n");
    }
    return 0;
}
```

## 입력한 횟수대로 반복하기
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int count;
    printf("몇 번 반복? ");
    scanf("%d", &count);

    for (int i = count; i > 0; i--)
        printf("-> %d. World\n", i);

    return 0;
}
```
count 변수가 외부에서 안 쓰인다면, 그걸 직접 사용해도 된다. for의 초기식을 생략하고 조건식과 변화식에서 count 를 만지면 된다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int count;
    printf("몇 번 반복? ");
    scanf("%d", &count);

    for (;count > 0; count--) {
        printf("-> %d. World\n", count);
    }

    return 0;
}
```
혹은 for의 초기식에 scanf 를 사용하는 것도 가능하다.
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    int count;
    printf("몇 번 반복? ");

    for(scanf("%d", &count); count > 0; count--) {
        printf("-> %d. World\n", count);
    }

    return 0;
}
```

## for 무한루프
모두 생략하면 된다. 사실 while 보다 더 많이 사용하는 무한루프 방법이다.
```c
// 숫자 0을 입력하면 종료된다. 다른 수는 다시 입력받는다.
#include <stdio.h>
int main(int argc, char *argv[]) {
    for (;;) {
        int n;
        printf("0부터 9까지 수: ");
        scanf("%d", &n);
        if (n == 0) {
            return 0;
        }
    }
    return 0;
}
```