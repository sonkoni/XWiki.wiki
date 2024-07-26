> [[stdio.h|C-stdio.h]]

setvbuf
==============================
표준출력 버퍼 설정
```c
int setvbuf(FILE *restrict stream, char *restrict buffer, int mode, size_t size);
// (파일포인터, 사용자지정입출력버퍼, 버퍼모드, 크기)
//     buffer : 사용자지정입출력버퍼는 배열(메모리)로 받는다. NULL 을 넣으면 내부 버퍼를 사용한다.
//     mode   :  _IOFBF  : full buffering    버퍼가 가득 차면 버퍼를 비운다.(fflush 로도 비울 수 있음)
//               _IOLBF  : line buffering    만약 \n 을 만나거나 버퍼가 가득 차면 버퍼를 비운다.(fflush 로도 비울 수 있음)
//               _IONBF  : no buffering      버퍼를 사용하지 않는다. 입출력버퍼로 사용할 배열(메모리)과 크기는 무시된다.
//
// 버퍼 설정 변경에 성공하면 `0`을 반환. 실패하면 `0이 아닌 값`을 반환
```
```c
#include <stdio.h>
#include <unistd.h>

int main(int argc, char *argv[]) {
    setvbuf(stdout, NULL, _IOFBF, 10); // 내장버퍼 사용, 풀 버버링 모드, 버퍼크기 10
    printf("Hello, World!\n"); // 버퍼 크기 10만큼 출력되고    => Hello, Wor
    sleep(3);                  // 3초가 지나서 버퍼가 비워지므로 => ld! 
    return 0;
}
// Hello, Wor█    ───┐ 버퍼를 10만큼 채워서 출력한 뒤
//           ld!  ◀──┘ 3초 대기 후 다시 버퍼를 채워서 출력
```


##  참고
*  **[[fflush|C-Func-fflush]]**        ~ 출력버퍼 강제로 비우기
*  **[[sleep|C-Func-sleep-unistd]]**   ~ 지정 초 동안 잠자기
