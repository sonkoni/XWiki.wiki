> [[math.h|C-math.h]] | [[tgmath.h|C-tgmath.h]]

sqrt, sqrtf, sqrtl
==============================
실수 루트(√x). `제곱근` 이다. 
```c
float       sqrtf(float arg);
double      sqrt(double arg);
long double sqrtl(long double arg);

#define     sqrt(arg)     // tgmath.h

// arg      실수
// 실수 루트(√x)를 반환. 만약 arg 가 음수이면 NaN을 반환.
```
```c
#include <stdio.h>
#include <math.h>
int main(int argc, char *argv[]) {
    printf("sqrt(100) = %f\n", sqrt(100));
    printf("sqrt(2)   = %f\n", sqrt(2));
    
    printf("sqrt(-0)  = %f\n", sqrt(-0.0));
    printf("sqrt(-1)  = %f\n", sqrt(-1.0));
    return 0;
}
// sqrt(100) = 10.000000      == √100
// sqrt(2)   = 1.414214       == √2
// sqrt(-0)  = -0.000000
// sqrt(-1)  = nan

```