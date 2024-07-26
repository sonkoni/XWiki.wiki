> [[time.h|C-time.h]]

clock_t
====================
CPU의 clock 을 나타내는 단위
```c
typedef unsigned long clock_t;
```
```c
#include <stdio.h>
#include <time.h>

int main(int argc, char *argv[]) {
    clock_t ticks = clock();
    printf("시작: %lu\n", ticks);
    ticks = clock();
    printf("종료: %lu\n", ticks);
    return 0;
}
// 시작: 19978
// 종료: 20006
```

