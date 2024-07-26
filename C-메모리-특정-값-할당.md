## 메모리를 특정 값으로 설정하기
```
#include <string.h>
memset(포인터, 설정할값, 바이트크기);
```
malloc 은 메모리를 확보만 할 뿐 초기화하지 않는다. malloc 직후 메모리는 쓰레기값으로 채워져 있다. 보통은 특정 값으로 바로 할당하기 때문에 굳이 초기화 할 필요가 없고, 초기화가 필요하다면 `calloc`을 이용해 채우면 된다. memset 은 특정 값으로 채우는 함수로, 0으로 채우면 초기화한 것이나 다름없다.
```c
#include <stdio.h>
#include <stdlib.h>   /* malloc, free */
#include <string.h>   /* memset */

int main(int argc, char *argv[]) {
    long long *numPtr = malloc(sizeof(long long));
    memset(numPtr, 0x27, 8);
    printf("0x%llx\n", *numPtr);
    // 0x2727272727272727    : 27이 8개 들어감
    
    free(numPtr);
    return 0;
}
```
위 코드에서 초기화가 필요한 경우라면 다음처럼 하면 된다.
```c
memset(numPtr, 0x0, sizeof(long long));

// 포인터의 크기와 자료형의 크기를 헷갈리면 안 된다.
// 포인터의 크기는 메모리 주소의 크기일 뿐, 실제 메모리가 차지하는 크기가 아니다.
memset(numPtr, 0x0, sizeof(long long *)); /** WRONG **/
```
