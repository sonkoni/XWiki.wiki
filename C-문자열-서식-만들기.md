서식으로 문자열 만들기
====================
```c
int sprintf(문자열포인터, 서식, 값);
성공하면 문자열 길이를 반환, 실패하면 음수 반환
```
string 으로 printf 하는 기능을 가진 sprintf 이다. 최종 문자열로 반환하기 때문에 제일 마지막에는 `\0` 이 붙는다.

## 서식을 지정하여 문자 배열에 저장하기
```
           ┌──┬──┬──┬──┬──┬──┬──╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┬──┬──┬──┐
buffer[20] │H │e │l │l │o │, │  ║W ║o ║r ║l ║d ║\0║\0│\0│\0│\0│\0│\0│\0│
           └──┴──┴──┴──┴──┴──┴──╚══╩══╩══╩══╩══╩══╝──┴──┴──┴──┴──┴──┴──┘
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char buffer[20] = {0,};
    sprintf(buffer, "Hello, %s", "World");
    printf("%s\n", buffer);
    return 0;
}
// Hello, World
```

다양한 자료형을 조립하여 문자열을 만들 수 있다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char buffer[50] = {0,};
    
    char *name = "Hello";
    int num1 = 15;
    float num2 = 3.14f;
    
    sprintf(buffer, "%s is %d and %f etc..", name, num1, num2);
    printf("%s\n", buffer);
    return 0;
}
// Hello is 15 and 3.140000 etc..
```

## 서식을 지정하여 문자열 포인터에 저장하기
```
char *buffer
      ↓                                       ┌▷ 쓰레기값
     ┌──┬──┬──┬──┬──┬──┬──╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┬──┬──┬──┐
     │H │e │l │l │o │, │  ║W ║o ║r ║l ║d ║\0║13│41│23│10│44│42│89│
     └──┴──┴──┴──┴──┴──┴──╚══╩══╩══╩══╩══╩══╝──┴──┴──┴──┴──┴──┴──┘
```
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *buffer = malloc(sizeof(char) * 20);
    sprintf(buffer, "Hello, %s", "World");
    printf("%s\n", buffer);
    free(buffer);
    return 0;
}
// Hello, World
```
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *buffer = malloc(sizeof(char) * 50);
    
    char *name = "Hello";
    int num1 = 15;
    float num2 = 3.14f;
    
    sprintf(buffer, "%s is %d and %f etc..", name, num1, num2);
    printf("%s\n", buffer);
    
    free(buffer);
    return 0;
}
// Hello is 15 and 3.140000 etc..
```
