> [[math.h|C-math.h]] | [[tgmath.h|C-tgmath.h]]

pow, powf, powl
==============================
실수 거듭제곱(xⁿ)

```c
float powf(float base, float exponent);
double pow(double base, double exponent);
long double powl(long double base, long double exponent);

#define pow(base, exponent )  // tgmath.h

// base      밑
// exponent  지수
// 거급제곱(xⁿ)을 반환
```

## 일반적인 사용
```c
#include <stdio.h>
#include <math.h>
int main(int argc, char *argv[]) {
    // typical usage
    printf("pow(2, 10) = %f\n", pow(2,10));
    printf("pow(2, 0.5) = %f\n", pow(2,0.5));
    printf("pow(-2, -3) = %f\n", pow(-2,-3));
    return 0;
}
// pow(2, 10) = 1024.000000
// pow(2, 0.5) = 1.414214
// pow(-2, -3) = -0.125000
```