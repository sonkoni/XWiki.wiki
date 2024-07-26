입력된 문자열을 배열 또는 포인터에 저장하기
====================
```
입력된 문자열을 배열에 저장할 때는 &를 붙이지 않는다. 배열이 주소이기 때문.
    char s[10]; // 크기 10인 배열
    scanf("%s", s);

입력된 문자를 포인터에 저장할 때에도 &를 붙이지 않는다. 포인터가 주소이기 때문.
    char *s = malloc(sizeof(char) * 10);  // 크기 10인 메모리공간
    scanf("%s", s);
    free(s);

리터럴로 할당된 포인터에는 쓰기가 안 된다.
    char *str = "Hello";  // 리터럴로 할당된 문자열 포인터
    scanf("%s", str);     /** WRONG **/

문자열 마지막에 `\0` 이 삽입된다.
따라서 `배열크기 - 1` 혹은 `메모리공간 - 1` 까지만 입력받을 수 있다.
```

```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char str[10];
    printf("문자열 입력: ");
    scanf("%s", str); // s는 현재 배열이다. 배열도 포인터처럼 주소를 담고 있다. 그러므로 &를 안 붙인다.
    printf("==> %s\n", str);
    return 0;
}
// 문자열 입력: hello
// ==> hello
```
```
          0  1  2  3  4  5  6  7  8  9
         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
         ║h ║e ║l ║l ║o ║\0║\0│\0│\0│\0│
         ╚╤═╩══╩══╩══╩══╩╤═╝──┴──┴──┴──┘
          ▼              └▷ 0:NUL:문자열 끝 표시
    char str[10];
```

## 공백까지 포함하여 입력받기
scanf 서식 `%[^\n]s` 를 사용하면 공백까지 포함할 수 있다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char str[30];
    printf("공백 포함 문자열 입력: ");
    scanf("%[^\n]s", str); // s는 현재 배열이다. 배열은 포인터이다. 그러므로 &를 안 붙인다.
    printf("==> %s\n", str);
    return 0;
}
// 공백 포함 문자열 입력: hello world
// ==> hello world
```

## 리터럴로 할당된 포인터에는 저장할 수 없다.
리터럴로 할당하는 순간 str 포인터는 읽기전용으로 바뀐다. 따라서 이 포인터에는 더 이상 할당할 수 없게 된다.
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    char *str = "Hello";  // 리터럴로 할당된 문자열 포인터
    printf("input: ");
    scanf("%s", str);     // 이 포인터에는 저장할 수 없게 된다.
    printf("=> %s\n", str);
    return 0;
}

// input: hoho
// Terminated due to signal: BUS ERROR (10)  엑세스 위반이 발생한다.
```

## 메모리에 문자열 올리기
scanf 을 이용해 문자열로 입력하면 마지막에 `\0` 이 삽입된다. 따라서 `배열크기 - 1` 혹은 `메모리공간 - 1` 까지만 입력받을 수 있다. 더 많이 입력받으면 다른 메모리 공간을 침범하니 조심해야 한다.
```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    char *str = malloc(sizeof(char) * 10); // char 공간 10개 만든다.
    printf("input: ");
    scanf("%s", str);   // str은 포인터이기 때문에 &를 붙이지 않는다.
    printf("=> %s\n", str);
    free(str);
    return 0;
}
// input: hello
// => hello
```
malloc 이후 따로 초기화를 하지 않았으므로 쓰레기값으로 가득차 있다.
```
          0  1  2  3  4  5  6  7  8  9
         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
         ║h ║e ║l ║l ║o ║\0║01│03│27│35│
         ╚╤═╩══╩══╩══╩══╩╤═╝──┴──┴──┴──┘
          ▼              │   └▷ 쓰레기값
    char *str;           └▷ 0:NUL:문자열 끝 표시
```
scanf 를 통해 문자열 `h`+`e`+`l`+`l`+`o`+`\0` 이 들어간다.


## 문자열 여러 개 입력받기
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    char s1[10];
    char s2[10];
    printf("문자열 2개 입력 : ");
    scanf("%s %s", s1, s2);
    printf("=> %s\n", s1);
    printf("=> %s\n", s2);
    return 0;
}
// 문자열 2개 입력 : hello world
// => hello
// => world
```
