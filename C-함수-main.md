main 함수의 옵션 매개변수
====================
```c
/** Untitled **/

#include <stdio.h>

// argc   : argv의 count
// argv   : 옵션
//     [0]: 실행파일(사용자가 실행파일을 실행시켰을 때 넣은 경로)
//     [n]: 1번부터는 사용자가 넣는 것들이 문자열로 담긴다.

int main(int argc, char *argv[]) {
    for (int i = 0; i < argc; i++) {
        printf("%s\n", argv[i]);
    }
    return 0;
}
```
```bash
kiro@Anna-MBP Downloads % pwd
/Users/kiro/Downloads
kiro@Anna-MBP Downloads % /Users/kiro/Downloads/Untitled 
/Users/kiro/Downloads/Untitled
kiro@Anna-MBP Downloads % ./Untitled 
./Untitled
kiro@Anna-MBP Downloads % ./Untitled "Hello World" 27     ┐ 이거 하나로 구조 설명이 다 끝난다.
./Untitled  ◀───────────────┘         │            │      │ 0번에는 시스템에 입력한 실핼파일
Hello World ◀─────────────────────────┘            │      │ 1번부터는 사용자로부터 받은 옵션이 문자열로 넘어온다.
27          ◀──────────────────────────────────────┘      ┘ 사용자가 숫자를 입력해도 문자형으로 넘어온다.
kiro@Anna-MBP Downloads %
```