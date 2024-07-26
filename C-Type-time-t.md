> [[time.h|C-time.h]]

time_t
====================
```c
typedef long time_t;
```
초 단위 integer 타입이다.

```c
#include <stdio.h>
#include <time.h>
#include <stdint.h>

int main(int argc, char *argv[]) {
    time_t cur = time(NULL);
    printf("=> %ld\n", cur); // long
    printf("=> %jd\n", (intmax_t)cur);
    
    return 0;
}
// => 1653617272
// => 1653617272
```