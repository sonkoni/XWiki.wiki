구조체 비교
====================

1. `일반 구조체의 경우 == 비교 불가`(지역변수로 할당된 구조체) \
   멤버 모두 비교해야 함. 멤버에 저장된 값이 모두 같다면 두 구조체의 내용은 같다.
2. `구조체 포인터의 경우 == 비교 가능`(다른 스토리지에 있는 구조체를 가리킨다) \
   포인터에 저장된 메모리 주소가 같다면 두 구조체의 내용은 같다. \
   같은 메모리 공간을 가리키는데 저장된 값이 다를 수는 없기 때문이다. \
   만약 한쪽 포인터를 통해 멤버 값을 바꾸면 메모리 내용이 바뀌므로 다른쪽 포인터에서 봤을 때도 바뀐 값이 보이게 되니까.
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Person_t {
    char name[20];
    int age;
};

int main(int argc, char *argv[]) {
    // 지역변수로 설정된 구조체의 비교
    // -----------------------------------
    struct Person_t p1;
    struct Person_t p2;
    strcpy(p1.name, "Hello"); p1.age = 20;
    strcpy(p2.name, "Hello"); p2.age = 20;
    // _Bool isEqual = (p1 == p2);  /*** WRONG : 구조체는 == 로 비교할 수 없다 ***/
    if (strcmp(p1.name, p2.name) == 0 && p1.age == p2.age) {
        printf("P1 == P2    :: %s %d\n", p1.name, p1.age);
    } else {
        printf("P1 != P2\n");
    }
    
    // 구조체를 가리키는 `구조체 포인터`의 비교
    // -----------------------------------
    struct Person_t *pp1;
    struct Person_t *pp2;
    
    pp1 = &p1;
    pp2 = &p1;
    if (pp1 == pp2) {
        printf("PP1 == PP2  :: %s %d\n", pp1->name, pp1->age);
    } else {
        printf("PP1 != PP2\n");
    }
    
    struct Person_t *ptr1 = malloc(sizeof(struct Person_t));
    struct Person_t *ptr2 = malloc(sizeof(struct Person_t));
    strcpy(ptr1->name, "Haha"); ptr1->age = 19;
    strcpy(ptr1->name, "Hoho"); ptr1->age = 18;
    
    if (ptr1 == ptr2) {
        printf("ptr1 == ptr2\n");
    } else {
        printf("ptr1 != ptr2\n");
    }
    
    pp1 = ptr1;
    pp2 = ptr1;
    
    if (pp1 == pp2) {
        printf("pp1 == pp1  :: %s %d\n", pp1->name, pp1->age);
    } else {
        printf("pp1 != pp1\n");
    }
    
    free(ptr1);
    free(ptr2);
    
    return 0;
}
// P1 == P2    :: Hello 20
// PP1 == PP2  :: Hello 20
// ptr1 != ptr2
// pp1 == pp1  :: Hoho 18
```
