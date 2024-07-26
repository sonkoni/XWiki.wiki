> [[stdio.h|C-stdio.h]]

fflush
==============================
출력버퍼 강제로 비우기
```c
int fflush(FILE *stream);
// 아웃풋 스트림의 버퍼(출력 버퍼)를 강제로 비우는데 성공하면 `0`을 반환. 실패하면 EOF(-1) 반환
// fflush(NULL); 은 열려있는 모든 출력 버퍼를 비운다.
```
```c
#include <stdio.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    setvbuf(stdout, NULL, _IOFBF, 10); // 출력버퍼 크기를 10으로 세팅
    printf("Hello, World!\n");
    fflush(stdout);
    sleep(3);
    return 0;
}

// Hello, Wor█    ───┐ 버퍼를 10만큼 채워서 출력한 뒤
//           ld!  ◀──┘ fflush 를 통해 버퍼 강제 배출로 비우기
//              █ 3초 대기 후 종료
```

## 참고
*  **[[setvbuf|C-Func-setvbuf]]**      ~ 표준출력 버퍼 설정
*  **[[sleep|C-Func-sleep-unistd]]**   ~ 지정 초 동안 잠자기
