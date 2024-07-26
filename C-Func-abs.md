> [[stdlib.h|C-stdlib.h]] | [[inttypes.h|C-inttypes.h]]

abs, labs, llabs, imaxabs
==============================
정수의 절대값 반환(`|x|`)
```c
int         abs(int n);
long       labs(long n);
long long llabs(long long n);

intmax_t imaxabs(intmax_t n);     // inttypes.h

// n: 정수
// 절대값(absolute value)을 반환.
```
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    printf("abs(+3) = %d\n", abs(+3));
    printf("abs(-3) = %d\n", abs(-3));
    return 0;
}
// abs(+3) = 3
// abs(-3) = 3
```