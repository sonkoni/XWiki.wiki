공용체 별칭과 포인터
====================
선언 형식은 구조체와 똑같다.
```c
typedef union 공용체이름 {
    자료형 멤버이름;
} 공용체별칭;

== 공용체 별칭 선언 ==
공용체별칭 변수이름;

== 별칭만 있는 익명 공용체 정의 ==
typedef union {
    자료형 멤버이름;
} 공용체별칭;

== 별칭 따로 선언 ==
union 공용체이름 {
    자료형 멤버이름;
};
typedef union 공용체이름 공용체별칭;

== 공용체 선언하며 변수 설정 ==
union 공용체이름 {
    자료형 멤버이름;
} 변수이름;

== 공용체 포인터 선언 ==
union 공용체이름 *포인터이름 = malloc(sizeof(union 공용체이름));
공용체별칭 *포인터이름 = malloc(sizeof(공용체별칭));
````

## 포인터 사용 예시; 구조체랑 똑같다.
```c
#include <stdio.h>
#include <stdlib.h>  /* malloc, free */
#include <string.h>  /* strcpy */

union Box {
    short candy;
    float snack;
    char doll[8];
};

int main(int argc, char *argv[]) {
    union Box *b1 = malloc(sizeof(union Box));
    printf("%zu\n", sizeof(union Box));

    strcpy(b1->doll, "bear");

    printf("%d\n", b1->candy);
    printf("%f\n", b1->snack);
    printf("%s\n", b1->doll);

    free(b1);
    return 0;
}
// 8
// 25954
// 4464428256607938511036928229376.000000
// bear
```

별칭 사용이나, 공용체 지역변수에서 `&`로 직접 꽂아서 사용하는 것도 구조체랑 똑같다.
```c
#include <stdio.h>
#include <stdlib.h>  /* malloc, free */
#include <string.h>  /* strcpy */

typedef union Box {
    short candy;
    float snack;
    char doll[8];
} Box;

int main(int argc, char *argv[]) {
    Box *b1 = malloc(sizeof(Box));
    strcpy(b1->doll, "bear");
    printf("%zu %s\n", sizeof(Box), b1->doll);
    free(b1);

    Box b2; Box *ptr;
    ptr = &b2;
    strcpy(ptr->doll, "Tiger");
    printf("%s %s\n", b2.doll, ptr->doll);

    return 0;
}
// 8 bear
// Tiger Tiger
```
