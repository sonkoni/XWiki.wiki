구조체 포인터 연산
====================
구조체 포인터도 포인터 연산을 할 수 있다.
```
    (포인터 + 값)->멤버
    (포인터 - 값)->멤버
```
```c
#include <stdio.h>

struct Data {
    int num1;
    int num2;
};

int main(int argc, char *argv[]) {
    struct Data d[3] = {{10, 20}, {11, 21}, {12, 22}}; // 구조체 배열 선언
    struct Data *ptr;

    ptr = d; // 첫 번째 배열요소에 있는 구조체 주소를 포인터에 저장

    printf("%d %d\n", (ptr + 1)->num1, (ptr + 1)->num2); // 포인터 연산으로 1번 인덱스의 구조체에서 멤버 접근
    printf("%d %d\n", (ptr + 2)->num1, (ptr + 2)->num2); // 포인터 연산으로 2번 인덱스의 구조체에서 멤버 접근

    return 0;
}
// 11 21
// 12 22
```

## 구조체가 void 포인터에 들어있을 때, 캐스팅 하여 접근
```
    ((struct 구조체이름)포인터 + 값)->멤버
    ((struct 구조체이름)포인터 - 값)->멤버
```
```c
#include <stdio.h>
#include <stdlib.h> /* malloc, free */
#include <string.h> /* memcpy */

struct Data {
    int num1;
    int num2;
};

int main(int argc, char *argv[]) {
    void *ptr = malloc(sizeof(struct Data) * 3);

    ((struct Data *)ptr)->num1 = 10;
    ((struct Data *)ptr)->num2 = 20;

    ((struct Data *)ptr + 1)->num1 = 11;
    ((struct Data *)ptr + 1)->num2 = 21;

    ((struct Data *)ptr + 2)->num1 = 12;
    ((struct Data *)ptr + 2)->num2 = 22;

    // 동적 메모리가 구조체 배열의 형태와 같은지 확인하기 위해 동적 메모리의 내용을 구조체 배열에 복사
    struct Data d[3];
    memcpy(d, ptr, sizeof(struct Data) * 3);

    // 확인
    printf("(%d, %d), (%d, %d), (%d, %d)\n", d[0].num1, d[0].num2,
                                             d[1].num1, d[1].num2,
                                             d[2].num1, d[2].num2);
    printf("(%d, %d), (%d, %d), (%d, %d)\n", ((struct Data *)ptr)->num1, ((struct Data *)ptr)->num2,
                                         ((struct Data *)ptr + 1)->num1, ((struct Data *)ptr + 1)->num2,
                                         ((struct Data *)ptr + 2)->num1, ((struct Data *)ptr + 2)->num2);

    free(ptr);
    return 0;
}
// (10, 20), (11, 21), (12, 22)
// (10, 20), (11, 21), (12, 22)
```
