가변길이 배열과 메모리 할당
====================
```
== 가변길이 배열 ==
자료형 배열이름[정수변수];

=== 메모리에 배열 할당 ===
자료형 *포인터이름 = malloc(sizeof(자료형) * 가로갯수);

== 인덱스는 역참조와 동일 ==
포인터이름[인덱스]
포인터이름[인덱스] = 값;

== 포인터 연산 ==
포인터이름[0] == *포인터이름
포인터이름[인덱스]  ==  *(배열이름 + 인덱스) == 인덱스[배열이름]
```


## 가변배열(c99부터 지원)
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int size;
    printf("size: ");
    scanf("%d", &size);
    int numArr[size];    // 스택에 가변길이 배열 선언
    for (int i = 0; i < size; i++) {
        printf("%2d ", i);
    }
    return 0;
}
// size: 5
//  0  1  2  3  4
```

## 포인터를 배열처럼 사용
```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    int *numPtr = malloc(sizeof(int) * 10);
    *numPtr = 10;           // == numPtr[0]
    *(numPtr + 1) = 20;     // == numPtr[1]
    numPtr[5] = 30;
    numPtr[9] = 40;

    printf("0: %d\n", numPtr[0]);
    printf("1: %d\n", numPtr[1]);
    printf("5: %d\n", *(numPtr + 5));
    printf("9: %d\n", *(numPtr + 9));

    free(numPtr);

    return 0;
}
// 0: 10
// 1: 20
// 5: 30
// 9: 40
```

## 가변길이로 메모리 할당
```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    int size;
    printf("size: ");
    scanf("%d", &size);

   // 입려한 길이만큼 메모리에 할당하여 포인터로 받음. 이를 배열로 사용함.
    int *numPtr = malloc(sizeof(int) * size);
    for (int i = 0; i < size; i++) {
        numPtr[i] = i + 10;
    }
    for (int i = 0; i < size; i++) {
        printf("idx %d: %d\n", i, numPtr[i]);
    }

    free(numPtr);

    return 0;
}
// size: 5
// idx 0: 10
// idx 1: 11
// idx 2: 12
// idx 3: 13
// idx 4: 14
```

## 배열과 포인터연산
배열첨자 `[]` 는 교환법칙으로 포인터 연산과 동일하다. \
따라서 `numPtr[3] == *(numArr + 3) == 3[numArr]` 는 성립한다.
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    int arr[] = {10, 11, 12, 13, 14};
    
    printf("=> %d\n", arr[3]);
    printf("=> %d\n", 3[arr]);
    printf("=> %d\n", *(arr + 3));

    return 0;
}
// => 13
// => 13
// => 13
```
