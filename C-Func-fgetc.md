> [[stdio.h|C-stdio.h]]

fgetc, getc
==============================
파일에서 문자를 읽어온다. 문자를 한 방향으로 읽어오고, 그 지점으로 파일 포인터를 순방향 이동시킨다.
```c
int  fgetc(FILE *stream);
int  getc(FILE *stream);
// 성공하면 읽은 문자를 반환. 실패하면 EOF(-1) 반환.
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    FILE *fp = fopen("Hello.txt", "r");
    char c1 = 0;
    
    // Hello.txt: 🅰🄱🄲🄳🄴🄵
    //            └▶ 파일포인터 처음
    //
    
    c1 = fgetc(fp);     // fgetc 는 캐릭터 하나를 읽어온다
    putchar(c1);
    // A
    
    
    // READ Hello.txt: 🄰🅱🄲🄳🄴🄵
    //                   └▶ A 를 읽어온 이후 파일포인터
    
    c1 = fgetc(fp);
    putchar(c1);
    // B

    // READ Hello.txt: 🄰🄱🅲🄳🄴🄵
    //                     └▶ B 를 읽어온 이후 파일포인터
    
    
    fclose(fp);
    return 0;
}

// 최종 출력
// AB
```
