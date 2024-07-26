> [[unistd.h|C-unistd.h]]

sleep
====================
```c
unsigned int   sleep(unsigned int seconds);
// seconds: 잠자기 할 초
// 남은 시간을 반환한다. 때문에 정상적으로 잠자기가 끝났을 때 반환되는 값은 0이 된다.
```
Thread safety 하다. 왜냐면 해당 Thread 를 지정 초동안 점유하고 잠그기 때문이다.

```c
#include <stdio.h>
#include <time.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    printf("time: %ld\n", time(NULL));
    unsigned int result =  sleep(3);
    printf("time: %ld, result: %d \n", time(NULL), result);
    return 0;
}
// time: 1653627275
// time: 1653627278, result: 0
```
