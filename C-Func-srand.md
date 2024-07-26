> [[stdlib.h|C-stdlib.h]]

srand
==============================
```c
void srand(unsigned seed);
// 랜덤함수에 씨드 제공.
```
램덤함수([[rand|C-Func-rand]])에 씨드를 설정한다. \
특정 수에 대한 연산 알고리즘으로 항상 같은 결과값을 반환한다.
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main(int argc, char *argv[]) {
    
    // 씨드가 동일하면 rand 는 동일한 숫자를 반환한다.
    // 프로그램을 다시 돌려도 결과는 동일하다.
    // 즉, 씨드에 따라 연산 알고리즘을 통해 숫자를 만드는 것이다.
    srand(1); printf("=> %d\n", rand());  // 16807
    srand(2); printf("=> %d\n", rand());  // 33614
    srand(3); printf("=> %d\n", rand());  // 50421
    
    // 현재 시간을 씨드로 설정하면 씨드가 매번 바뀐다.
    // 프로그램을 다시 돌리면 숫자가 바뀐다. 왜냐면 씨드도 변하니까.
    srand(time(NULL));
    printf("[0 ~ %d]: %d\n", RAND_MAX, rand());
    printf("[0 ~ %d]: %d\n", RAND_MAX, rand());
    printf("[0 ~ %d]: %d\n", RAND_MAX, rand());
    
    return 0;
}
```

## 참고
*  **[[rand|C-Func-rand]]**    ~ 랜덤숫자 반환
*  **[[time|C-Func-time]]**    ~ 시간함수