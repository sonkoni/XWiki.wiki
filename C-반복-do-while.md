반복문 do-while 구문은 while 과 똑같지만 코드가 한 번은 먼저 실행된다는 점이 다르다.
```
초기식
do {
  반복코드
  변화식
} while (조건식);  // 세미콜론이 붙는다.
```

```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int i = 0;
    do {
        printf("Hello: %d\n", i++);
    } while (i < 5);
    printf("==종료==\n");
    return 0;
}
// Hello: 0
// Hello: 1
// Hello: 2
// Hello: 3
// Hello: 4
// ==종료==
```

## 무한루프 만들기
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    do {
        int i = 0;
        printf("0~9 입력: ");
        scanf("%d", &i);
        if (!i) {break;}
    } while (1);
    printf("==종료==\n");
    return 0;
}
// 0~9 입력: 2
// 0~9 입력: 4
// 0~9 입력: 6
// 0~9 입력: 0
// ==종료==
```

## 한 번만 실행하기
이건 그냥 do-while 을 안 쓰는 것과 동일하다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int i = 0;
    do {
        printf("Hello: %d\n", i++);
    } while (0);
    printf("==종료==\n");
    return 0;
}
// Hello: 0
// ==종료==
```
