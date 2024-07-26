> [[stdio.h|C-stdio.h]]

fputc, putc
==============================
파일로 문자를 쓴다. 줄내림 없이 바로 쓰고 파일포인터를 순방향으로 이동시킨다.
```c
int fputc(int ch, FILE *stream);
int putc(int ch, FILE *stream);
// (문자, 파일포인터)
// 문자 쓰기. 성공하면 쓴 문자 반환. 실패하면 NULL 반환.
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char buffer[100] = {0,};
    FILE *fp = fopen("Hello.txt", "w+");
    for (int i = 0; i < 10; i++) {
        fputc('a', fp);
    }
    fclose(fp);
    return 0;
}

// == Hello.txt ==
// aaaaaaaaaa█
             └▶ 파일포인터
```
