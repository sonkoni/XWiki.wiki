> [[time.h|C-time.h]]

time
====================
```c
time_t time( time_t *arg );
// arg : 시간이 저장될 포인터
// 현재에 대한 유닉스 인터벌 초를 반환. 
// 리턴값도 atg 에 저장되며, arg 가 NULL이면 저장되지 않는다. 
// 캘린더 시간을 사용할 수 없는 등의 오류가 생기면 time_t 에 -1 이 저장된다.
```
1970년 01월 01일 00시 00분 00초 를 기점으로 흐르는 시간을 epoch time 이라고 한다. time 함수는 epoch time 이후 현재의 인터벌 초(seconds)를 반환한다.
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
// => 1653618423
// => 1653618423
```