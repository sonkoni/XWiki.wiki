함수에서 포인터 매개변수 사용하기
====================
## 함수에 포인터를 넘겨서 변화시키기
함수의 반환값을 하나만 반환할 수 있는데, 이처럼 매개변수를 포인터로 사용하면 함수 밖에 있는 값을 함수가 만질 수 있으므로 함수가 여러 개의 값을 반환하는 것과 동일한 효과를 낸다.
```c
#include <stdio.h>

void swapNumber(int *a, int *b) {
    // 역참조를 이용하여 값을 변화시킨다
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main(int argc, char *argv[]) {
    int a = 3;
    int b = 7;

    swapNumber(&a, &b);
    printf("a: %d, b: %d\n", a, b);

    return 0;
}
// a: 7, b: 3
```
typedef 나 define 을 이용하면 함수 선언을 좀더 명확하게 할 수 있다. 대개 이 경우 매크로가 선호된다.
```c
typedef int *       InOutIntRef;
void swapNumber(InOutIntRef a, InOutIntRef b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
```
```c
// 이 경우가 좀더 많이 쓰임
#define INOUT_INT_REF     int *
void swapNumber(INOUT_INT_REF a, INOUT_INT_REF b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
```


## void 포인터 매개변수
```c
#include <stdio.h>

void swapValue(void *a, void *b, enum Type t) {
    switch (t) {
        case TypeChar: {
            char temp = *(char *)a;
            *(char *)a = *(char *)b;
            *(char *)b = temp;
        } break;
        case TypeFloat: {
            float temp = *(float *)a;
            *(float *)a = *(float *)b;
            *(float *)b = temp;
        } break;
        default:{
            int temp = *(int *)a;
            *(int *)a = *(int *)b;
            *(int *)b = temp;
        } break;

    }
}

int main(int argc, char *argv[]) {
    char c1 = 'a';
    char c2 = 'b';
    swapValue(&c1, &c2, TypeChar);
    printf("=> %c, %c\n", c1, c2);
    // => b, a

    int i1 = 5;
    int i2 = 7;
    swapValue(&i1, &i2, TypeInt);
    printf("=> %d, %d\n", i1, i2);
    // => 7, 5

    float f1 = 5.5f;
    float f2 = 7.7f;
    swapValue(&f1, &f2, TypeFloat);
    printf("=> %f, %f\n", f1, f2);
    // => 7.700000, 5.500000

    return 0;
}
```
위에꺼는 좀 지저분하다. 아래처럼 쓰자.
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void swapValue(void *a, void *b, int width) {
    void *t = malloc(width);
    memcpy(t, a, width);
    memcpy(a, b, width);
    memcpy(b, t, width);
    free(t);
}

int main(int argc, char *argv[]) {
    char c1 = 'a';
    char c2 = 'b';
    swapValue(&c1, &c2, sizeof(char));
    printf("=> %c, %c\n", c1, c2);
    // => b, a
    
    int i1 = 5;
    int i2 = 7;
    swapValue(&i1, &i2, sizeof(int));
    printf("=> %d, %d\n", i1, i2);
    // => 7, 5
    
    float f1 = 5.5f;
    float f2 = 7.7f;
    swapValue(&f1, &f2, sizeof(float));
    printf("=> %f, %f\n", f1, f2);
    // => 7.700000, 5.500000
    
    return 0;
}
```


## 이중 포인터 매개변수
Ref 가 아니라 Value 로 복사된다. 따라서 이중포인터를 매개변수로 받는다는 것은 포인터를 변화시키겠다는 의미이다. \
함수 안에서는 매개변수 `void **ptr`를 역참조하여 `void *ptr`이 되도록 만든 다음 이를 변화시킨다.

```c
#include <stdio.h>
#include <stdlib.h>

void allocMemory(void **ptr, int size) {
    *ptr = malloc(size);
}

int main(int argc, char *argv[]) {
    long *numPtr;
    
    // numPtr은 * 포인터이다. &를 사용하여 이 변수의 자체 주소를 뽑아내서 인자로 넣으면
    // 컴파일리는 allocMemory 함수의 매개별수 ptr 에 복사로 넘긴다.
    //   void **ptr = &numPtr;
    // 이렇게 numPtr 의 주소가 Value 로 매개변수에 복사되는 것이다.
    allocMemory((void **)&numPtr, sizeof(long));
    *numPtr = 10;
    
    printf("=> %ld\n", *numPtr);
    free(numPtr);
    
    return 0;
}
```

#### 삼중 포인터도 마찬가지다.
행렬을 만들어보자
```c
#include <stdio.h>
#include <stdlib.h>

void allocMatrix(void ***ptr, int m, int n, int elementSize) {
    *ptr = malloc(sizeof(void *) * m);
    for (int i = 0; i < m; i++) {
        (*ptr)[i] = malloc(elementSize * n);
    }
}

void freeMatrix(void ***ptr, int m) {
    for (int i = 0; i < m; i++) {
        free((*ptr)[i]);
    }
}

int main(int argc, char *argv[]) {
    short **matrix;
    allocMatrix((void ***)&matrix, 3, 3, sizeof(short));
    matrix[0][0] = 10;
    matrix[1][1] = 20;
    matrix[2][2] = 33;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            printf("%4d", matrix[i][j]);
        }
        printf("\n");
    }
    free(matrix);
    return 0;
}
// 10   0   0
//  0  20   0
//  0   0  33
```


## 문자열 매개변수
문자열은 포인터나 배열로 전달할 수 있다.

```c
#include <stdio.h>

// 문자열 포인터로 받을 때
void helloString(char *str) {
    printf("=> 1. Hello, %s\n", str);
}

// 문자열 배열을 받을 때. 단, 대괄호 안의 배열 크기는 생략한다.
void worldString(char str[]) {
    printf("=> 2. Hello, %s\n", str);
}

int main(int argc, char *argv[]) {
    helloString("World!");
    worldString("World!");
    
    char s1[10] = "Hohoho";
    helloString(s1);
    worldString(s1);
    
    return 0;
}
```
