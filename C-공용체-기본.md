공용체 사용
====================
공용체는 여러 맴버에 동시에 접근하지 않는 경우, 같은 메모리 레이아웃에 멤버를 모아둘 때 사용한다. 특히 임베디드 시스템이나 커널 등에서 사용한다.

공용체는 특별히 머신레벨에서 뭔가 작업하지 않는다면 사용할 일이 거의 없다.

실무에서는 공용체에 값을 저장할 때는 어떤 멤버를 사용할 것인지 미리 정해놓고, 꺼낼 때에도 정해놓은 어떤 멤버에서 값을 꺼내는 식으로 사용한다. 즉, 선물상자 바깥에 어떤 물건이 들어있을지 적어놓고 사용하는 식이다.

메모리 공간을 아낄 수 있지만 사용에 있어서 모호하고 애매하여 실수하기 딱 좋기 때문에 실무에서 잘 사용하지 않는 것이다.
```c
== 구조체 ==
0    1    2         4                   8
├────┼────┼────┬────┼────┬────┬────┬────┤
│char│░░░░│  short  │        int        │
└────┴────┴────┴────┴────┴────┴────┴────┘

== 공용체 ==
가장 큰 자료형의 메모리 공간을 다른 멤버가 공유한다. 
따라서 모든 멤버의 오프셋이 0 이며 공용체의 크기는 가장 큰 자료형의 크기와 일치한다.
0    1    2         4
├────┼────┼────┬────┤
│        int        │
├────┬────┼─────────┘
│  short  │
├────┼────┘
│char│
└────┘

== 공용체 정의 ==
union 공용체이름 {
    자료형 멤버이름;
};

== 공용체 선언 ==
struct 공용체이름 변수이름;
```

## 공용체 만들기
```c
#include <stdio.h>
#include <string.h>  /* memset, strcpy */

union Box {
    short candy;    // 2바이트
    float snack;    // 4바이트
    char doll[8];   // 8바이트
};

int main(int argc, char *argv[]) {
    union Box b1;
    printf("size: %zu\n", sizeof(union Box));
    strcpy(b1.doll, "Hello");
    printf("=> %s\n\n", b1.doll);
    return 0;
}

size: 8
=> Hello
```

## 공용체의 멤버 침범
```c
#include <stdio.h>
#include <string.h>  /* memset, strcpy */

union Box {
    short candy;    // 2바이트
    float snack;    // 4바이트
    char doll[8];   // 8바이트
};

int main(int argc, char *argv[]) {
    union Box b1;

    // 구조체와는 달리 공용체는 어느 한 멤버의 값을 저장하면, 나머지 멤버의 값은 사용할 수 없게 된다.
    // 위와 같이 어느 한 멤버의 값을 넣은 이후에 아래처럼 다른 멤버에 값을 할당하면
    // 공유공간 전체에 영향을 미치므로 자료 전체가 깨져버린다.
    strcpy(b1.doll, "Hello"); // 할당    
    b1.candy = 30;          /*** WRONG ***/
    b1.snack = 3.123456f;   /*** WRONG ***/
    
    printf("=> %d\n", b1.candy);
    printf("=> %f\n", b1.snack);
    printf("=> %s\n\n", b1.doll);
    
    // 한 번에 하나씩 넣고, 쓰면 이상없다.
    strcpy(b1.doll, "World");
    printf("=> %d\n", b1.candy);
    b1.candy = 30;
    printf("=> %d\n", b1.candy);
    b1.snack = 3.123456f;
    printf("=> %f\n", b1.snack);
    
    return 0;
}

// size: 8
//
//=> -6476
//=> 3.123456
//=> ¥ÊG@o
```