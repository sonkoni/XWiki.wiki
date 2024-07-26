* 세미콜론: 구문이 끝날 때 `;` 를 붙인다.
* 범위주석: `/* 주석 */` 
* 한 줄 주석: `// 주석`
* 중괄호: `{..}` 는 코드의 범위를 나타낸다 
* 들여쓰기 : 보통 4칸의 스페이스로 한다.

## 기본구조
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    printf("Hello World" /* 범위 주석을 이렇게 쓸 수도 있다 */);

    // printf(서식, 값1, 값2, ...);
    //
    //        `\n`은 한 글자이다. 줄내림을 표시한다.
    //        ──
    printf("%s\n", "Hello World");
    //      ─┬      ──┬────────
    //       └────────┘
    //        `%s` 가 `hello world` 로 바뀐다.
    //        여기서 `s` 는 String 이다.
    
    return 0;
}
```

## 컴파일
메인파일 Hello.c, 확장파일 World.h, World.c 있다고 할 때 
```bash
gcc -c Hello.c                # Hello.o 파일 생성
gcc -c World.c                # World.o 파일 생성
gcc -o main Hello.o World.o   # 둘 합쳐서 main 파일 생성

# 이걸 그냥 합쳐서 한꺼번에 써도 된다.
gcc -o main Hello.c World.c   # 둘 합쳐서 main 파일 생성

# 맥에서 gcc 호출하면 clang 이 호출된다. 따라서 gcc 대신 clang 을 호출해도 결과는 똑같다.
# 컴파일러 옵션으로 -std=c11 을 넣으면 c11 표준에 맞춰 컴파일 된다.
# 현재 기본값이 c11 이다.
clang -std=c11 -o main haha.c  # haha.c 파일을 c11표준으로 main 으로 컴파일한다.
./main                         # main 파일이 실행된다.
```
