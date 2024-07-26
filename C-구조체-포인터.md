구조체 포인터
====================
```
== 할당 ==
    struct 구조체이름 *포인터이름 = malloc(sizeof(struct 구조체이름));
    구조체별칭 *포인터이름 = malloc(sizeof(구조체별칭));

== 해제 ==
    free(포인터);

== 구조체 포인터의 멤버 접근 ==
구조체 포인터는 . 으로 접근이 안 되고 -> 으로 접근한다.
. 으로 접근하기 위해서는 구조체 포인터를 역참조하면 된다.
    ptr->age;
    (*ptr).age;  // ptr 을 역참조하여 age 멤버 접근
                 // 주의 괄호 없이 그냥 *ptr.age 라고 쓰면 ptr의 age 멤버를 빼와서, 그 age 를 역참조한다는 의미임
                 // 즉, 구조체 포인터의 역참조가 아니라, 구조체 멤버가 포인터일 때 역참조 하는 방법이다.(아래 참고)

== 구조체의 멤버가 포인터일 때 역참조 ==
구조체의 멤버가 포인터일 때 역참조하려면 맨 앞에 *를 붙이면 된다.
이때 구조체 변수 앞에 *가 붙어 있더라도 멤버의 역참조이지 구조체 변수의 역참조가 아니라는 점을 명심(공용체도 동일)
    *구조체멤버변수.멤버
    *구조체포인터->멤버

== 구조체 포인터에 구조체 변수의 주소 할당 ==
구조체 포인터에는 & 로 구조체 변수의 메모리주소를 구해서 할당할 수 있다.
    구조체포인터 = &구조체변수;
```

## 구조체 동적 메모리 할당
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct Person_t {
    char name[20];
    int age;
    char address[100];
} Person;

int main(int argc, char *argv[]) {
    // 구조체 포인터 선언; 메모리에 할당
    struct Person_t *p1 = malloc(sizeof(struct Person_t));
    // 화살표 연산자로 구조체 포인터의 멤버 접근
    strcpy(p1->name, "Leonardo DiCaprio");
    p1->age = 47;
    strcpy(p1->address, "Hollywood, USA");
    // 출력
    printf("1 => %s, %d, %s\n", p1->name, p1->age, p1->address);
    // 1 => Leonardo DiCaprio, 47, Hollywood, USA
    // ---------------------------------

    // 별칭으로 할당
    Person *p2 = malloc(sizeof(Person));
    // 역참조로 멤버 접근
    strcpy((*p2).name, "Dwayne Johnso");
    (*p2).age = 50;
    strcpy((*p2).address, "Hollywood, USA");
    // 출력
    printf("2 => %s, %d, %s\n", (*p2).name, (*p2).age, (*p1).address);

    // 2 => Dwayne Johnso, 50, Hollywood, USA
    // ---------------------------------

    // 해제
    free(p1);
    free(p2);

    return 0;
}
```

## 구조체의 멤버가 포인터일 때 역참조
포인터로 된 구조체멤버를 접근할 때에는 `*` 의 괄호 여부에 따라 의미가 달라질 수 있다. `*` 는 우선순위가 낮다.
```c
#include <stdio.h>
#include <stdlib.h>

struct Data_t {
    char c;
    int *numPtr;  // 포인터
};

int main(int argc, char *argv[]) {
    int num1 = 10;
    struct Data_t d1;
    struct Data_t *d2 = malloc(sizeof(struct Data_t));

    d1.numPtr = &num1;
    d2->numPtr = &num1;

    // 포인터에서 * 연산자는 접근(. 와 ->)보다 우선순위가 낮다.
    // 따라서 아래와 같은 역참조 대상이 누구인지 잘 봐야 한다.
    printf("%d\n", *d1.numPtr);     // 구조체의 멤버를 역참조(즉 d1의 numPtr이 역참조됨)
    printf("%d\n", *d2->numPtr);    // 구조체 포인터의 멤버를 역참조(즉 d2의 numPtr이 역참조됨)
    d2->c = 'a';
    printf("%c\n", (*d2).c);        // 구조체변수가 역참조됨(즉, d2 가 역참조됨)
    printf("%d\n", *(*d2).numPtr);  // 구조체포인터를 역참조하여 numPtr에 접근한 뒤 다시 역참조.

    free(d2);

    return 0;
}
// 10
// 10
// a
// 10
```
```
                ╔  Data_t d1  ╗
                ║┌───────────┐║
                ║│  char c   │║
                ║╞═══════════╡║    ┌──────────┐
*d1.numPtr      ║│int *numPtr├╫────┼─▶░░░10░░░│
└─────┘         ╚└───────────┘╝    └──────────┘


                ┌──────────┐   ╔═ Data_t *d2 ╗
*d2->numPtr     │    d2    ├──▶║┌───────────┐║
└─────┘         └──────────┘   ║│  char c   │║
  ┌┐                           ║╞═══════════╡║    ┌──────────┐
*(*d2).numPtr                  ║│int *numPtr├╫────┼─▶░░░10░░░│
└────────┘                     ╚└───────────┘╝    └──────────┘


 ┌┐             ┌──────────┐   ╔  Data_t *d2 ╗
(*d2).c         │    d2    ├──▶║┌───────────┐║
                └──────────┘   ║│░░░char c░░│║
                               ║╞═══════════╡║
                               ║│int *numPtr│║
                               ╚└───────────┘╝
```

## 구조체 포인터에 구조체 변수 주소 할당
```
구조체 포인터에는 & 로 구조체 변수의 메모리주소를 구해서 할당할 수 있다.
    구조체포인터 = &구조체변수;
```
구조체 포인터를 동적메모리에 할당하지 않고 그냥 구조체 포인터로 사용하는 방법이다.
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Person_t {
    char name[20];
    int age;
} Person;

int main(int argc, char *argv[]) {
    Person p1;
    Person *ptr;

    ptr = &p1;  // p1의 주소를 ptr 에 할당.

    // 멤버접근
    ptr->age = 10;

    // 확인
    printf("=> %d\n", p1.age);    // 구조체 변수의 멤버값 출력
    printf("=> %d\n", ptr->age);  // 구조체 포인터의 멤버값 출력

    return 0;
}
// => 10
// => 10
```
```
┌──────────┐   ╔      p1     ╗
│    ptr   ├──▶║┌───────────┐║
└──────────┘   ║│char *name │║
               ║╞═══════════╡║
               ║│  int age  │║
               ╚└───────────┘╝
```
