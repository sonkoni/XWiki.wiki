> [[unistd.h|C-unistd.h]]

usleep
====================
지정 마이크로 초 동안 잠자기(1000000μs == 1s)
```c
int   usleep(useconds_t microseconds);
// microseconds: 잠자기 할 마이크로초(1000000μs == 1s)
// 남은 시간을 반환한다. 때문에 정상적으로 잠자기가 끝났을 때 반환되는 값은 0이 된다.
```
Thread safety 하다. 왜냐면 해당 Thread 를 지정 마이크로초 동안 점유하고 잠그기 때문이다.

```c
#include <stdio.h>
#include <time.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    printf("time: %ld\n", time(NULL));
    unsigned int result = usleep(5000000); // 5초
    printf("time: %ld, result: %d \n", time(NULL), result);
    return 0;
}
//time: 1655859791
//time: 1655859796, result: 0 
```
