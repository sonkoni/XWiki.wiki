함수에서 구조체 매개변수
====================
## 일반 Value 전달과 똑같다.
함수의 매개변수에 복사되어서 넘어가기 때문에, 함수에서 매개변수로 받은 구조체를 고쳐도 본체의 구조체와 별개이다. 밸류 카피의 특성 그대로이다. 그 외 특별한 거 없음.
```
복합리터럴 구조체 넘기기
    (struct 구조체이름){.멤버이름 = 값, .멤버이름 = 값}
    (struct 구조체이름){값1, 값2}
```
```c
#include <stdio.h>
#include <string.h>

struct Person {
    char name[20];
    int age;
};

void printPerson(struct Person p) {
    printf("=> name:%s, age:%d\n", p.name, p.age);
}

int main(int argc, char *argv[]) {
    struct Person h;
    strcpy(h.name, "James");
    h.age = 39;
    printPerson(h);

    printPerson((struct Person){"Elvis", 25});  // 복합리터럴 구조체로 넘기기
    return 0;
}
// => name:James, age:39
// => name:Elvis, age:25
```

## 구조체 포인터 매개변수
이 역시 밸류를 포인터로 넘기는 것과 똑같다. 포인터로 넘어갔기 때문에 함수에서 값을 고치면 본체의 값도 변경된다는 뜻이다.
```
포인터에 복합리터럴 구조체 넘기기
    &(struct 구조체이름){.멤버이름 = 값, .멤버이름 = 값}
    &(struct 구조체이름){값1, 값2}
```
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

struct Person {
    char name[20];
    int age;
};

void setPerson(struct Person *p) {
    strcpy(p->name, "James");
    p->age = 40;
}

void printPerson(struct Person *p) {
    printf("=> name:%s, age:%d\n", p->name, p->age);
}

int main(int argc, char *argv[]) {
    // 포인터에 지역변수로 선언된 구조체를 넘기기
    struct Person h;
    setPerson(&h);
    printf("=> name:%s, age:%d\n", h.name, h.age);

    // 포인터에 복합리터럴 구조체를 넘기기
    printPerson(&(struct Person){"Elvis", 25});

    // 메모리 할당하여 그 포인터를 넘기기
    struct Person *y = malloc(sizeof(struct Person));
    setPerson(y);
    printPerson(y);
    free(y);

    return 0;
}
// => name:James, age:40
// => name:Elvis, age:25
// => name:James, age:40
```

#### 구조체 별칭
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

typedef struct Person {
    char name[20];
    int age;
} Person, *PersonPtr;

void printPerson(Person *p) {
    printf("=> name:%s, age:%d\n", p->name, p->age);
}

int main(int argc, char *argv[]) {
    PersonPtr y = malloc(sizeof(Person));
    strcpy(y->name, "James");
    y->age = 40;
    printPerson(y);
    free(y);

    return 0;
}
// => name:James, age:40
```