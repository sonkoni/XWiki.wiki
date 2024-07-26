```c
struct timespec {
    time_t    tv_sec;    // whole seconds (valid values are >= 0)
    long      tv_nsec;   // nanoseconds (valid values are [0, 999999999])
}
```


```c
#include <stdio.h>
#include <time.h>
#include <stdint.h>

int main(int argc, char *argv[]) {
    struct timespec ts;
    timespec_get(&ts, TIME_UTC);
    char buff[100];
    strftime(buff, sizeof buff, "%D %T", gmtime(&ts.tv_sec));
    printf("Current time: %s.%09ld UTC\n", buff, ts.tv_nsec);
    printf("Raw timespec.time_t: %jd\n", (intmax_t)ts.tv_sec);
    printf("Raw timespec.tv_nsec: %09ld\n", ts.tv_nsec);
    return 0;
}
// Current time: 06/22/22 02:48:29.629689000 UTC
// Raw timespec.time_t: 1655866109
// Raw timespec.tv_nsec: 629689000
```