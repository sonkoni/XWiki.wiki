> [[math.h|C-math.h]]

isinf
==============================
실수가 무한대인지 검사하는 매크로 함수
```c
#define isinf(arg)      // math.h
// arg - floating point value
// 인자가 무한대가 맞으면 `0이 아닌 수`를 반환, 무한대가 아니면 `0`을 반환.
```
* 변수를 `INFINITY`와 `==` 로 비교하거나 `isinf`를 사용하여 값이 무한대인지 검사할 수 있다.

```c
#include <stdio.h>
#include <math.h>
#include <float.h>

int main(int argc, char *argv[]) {
    // INFINITY 는 float 이다.
    printf("=> %f size:%zu\n", INFINITY, sizeof(INFINITY));
    printf("isinf(NAN)         = %d\n", isinf(NAN));
    printf("isinf(INFINITY)    = %d\n", isinf(INFINITY));
    printf("isinf(0.0)         = %d\n", isinf(0.0));

    // 이렇게 단순 비교해도 된다.
    float num = FLT_MAX * 1000.f;
    if (num == INFINITY) {
        printf("1. num is INFINITY\n");
    }

    // 함수로 비교해도 된다.
    if (isinf(num)) {
        printf("2. num is INFINITY\n");
    }

    return 0;
}

// => inf size:4
// isinf(NAN)         = 0
// isinf(INFINITY)    = 1
// isinf(0.0)         = 0
// 1. num is INFINITY
// 2. num is INFINITY
```