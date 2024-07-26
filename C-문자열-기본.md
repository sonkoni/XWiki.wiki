문자열과 문자와 배열
====================
```
== 문자 저장 ==
변수에 그대로 저장됨
    char 문자변수이름 = '문자';

== 문자열 포인터에 리터럴 저장 ==
읽기전용 문자열 리터럴이 있는 곳의 메모리 주소가 저장됨
따옴표("")를 쓰면 제일 마지막에 자동으로 `\0`을 넣는다.

    char *문자열변수이름 = "문자열";
          0  1  2  3  4  5
         ╔══╦══╦══╦══╦══╦══╗
         ║h ║e ║l ║l ║o ║\0║
         ╚╤═╩══╩══╩══╩══╩╤═╝
          ▼              └▷ 0:NUL:문자열 끝 표시
    char *s = "hello";

== 문자 배열에 문자열 저장 ==
크기를 산정할 때 제일 마지막에 들어가는 `\n` 공간까지 생각해야 한다.
배열을 선언하며 동시에 ""로 할당해야 한다.
배열로 들어갔기 때문에 문자 단위로 변경할 수 있다.

    char 문자열변수[크기] = "문자열";
          0  1  2  3  4  5  6  7  8  9
         ╔══╦══╦══╦══╦══╦══╗──┬──┬──┬──┐
         ║h ║e ║l ║l ║o ║\0║\0│\0│\0│\0│
         ╚╤═╩══╩══╩══╩══╩╤═╝──┴──┴──┴──┘
          ▼              └▷ 0:NUL:문자열 끝 표시
     char s[10] = "hello";

```
C언어에는 문자를 표현하는 자료형(`char`)은 있지만 문자열을 표현하는 자료형은 없다. 문자열을 표현하려면 `char *` 형식을 사용한다. 

문자열의 실제 길이를 포인터에 저장할 수 없다. 문자열 포인터에는 문자열이 있는 메모리 주소만 저장하므로 정확한 길이를 알 수 없다. 그래서 문자열 끝에 NUL 을 붙여서 끝나는 지점을 표시한 것이다. 즉, NUL 을 만나면 문자열 처리를 끝낸다. 작은 따옴표 `'\0'`는 아스키 `0`번이다. 리터럴로 사용되는 큰따옴표`""`에서는 마지막에 자동으로 들어간다.

```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char c1 = 'a';
    char *c2 = "Hello"; // 읽기전용 문자열 리터럴. 고칠 수 없음.

    // 문자는 %c, 문자열은 %s 로 받는다.
    printf("%c\n", c1);
    printf("%s\n", c2);  // 문자열에 \0 이 붙어있음.
    // printf는 H 가 있는 포인터주소부터 쭉 출력하다가 NUL 을 만나면 끝낸다.
    return 0;
}
// a
// Hello
```

## 인덱스로 문자열 접근
배열처럼 접근할 수 있다. 인덱스로 접근해서 빼오면 `문자`로 처리되므로 printf 에서 `%c`로 받아야 한다.
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    char *c = "Hello";

    printf("%s\n", c);
    printf("%c...%c\n", c[0], c[4]);

    return 0;
}
```
그러나 일반 배열과는 달리, 문자열 선언을 리터럴로 했기 때문에 `c[0] = D;`로 변경할 수는 없다.

## 배열로 문자열 선언하기
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char str[10] = "Hello";

    printf("%s\n", str);
    printf("%c...%c\n", str[0], str[4]);

    str[0] = 'd'; // 변경 가능하다.
    printf("%s\n", str);

    return 0;
}
// Hello
// H...o
// dello
```
배열로 문자열을 선언해도 `".."`를 사용하기 때문에 마지막에 `\0` 이 삽입된다. 또한 인덱스로 접근하여 char 를 바꿀 수도 있다. \
하지만 `".."`를 사용하기 위해서는 선언과 동시에 할당해야 한다.

```c
    char s[10];
    s = "Hello"; /** WRONG: 리터럴로 할당할 수 없다. **/

    문자열을 ""로 싼다는 것은 리터럴로 넣겠다는 뜻이다.
    그런데 리터럴 할당은 선언과 동시에 해야 한다.
    하지만
        s[0] = 'H';
        s[4] = 'o';
        s[5] = '\n';
    식으로 하나씩 넣는 것은 가능하다. 이건 리터럴이 아니다.
    또는 strcpy() 함수를 이용해서 문자 단위로 복사해버린다.
```

또한 배열을 선언할 때는 반드시 할당할 문자 갯수보다 스토리지 크기를 크게 잡아야 한다.
```c
char s1[10] = "Hello";
char s1[6] = "Hello";
char s3[5] = "Hello"; /** WRONG: 마지막 `\0`도 공간을 차지하므로 `글자갯수+1` 해야 한다. */
char s2[3] = "Hello"; /** WRONG: 이건,,, 너무 작다 */
```

## 자료형 배열로 문자열을 선언할 때
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char str[] = "Hello";   // 크기를 안 넣어도 자동으로 계산된다
    int size = sizeof(str);
    printf("%s : %d\n", str, size);
    return 0;
}
// Hello : 6
```

## 상수 문자열 리터럴은 이어붙이기가 가능하다.
`"Hello""World"` 는 `"HelloWorld"` 와 같다. \
즉 `char *string = "Hello""World";` 는 `['H']['e']['l']['l']['o']['W']['o']['r']['l']['d']['\0']` 이다.
```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    // 문자열 배열
    char str[20] = "Hello""World";
    puts(str);

    // 문자열포인터
    char *string = "Hello""World";
    printf("길이: %zu\n", strlen(string));
    for (int i = 0; i < strlen(string) + 1; i++) {
        printf("[0x%02x]", string[i]);
    }
    putchar('\n');
    return 0;
}
// HelloWorld
// 길이: 10
// [0x48][0x65][0x6c][0x6c][0x6f][0x57][0x6f][0x72][0x6c][0x64][0x00]
```
이를 활용하면 줄내림 할 때 편하다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char *string = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.\n"
                   "sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.\n"
                   "Ut enim ad minim veniam, quis nostrud exercitation.\n"
                   "ullamco laboris nisi ut aliquip ex ea commodo consequat.\n";
    puts(string);
    return 0;
}
// Lorem ipsum dolor sit amet, consectetur adipiscing elit.
// sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
// Ut enim ad minim veniam, quis nostrud exercitation.
// ullamco laboris nisi ut aliquip ex ea commodo consequat.
```
  

## 문자열 리터럴의 최대 크기
C 표준에는 최소 4,095 문자라고 한다. 하지만 컴파일러마다 다르다. gcc 의 경우 4,095 문자까지만 사용할 수 있다. 윈도우는 2,048 문자라고 한다. 
이렇게 되면 큰 데이터를 암호화해서 코드에 static 리터럴로 때려박을 수 없다는 뜻이다.

