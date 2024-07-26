> [[math.h|C-math.h]]

isnan
==============================
실수가 NaN 인지 검사하는 매크로 함수

* 수와 NaN 혹은 NaN 과 NaN 을 서로 직접 비교할 수 없다. 즉 `==` 로 비교하면 안 된다.

```c
#include <stdio.h>
#include <math.h>
#include <float.h>

int main(int argc, char *argv[]) {
    printf("isnan(NAN)         = %d\n", isnan(NAN));
    printf("isnan(INFINITY)    = %d\n", isnan(INFINITY));
    printf("isnan(0.0)         = %d\n", isnan(0.0));

    // -1의 제곱근은 실수로 표현할 수 없다. 허수가 나온다.
    float num = sqrt(-1.f);
    if (isnan(num)) {       // 숫자가 아닌 값인지 검사
        printf("nan!\n");
    }

    return 0;
}

// isnan(NAN)         = 1
// isnan(INFINITY)    = 0
// isnan(0.0)         = 0
// nan!
```