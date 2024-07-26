> [[math.h|C-math.h]] | [[tgmath.h|C-tgmath.h]]

fmod, fmodf, fmodl
==============================
실수의 나머지

```c
float       fmodf(float x, float y);
double      fmod(double x, double y);
long double fmodl( ong double x, long double y);

#define     fmod(x, y)   // tgmath.h

// x        나누어지는 수
// y        나누는 수
// 성공하면 실수의 나머지를 반환한다.
```
결과가 양수인지 음수인지 부호는 `나누어지는 수`를 따라간다.
```c
#include <stdio.h>
#include <math.h>

int main(int argc, char *argv[]) {
    printf("fmod(+5.1, +3.0) = %.1f\n", fmod(5.1,3));
    printf("fmod(-5.1, +3.0) = %.1f\n", fmod(-5.1,3));
    printf("fmod(+5.1, -3.0) = %.1f\n", fmod(5.1,-3));
    printf("fmod(-5.1, -3.0) = %.1f\n", fmod(-5.1,-3));
    
    return 0;
}
// fmod(+5.1, +3.0) = 2.1         5.1을  3.0으로 나눈 나머지 실수
// fmod(-5.1, +3.0) = -2.1       -5.1을  3.0으로 나눈 나머지 실수
// fmod(+5.1, -3.0) = 2.1         5.1을 -3.0으로 나눈 나머지 실수
// fmod(-5.1, -3.0) = -2.1       -5.1을 -3.0으로 나눈 나머지 실수
```
