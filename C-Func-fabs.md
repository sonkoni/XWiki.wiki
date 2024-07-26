> [[math.h|C-math.h]] | [[tgmath.h|C-tgmath.h]]

fabs, fabsf, fabsl
==============================
실수의 절대값(absolute value, |x|)

```c
float       fabsf(float arg);
double      fabs(double arg);
long double fabsl(long double arg);

#define     fabs(arith)   // tgmath.h

// arg      실수
// arith    실수 혹은 정수
// 성공하면 |arg| 를 반환한다. 부호만 바뀌므로 반올림모드에 따라 달라지지 않는다.
```
* 실수가 음수일 경우 양수로 바꿔준다. 양수면 그대로 양수로 나온다.
* `±0` 는 항상 `0` 이 반환된다.
* `±INFINITY` 는 항상 `inf` 가 반환된다.
* `NaN` 은 항상 `NaN` 이 반환된다.

```c
#include <stdio.h>
#include <math.h>

int main(int argc, char *argv[]) {
    printf("|PI|        : %f\n", fabs(3.14159));
    printf("|-PI|       : %f\n", fabs(-3.14159));
    printf("|-0|        : %f\n", fabs(-0.0));
    printf("|-INFINITY| : %f\n", fabs(-INFINITY));
    printf("|NaN|       : %f\n", fabs(NAN));
    return 0;
}

// |PI|        : 3.141590
// |-PI|       : 3.141590
// |-0|        : 0.000000
// |-INFINITY| : inf
// |NaN|       : nan
```

## 참고
*  **[[abs, labs, llabs, imaxabs|C-Func-abs]]** ~ 정수 절대값
*  **[[cabs, cabsf, cabsl|C-Func-cabs]]** ~ 복소수 절대값
