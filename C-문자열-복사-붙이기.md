문자열 복사하고 붙이기
==========
```c
== 문자열 복사 ==
복사하려는 문자열대상본은 문자열원본보다 크거나 같아야 한다.
char * strcpy(문자열대상본, 문자열원본); // 반환값: 문자열대상본의 복사본

== 문자열 붙이기 ==
덧붙이려는 문자열대상본의 크기는 자신의 문자열과 문자열원본을 다 수용할만큼 커야 한다.
char * strcat(문자열대상본, 문자열원본); // 반환값: 문자열대상본의 복사본
```

## 문자열 복사
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char s1[] = "Hello";
    char s2[20];
    
    char s3 = strcpy(s2, s1);
    printf("%s, %s\n", s1, s2);
    printf("%p, %p\n", s2, s3);
    
    return 0;
}
// Hello, Hello
// 0x7ff7be3d55b0, 0x7ff7be3d55b0
```

## 리터럴로 선언한 포인터에는 복사할 수 없다
리터럴로 할당하면 사이즈 고정, 쓰기금지 된다.
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char s1[] = "Hello";
    char *s2 = "";      // 문자열 포인터에 리터럴을 꽂았으니 읽기전용으로 바뀐다.
    strcpy(s2, s1);     // WRONG: 읽기전용 포인터에 복사를 때렸으니 에러가 터진다.
    printf("%s, %s\n", s1, s2);
    return 0;
}
// Terminated due to signal: BUS ERROR (10) 에러코드가 뜬다.
```

## 메모리에 할당하여 문자열 포인터에 문자열 복사하기
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *s1 = "Hello";
    char *s2 = malloc(sizeof(char) * 10); // char 10개 크기만큼 메모리 할당
    strcpy(s2, s1);  // 메모리에 할당된 문자열 포인터에는 = "..." 로 직접 넣을 수 없다. 그래서 strcpy로 심는다.
    printf("=> %s", s2);
    free(s2);
    return 0;
}
// => Hello
```
```
          0  1  2  3  4  5  6  7  8  9
         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
         ║H ║e ║l ║l ║o ║\0║01│03│27│35│
         ╚╤═╩══╩══╩══╩══╩╤═╝──┴──┴──┴──┘
          ▼              │   └▷ 쓰레기값
    char *s2;            └▷ 0:NUL:문자열 끝 표시
```
함수 `strcpy`를 쓰지 않으면 다음처럼 하면 된다. 원리는 똑같다.
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *s1 = "Hello";
    char *s2 = malloc(sizeof(char) * 10);
    for (int i = 0; ; i++) {
        s2[i] = s1[i];
        printf("-> %d: %d\n", i, s1[i]);
        if (s1[i] == '\0') {
            break;
        }
    }
    printf("=> %s", s2);
    free(s2);
    return 0;
}
// -> 0: 72
// -> 1: 101
// -> 2: 108
// -> 3: 108
// -> 4: 111
// -> 5: 0
// => Hello
```

## 문자열 배열에 붙이기
기존의 문자열에 다른 문자열을 붙이는 방법이다. 덧붙이기 한다. 덧붙이려는 문자열대상본의 크기는 자신의 문자열과 문자열원본을 다 수용할만큼 커야 한다.
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char s1[] = "World";
    char s2[15] = "Hello"; // 뒤에 붙일 것이므로 크게 만듦
    strcat(s2, s1);
    printf("%s\n", s2);
    return 0;
}
// HelloWorld
```
```
         ╔══╦══╦══╦══╦══╦══╗  
   s1    ║W ║o ║r ║l ║d ║\0║
         ╚══╩══╩══╩══╩══╩══╝ 
                             ┌▷ 쓰레기값
         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┬──┬──┬──┬──┬──┐
   s2    ║H ║e ║l ║l ║o ║\0║01│03│27│35│01│03│27│35│01│
         ╚══╩══╩══╩══╩══╩══╝──┴──┴──┴──┴──┴──┴──┴──┴──┘
         ╔══╦══╦══╦══╦══╦══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
   s2    ║H ║e ║l ║l ║o ║W ║o ║r ║l ║d ║\0║01│03│27│35│
         ╚══╩══╩══╩══╩══╩╤═╩══╩══╩══╩══╩╤═╝──┴──┴──┴──┘
                         └▷ concat      │   └▷ 쓰레기값
                                        └▷ 0:NUL:문자열 끝 표시
```

## 리터럴로 선언한 문자열 포인터에는 붙일 수 없다.
리터럴로 선언한 포인터는 크기도 고정 쓰기도 금지된다.
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char *s1 = "World";
    char *s2 = "Hello"; // 리터럴로 선언하면 읽기전용이 된다.
    strcat(s2, s1);     // 그래서 붙여넣기가 실패한다.
    printf("%s\n", s2);
    return 0;
}
// Terminated due to signal: BUS ERROR (10) 에러가 뜬다.
```

## 메모리에 할당하여 문자열 포인터에 문자열 붙이기
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *s1 = "World";
    char *s2 = malloc(sizeof(char) * 15); // char 15개 크기만큼 메모리 할당
    strcpy(s2, "Hello"); // 메모리에 할당된 문자열 포인터에는 = "..." 로 직접 넣을 수 없다. 그래서 strcpy로 심는다.
    strcat(s2, s1);
    printf("%s\n", s2);
    free(s2);
    return 0;
}
// HelloWorld
```

## 문자열 배열을 문자열 포인터에 복사하기
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char s1[10] = "World";
    char *s2 = malloc(sizeof(char) * 10);
    strcpy(s2, s1);
    printf("%s\n", s2);
    free(s2);
    return 0;
}
// World
```
문자열 작업은 `\0`을 만나면 종료한다. 따라서 배열 선언 시 초기화 된 NUL 이 전부 복사되지 않는다.
```
                             ┌▷ 배열 초기화 시 할당된 NUL
         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
   s1    ║W ║o ║r ║l ║d ║\0║\0│\0│\0│\0│
         ╚══╩══╩══╩══╩══╩══╝──┴──┴──┴──┘
                          └▷ 여기까지 문자열 복사 작업이 되고 완료됨

         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
   s2    ║W ║o ║r ║l ║d ║\0║01│03│27│35│
         ╚══╩══╩══╩══╩══╩══╝──┴──┴──┴──┘
                             └▷ 쓰레기값
```

## 문자열 배열을 문자열 포인터에 붙이기
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char s1[10] = "World";
    char *s2 = malloc(sizeof(char) * 15);
    strcpy(s2, "Hello");
    strcat(s2, s1);
    printf("%s\n", s2);
    free(s2);
    return 0;
}
// HelloWorld
```
문자열 작업은 `\0`을 만나면 종료한다. 따라서 배열 선언 시 초기화 된 NUL 이 전부 복사되지 않는다.
```
                             ┌▷ 배열 초기화 시 할당된 NUL
         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
   s1    ║W ║o ║r ║l ║d ║\0║\0│\0│\0│\0│
         ╚══╩══╩══╩══╩══╩══╝──┴──┴──┴──┘
                          └▷ 여기까지 문자열 붙이기 작업이 되고 완료됨

         ╔══╦══╦══╦══╦══╦══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
   s2    ║H ║e ║l ║l ║o ║W ║o ║r ║l ║d ║\0║01│03│27│35│
         ╚══╩══╩══╩══╩══╩╤═╩══╩══╩══╩══╩╤═╝──┴──┴──┴──┘
                         └▷ concat      │   └▷ 쓰레기값
                                        └▷ 0:NUL:문자열 끝 표시
```

