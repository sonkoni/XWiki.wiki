> [[stdlib.h|C-stdlib.h]]

malloc
====================
동적 메모리 할당
```c
void *   malloc(size_t size);
// size : 할당한 메모리 Bytes.
// 성공하면 메모리에 새로 할당된 포인터를 반환한다. 실패하면 NULL 반환
// 메모리 공간을 확보만 할 뿐 초기화하지 않음. 쓰레기값으로 채워져 있다.
// 만약 size 에 음수를 할당하면 NULL 포인터가 반환된다. 반드시 양수로 넣어야 한다.
// thread-safe 하다.
```
보통은 `malloc ──▶ 사용 ──▶ free` 패턴으로 사용한다.
```c

#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    int *numPtr;
    numPtr = malloc(sizeof(int));  // int 크기(4바이트)로 동적 메모리 만들고 첫 영역 주소를 numPtr에 저장.
    printf("=> %p\n", numPtr);     // numPtr에 저장된 값 출력: malloc 으로 만들어 저장한 메모리주소 출력됨
    
    *numPtr = 10;                  // 역참조하여 value 할당하기
    printf("=> %d\n", *numPtr);    // 역참조하여 value 불러오기
    
    free(numPtr);                  // numPtr에 저장된 `메모리주소`를 해제한다.
    return 0;
}
// => 0x6000032b4030
// => 10
```

## 참고
*  **[[calloc|C-Func-calloc]]**      ~ 동적 메모리 확보하며 초기화
*  **[[realloc|C-Func-realloc]]**    ~ 동적 메모리 재할당
*  **[[free|C-Func-free]]**          ~ 동적 메모리 해제
