함수 포인터
====================
```
함수 포인터
    반한값자료형 (*함수포인터이름)(매개변수자료형1, 매개변수자료형2, ...);

보통은 typedef 를 많이 이용한다.
```

C에서는 함수 이름이 그 함수의 포인터이다. 함수 포인터란, 함수의 주소를 저장하고 있는 포이터이다.
```c
#include <stdio.h>
void Hello(void) {}
int main(int argc, char *argv[]) {
    printf("=> %p\n", Hello);  // 함수의 이름은 함수의 주소이다.
    return 0;
}
// => 0x10df9ef40
```

## 함수 포인터 사용하기
```c
#include <stdio.h>

void Hello(void) {
    printf("HELLO\n");
}
void World(void) {
    printf("WORLD\n");
}

int main(int argc, char *argv[]) {
    void (*fp)();   // 함수 포인터 변수 선언
    fp = Hello;     // 변수에 함수 주소 저장
    fp();

    fp = World;     // 형태가 같다면 fp 에 재할당 가능
    fp();

    return 0;
}
// HELLO
// WORLD
```

## 반환값과 매개변수가 있는 함수 포인터
```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int mul(int a, int b) {
    return a * b;
}

int main(int argc, char *argv[]) {
    int (*fp)(int, int);   // 함수 포인터 변수 선언
    fp = add;
    printf("=> %d\n", fp(3, 5));

    fp = mul;
    printf("=> %d\n", fp(3, 5));

    return 0;
}
// => 8
// => 15
```
