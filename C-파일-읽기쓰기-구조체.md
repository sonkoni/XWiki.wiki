파일에서 구조체 읽고 쓰기 (바이너리)
====================
숫자를 저장할 때, 바이너리 형식은 숫자 그대로 저장하지만 텍스트는 아스키 테이블에서 문자로 바꿔서 저장한다. 따라서 바이너리가 용량도 적고 처리 속도도 빠르다.
```
100 200 300 400 을 저장할 때
        0───1───2───3───4───5───6───7───8───9───10──11──12
Text    │ 1 │ 0 │ 0 │ 2 │ 0 │ 0 │ 3 │ 0 │ 0 │ 4 │ 0 │ 0 │
        └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
         ====100==== ====200==== ====300==== ====400====

        0───1───2───3───4───5───6───7───8
Binery  ║ 64│00 ║ C8│00 ║ 2C│01 ║ 90│01 ║
        ╚═══╧═══╩═══╧═══╩═══╧═══╩═══╧═══╝
         ==100== ==200== ==300== ==400==
```
구조체를 바이너리로 쓰기/읽기 할 때에는 메모리를 정렬해야 한다. 왜냐면 메모리 내용과 파일 순서가 일치해야 하기 때문이다.

## 자료형이 같은 구조체를 바이너리로 저장하기
```c
#include <stdio.h>

struct Data {
    short num1;  // 2바이트
    short num2;  // 2바이트
    short num3;  // 2바이트
    short num4;  // 2바이트
} __attribute__((aligned(1), packed));  // 1바이트 크기로 딱 붙여서 정렬
                                        // 다만 여기서는 가장 큰 자료형이 short 이고 크기가 2의 배수라
                                        // 정렬을 안 해도 크기는 그대로이다.

int main(int argc, char *argv[]) {
    struct Data d1 = {100, 200, 300, 400};

    FILE *fp = fopen("World.bin", "wb");
    fwrite(&d1, sizeof(d1), 1, fp);

    fclose(fp);
    return 0;
}
```
```bash
kiro@Anna-MBP Current % xxd World.bin
00000000: 6400 c800 2c01 9001                      d...,...
kiro@Anna-MBP Current % hexdump World.bin
0000000 0064 00c8 012c 0190
0000008
kiro@Anna-MBP Current %
````

## 자료형이 다른 구조체를 바이너리로 저장하기
```c
#include <stdio.h>
#include <string.h>

struct Data {
    char c1;
    short num1;
    int num2;
    char s1[20];
} __attribute__((aligned(1), packed));  // 1바이트 크기로 딱 붙여서 정렬. 자료형이 다르므로 반드시 정렬해야 한다.

int main(int argc, char *argv[]) {
    struct Data d1;
    memset(&d1, 0, sizeof(struct Data));  // 초기화 하지 않으면 쓰레기값도 함께 저장될 수 있다.

    d1.c1 = 'a';
    d1.num1 = 32100;
    d1.num2 = 2100000100;
    strcpy(d1.s1, "Hello, World");

    FILE *fp = fopen("World2.bin", "wb");
    fwrite(&d1, sizeof(d1), 1, fp);

    fclose(fp);
    return 0;
}
```
```bash
kiro@Anna-MBP Current % xxd World2.bin
00000000: 6164 7d64 752b 7d48 656c 6c6f 2c20 576f  ad}du+}Hello, Wo
00000010: 726c 6400 0000 0000 0000 00              rld........
kiro@Anna-MBP Current % hexdump World2.bin
0000000 6461 647d 2b75 487d 6c65 6f6c 202c 6f57
0000010 6c72 0064 0000 0000 0000 0000
000001b
kiro@Anna-MBP Current %
````
```
     1byte    2bytes      4bytes    20bytes
     char c1; short num1; int num2; char s1[20];
       │   ┌───┘    ┌─────┘          │
┌──────┘   │        │                │
│   ┌──────┘ ┌──────┘ ┌──────────────┘
▼   ▼        ▼        ▼
61 647d 64752b7d 48656c6c6f2c20576f726c640000000000000000
```

## 바이너리 파일을 구조체로 불러오기
```c
#include <stdio.h>
#include <string.h>

struct Data {
    char c1;
    short num1;
    int num2;
    char s1[20];
} __attribute__((aligned(1), packed));  // 1바이트 크기로 딱 붙여서 정렬

int main(int argc, char *argv[]) {
    struct Data d1;
    FILE *fp = fopen("World2.bin", "rb");  // 바이너리모드 읽기전용

    fread(&d1, sizeof(d1), 1, fp); // 파일 내용을 읽어서 구조체에 저장

    printf("%c, %d, %d, %s\n", d1.c1, d1.num1, d1.num2, d1.s1);

    fclose(fp);
    return 0;
}
// a, 32100, 2100000100, Hello, World
```
```
     1byte    2bytes      4bytes    20bytes
     char c1; short num1; int num2; char s1[20];
       ▲       ▲          ▲          ▲
       │   ┌───┘    ┌─────┘          │
┌──────┘   │        │                │
│   ┌──────┘ ┌──────┘ ┌──────────────┘
61 647d 64752b7d 48656c6c6f2c20576f726c640000000000000000
```
