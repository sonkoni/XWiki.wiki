와이드 문자
===================
```c
// 이것은 UTF-8 이 아니다. 해당 언어 로케일에 맞게 표현 가능한 문자를 저장하는 방식이다.
// 따라서 사전에 로케일 설정이 되어 있어야 한다.
#include <wchar.h>

// 유닉스는 4바이트고, 윈도우는 2바이트다.
typedef int             wchar_t;  // 4바이트로 정의. gcc
typedef unsigned short  wchar_t;  // 2바이트로 정의. MS, gcc -fshort-wchar 옵션

// 문자를 쓸 때 대문자 L 을 붙인다.
wchar_t wc1 = L'가';

// 입출력 함수는 w가 붙는다.
scanf    =>  wscanf
printf   =>  wprintf
fprintf  =>  fwprintf
sprintf  =>  swprintf
fputs    =>  fputws
fgets    =>  fgetws
fputc    =>  fputwc
fgetc    =>  fgetwc

// 문자열 처리 함수는 str 대신 wcs로 시작한다.
strlen   =>   wcslen
strcat   =>   wcscat
strcpy   =>   wcscpy
strcmp   =>   wcscmp
strchr   =>   wcschr
strrchr  =>   wcsrchr
strstr   =>   wcsstr
strtok   =>   wcstok
```
```c
#include <stdio.h>
#include <wchar.h>
#include <locale.h>

int main(int argc, char *argv[]) {
    setlocale(LC_ALL, "ko_KR.UTF-8");
    
    wchar_t *pw = L"ab가나";
    fputwc(pw[3], stdout);
    printf(" => %zu\n", wcslen(pw));
    wprintf(L"한글\n");
    
    FILE *fp = fopen("Hello.txt", "w+");
    fwprintf(fp, L"%S", pw);
    
    rewind(fp);
    
    wchar_t ws2[20];
    fgetws(ws2, 20, fp);
    wprintf(L"=> %S\n", ws2);
    
    
    return 0;
}
// 나 => 4
// 한글
// => ab가나
//    파일 Hello.txt 에 ab가나 가 posix 표준에 의해 utf-8 로 저장된다.
```
```c
#include <stdio.h>
#include <wchar.h>
#include <locale.h>

int main(int argc, char *argv[]) {
    setlocale(LC_ALL, "ko_KR.UTF-8");
    wchar_t ws1[20] = L"핼로월드HelloWorld";
    wchar_t ws2[20];

    // 길이
    wprintf(L"%d\n", wcslen(ws1));
    // 4

    // 와이드문자열은 대문자 %S 로 표현한다.
    // 이어붙이기
    wcscat(ws1, L"123");
    wprintf(L"%S\n", ws1);
    // 핼로월드HelloWorld123

    // 복사
    wcscpy(ws2, ws1);
    wprintf(L"%S\n", ws2);
    // 핼로월드HelloWorld123

    // 비교
    wprintf(L"%d\n", wcscmp(ws2, ws1));
    // 0

    // 문자 찾기
    wchar_t *ptr = wcschr(ws1, L'드');
    wprintf(L"%S\n", ptr);
    // 드HelloWorld123

    // 문자열 찾기
    ptr = wcsstr(ws1, L"월드");
    wprintf(L"%S\n", ptr);
    // 월드HelloWorld123

    // 자르기
    wchar_t ws3[20] = L"The Little Prince";
    wchar_t *next;
    ptr = wcstok(ws3, L" ", &next); // next 에는 다음에 자를 문자열 포인터가 들어감
    while (ptr != NULL) {
        wprintf(L"%S\n", ptr);
        ptr = wcstok(NULL, L" ", &next);
    }
    // The
    // Little
    // Prince

    return 0;
}
```
