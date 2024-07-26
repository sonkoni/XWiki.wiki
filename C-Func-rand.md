> [[stdlib.h|C-stdlib.h]]

rand
==============================
```c
int rand();
// 단독으로 실행하면 프로그램 단위 항상 같은 랜덤 숫자 반환( 0 ~ RAND_MAX ) 까지 임의의 수
// srand 를 통해 시드를 설정하면 다른 수 반환
```
[[srand|C-Func-srand]] 를 통해 씨드를 설정하면, 그 씨드 숫자에 매칭되는 숫자를 반환한다. 엄밀하게 말해 랜덤이 아니다.
```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    // 다음 출력되는 rand 숫자는 프로그램을 종료하고 다시 실행해도 동일한 수가 나온다.
    printf("rand          : %d\n", rand());  // 16807
    printf("rand          : %d\n", rand());  // 282475249
    printf("rand          : %d\n", rand());  // 1622650073
    
    return 0;
}
```

## 참고
*  **[[srand|C-Func-srand]]**    ~ 랜덤 씨드 설정