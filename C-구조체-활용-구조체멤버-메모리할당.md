구조체 멤버인 구조체를 메모리에 할당
====================

## 구조체를 메모리 할당
여기서는 구조체가 메모리에 할당되며 `*p1`으로 선언되었기 때문에 `포인터->멤버.멤버` 형태로 접근해야 한다.
```c
#include <stdio.h>
#include <stdlib.h>  /* malloc, free */
#include <string.h>  /* strcpy */

struct Phone {
    int code;
    unsigned int num;
};

struct Person {
    char name[20];
    int age;
    struct Phone ph;
};

int main(int argc, char *argv[]) {
    struct Person *p1 = malloc(sizeof(struct Person));
    
    strcpy(p1->name, "Kim");
    p1->age = 20;
    p1->ph.code = 82;
    p1->ph.num = 23689283;
    
    printf("%s(%d) : %d-%u\n", p1->name, p1->age, p1->ph.code, p1->ph.num);
    free(p1);
    return 0;
}
// Kim(20) : 82-23689283
```

## 구조체 포인터를 멤버로 가질 때
구조체를 메모리에 올리고, 멤버도 메모리에 만들어서 할당한다. 

포인터 `->` 로 접근해야 하므로, 포인터멤버의 경우 `포인터->포인터->멤버` 순으로 접근한다. 아래의 경우 `p1->ph->code` 와 같은 형태가 된다.

해제는 멤버를 먼저 해재하고 컨테이너 역할을 하는 구조체를 해제한다. 순서 지켜야 한다.
```c
#include <stdio.h>
#include <stdlib.h>  /* malloc, free */
#include <string.h>  /* strcpy */

struct Phone {
    int code;
    unsigned int num;
};

struct Person {
    char name[20];
    int age;
    struct Phone *ph; // 멤버가 포인터이다.
};

int main(int argc, char *argv[]) {
    struct Person *p1 = malloc(sizeof(struct Person));
    p1->ph = malloc(sizeof(struct Phone)); // 멤버도 메모리에 올린다.
    
    strcpy(p1->name, "Kim");
    p1->age = 20;
    
    // ph 가 포인터이기 때문에 -> 로 접근한다.
    p1->ph->code = 82;
    p1->ph->num = 23689283;
    
    printf("%s(%d) : %d-%u\n", p1->name, p1->age, p1->ph->code, p1->ph->num);
    
    // 멤버를 먼저 해제하고 구조체를 해제한다.
    free(p1->ph);
    free(p1);
    return 0;
}
// Kim(20) : 82-23689283
```

## 구조체 멤버가 포인터일 경우 앞에 선언만 있어도 유효하다
```c
// Phone 구조체 전방선언
struct Phone;

struct Person {
    char name[20];
    int age;
    struct Phone *ph; // 포인터 멤버일 경우 전방선언만으로도 유효하다.
};                    // 멤버가 일반 구조체 멤버라면 전방선언으로는 안 통한다. 먼저 다 정의되어야 함.

// 전방선언한 Phone 구조체 정의
struct Phone {
    int code;
    unsigned int num;
};
```