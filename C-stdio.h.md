표준 입출력을 위한 헤더.

## Type
*  **[[FILE|C-Type-FILE]]**   ~ 파일 타입 포인터
*  **fpos_t**
*  **stdin, stdout, stderr**  ~ 표준 인풋, 아웃풋, 에러 스트림

## Func
Narrow character는 여기 있지만 Wide character 관련 입출력은 [[wchar.h|C-wchar.h]] 에 있다.

#### File access
*  **[[fopen|C-Func-fopen]]**    ~ 특정 모드로 파일 스트림을 열고 FILE 타입 포인터로 반환
*  **freopen**
*  **[[fclose|C-Func-fclose]]**  ~ 열려져 있는 파일 스트림을 닫음
*  **[[fflush|C-Func-fflush]]**  ~ 출력버퍼 강제로 비우기
*  **[[setbuf|C-Func-setbuf]]**
*  **[[setvbuf|C-Func-setvbuf]]** ~ 표준출력 버퍼 설정
#### Direct input/output
*  **[[fread|C-Func-fread]]**     ~ 파일을 특정 바이트만큼 읽기
*  **[[fwrite|C-Func-fwrite]]**   ~ 파일을 특정 바이트만큼 쓰기
#### Narrow character(Unformatted)
*  **[[fgetc, getc|C-Func-fgetc]]** ~ 파일에서 문자를 읽어온다.
*  **[[fgets|C-Func-fgets]]**       ~ 파일에서 문자열을 읽어온다.
*  **[[fputc, putc|C-Func-fputc]]** ~ 파일로 문자를 쓴다. 
*  **[[fputs|C-Func-fputs]]**       ~ 파일로 문자열을 쓴다.
*  **[[getchar|C-Func-getchar]]**   ~ 인풋스트림에서 char를 읽어온다.
*  ~~gets~~                         ~ (사용금지. 제거됨)scanf나 fgets를 쓰도록
*  **[[putchar|C-Func-putchar]]**   ~ 아웃스트림으로 char를 기록한다.
*  **[[puts|C-Func-puts]]**         ~ 문자열을 간단히 표준출력. 줄바꿈까지 해준다.
*  **ungetc**
#### Narrow character(Formatted)
*  **[[scanf, fscanf, sscanf|C-Func-scanf]]**       ~ 버퍼나 파일 스트림에서 서식 읽기
*  **vscanf, vfscanf, vsscanf**
*  **[[printf, fprintf, sprintf, snprintf|C-Func-printf]]** ~ 버퍼나 파일 스트림으로 서식 출력
*  **vprintf, vfprintf, vsprintf, vsnprintf**
#### File positioning
*  **ftell**       ~ 파일 포인터의 현재 위치 반환.
*  **fgetpos**
*  **fseek**       ~ 파일 포인터의 특정 위치로 옮김
*  **fsetpos**
*  **rewind**      ~ 파일포인터를 파일의 처음으로 옮김
#### Error handling
*  **clearerr**
*  **feof**
*  **ferror**
*  **perror**
#### Operations on files
*  **remove**
*  **rename**
*  **tmpfile**
*  **tmpnam**

## Macro
*  **[[EOF|C-Macro-EOF]]**              ~ 파일의 끝(End Of File)을 표현하기 위해 정의해 놓은 상수.
*  **`FOPEN_MAX`**        ~
*  **`FILENAME_MAX`**     ~
*  **`BUFSIZ`**           ~
*  **`_IOFBF`**           ~
*  **`_IOLBF`**           ~
*  **`_IONBF`**           ~
*  **`SEEK_SET`**         ~
*  **`SEEK_CUR`**         ~
*  **`SEEK_END`**         ~
*  **`TMP_MAX`**          ~
*  **`L_tmpnam`**         ~

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    printf("EOF           : %d\n", EOF);
    printf("FOPEN_MAX     : %d\n", FOPEN_MAX);
    printf("FILENAME_MAX  : %d\n", FILENAME_MAX);
    printf("BUFSIZ        : %d\n", BUFSIZ);
    printf("_IOFBF        : %d\n", _IOFBF);
    printf("_IOLBF        : %d\n", _IOLBF);
    printf("_IONBF        : %d\n", _IONBF);
    printf("SEEK_SET      : %d\n", SEEK_SET);
    printf("SEEK_CUR      : %d\n", SEEK_CUR);
    printf("TMP_MAX       : %d\n", TMP_MAX);
    printf("L_tmpnam      : %d\n", L_tmpnam);
    return 0;
}

// EOF           : -1
// FOPEN_MAX     : 20
// FILENAME_MAX  : 1024
// BUFSIZ        : 1024
// _IOFBF        : 0
// _IOLBF        : 1
// _IONBF        : 2
// SEEK_SET      : 0
// SEEK_CUR      : 1
// TMP_MAX       : 308915776
// L_tmpnam      : 1024
//
```