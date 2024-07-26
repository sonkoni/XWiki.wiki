문자 자료형 사용하기
==============================
```
         type    printf    description
--------------------------------------------------
         char    %c %d     문자형(사실 정수형) : 문자 저장
unsigned char    %c %u     부호없는 문자형(사실 정수형) : 바이트 단위 데이터 저장
--------------------------------------------------
```
* char 에는 문자 자체를 저장하는 것이 아니라 아스키 코드의 숫자를 저장하게 된다.
* 따옴표 없음        : 일반 숫자로 처리됨 -> printf 에서 `%d` 로
* 외따옴표(`'a'`)   : 문자를 표현. 1바이트를 표현함. 아스키 문자표 참고 -> printf 에서 `%c` 로
* 쌍따옴표(`"abc"`) : 문자열을 표현. 배열로 받아야 함 -> printf 에서 `%s` 로


```c
#include <stdio.h>

int main(int argc, char *argv[]) {

    char c1 = 'a';
    char c2 = 98;
    char c3 = 0x63;

    printf("-> %c, %d, 0x%x\n", c1, c1, c1);
    printf("-> %c, %d, 0x%x\n", c2, c2, c2);
    printf("-> %c, %d, 0x%x\n", c3, c3, c3);

    return 0;
}

//
// -> a, 97, 0x61
// -> b, 98, 0x62
// -> c, 99, 0x63
```

## 문자 연산
char 는 실제로 정수이기 때문에 연산이 가능하다.
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    char c1 = 'a';     // 사실 97 이다.
    char c2 = c1 + 1;  // 덧셈
    printf("--> %c %d\n", c2, c2);
    return 0;
}

// --> b 98
```

## 제어문자 사용
char 에 아스키 제어문자도 저장할 수 있다. 특별히 쓰는 경우를 못봤다.
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    char c1 = 'a';
    char c2 = 'b';
    char lineFeed = '\n'; // 제어문자도 아스키에 있기 때문에 가능

    printf("%c%c%c%c", c1, lineFeed, c2, lineFeed);
    //        --  -- 에 부분에 \n 이 들어간다.
    return 0;
}

// a
// b
//
```