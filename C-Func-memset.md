> [[string.h|C-string.h]]

memset
====================
메모리 블록을 1바이트 단위로 특정 값으로 채운다
```c
void * memset(void *dest, int ch, size_t count);
// dest: 대상 포인터
// ch: 설정할 값. ⚠️ 주의. int 형이지만 unsigned char 로 해석된다.
// count: 바이트 크기
// 값 설정이 끝난 포인터를 반환
```
> ⚠️ 주의: 메모리 블록을 채우는 기준은 1byte(8bit) 이기 때문에, `0`이 아닌 다른 값으로 메모리를 초기화 하려고 할 때 문제가 발생한다. \
>         `0` 으로 초기화가 목적이라면 어느 자료형이든 ok. \
>         `0이 아닌 특정 값`을 초기화할 때에는 대상 포인터가 `char * / unsigned char *` 이어야 한다.

보통 힙에 올라간 자료를 특정 문자 혹은 숫자로 채우는 데 사용한다. 
```c
#include <stdio.h>
#include <stdlib.h>   /* malloc, free */
#include <string.h>   /* memset */

int main(int argc, char *argv[]) {
    int *numPtr = malloc(sizeof(int) * 4);
    memset(numPtr, 0x0, sizeof(int) * 4);
    for (int i = 0; i < 4; i++) {
        printf("%d ", numPtr[i]);
    }
    free(numPtr);
    return 0;
}
// 0 0 0 0 

// 초기화가 필요할 때 보통 이렇게 한다.
int *vPtr = malloc(sizeof(int));
memset(vPtr, 0x0, sizeof(int));
// 포인터의 크기와 자료형의 크기를 헷갈리면 안 된다.
// 포인터의 크기는 메모리 주소의 크기일 뿐, 실제 메모리가 차지하는 크기가 아니다.
memset(vPtr, 0x0, sizeof(int *)); /** WRONG **/
```


스택에 있는 배열도 가능하다.
```c
#include <stdio.h>
#include <string.h>   /* memset */

int main(int argc, char *argv[]) {
    char arr[] = "Hello World";
    printf("=> %s\n", arr);
    
    memset(arr, 'c', sizeof(arr) - 1); // `\n` 공간 하나 빼주기
    printf("=> %s\n", arr);
    return 0;
}
// => Hello World
// => ccccccccccc
```
이걸 이용하면 배열초기화 할 때 for 를 돌리지 않고 바로 `memset(arr, 0, sizeof(arr));` 할 수도 있다.

## 초기화할 때 조심
memset 은 채울 값을 int 로 요구하지만 내부에서는 unsigned char 로 해석하며, 메모리 블록을 1바이트 단위로 채운다. 즉, 이 함수는 char 를 채우기 위해 나온 것이다. 그런 녀석을 다른 자료형에서 써먹으려면 주의를 해야 한다. 코드를 보라.
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    int arr[4];
    memset(arr, 1, sizeof(int) * 4);
    for (int i = 0; i < 4; i++) {
        printf("%08x ", arr[i]);
    }
    return 0;
}


위 코드에서 1로 채워달라고 했을 때 우리가 기대하는 것은 int형 각 인덱스가 1로 차는 것이다.

index    0                1                2                3
|------ int -----|------ int -----|------ int -----|------ int -----|
╔════════════════╦════════════════╦════════════════╦════════════════╗
║[00][00][00][01]║[00][00][00][01]║[00][00][00][01]║[00][00][00][01]║
╚════════════════╩════════════════╩════════════════╩════════════════╝

그러나 실제로는 바이트 당 1이 채워지므로 다음처럼 되어버린다.(int는 4바이트)
╔════════════════╦════════════════╦════════════════╦════════════════╗
║[01][01][01][01]║[01][01][01][01]║[01][01][01][01]║[01][01][01][01]║
╚════════════════╩════════════════╩════════════════╩════════════════╝

만약 자료형이 char 였다면 아무 문제가 안 생긴다.
|char|char|char|char|
╔════╦════╦════╦════╗
║[01]║[01]║[01]║[01]║
╚════╩════╩════╩════╝
```

