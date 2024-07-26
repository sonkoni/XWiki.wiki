> [[stddef.h|C-stddef.h]]

offsetof
====================
타입 멤버의 실제 메모리의 오프셋 반환하는 매크로 함수
```c
#define offsetof(type, member)
// type : 보통 구조체같은 타입
// member: 멤버이름
// 타입 멤버의 실제 메모리의 오프셋을 size_t 형으로 반환
```

코드를 보라. C 컴파일러에 의해 구조체 정렬이 자동발생하여, 실제 메모리에 구조체 멤버의 오프셋이 코드와 달라져 있다.
```c
#include <stdio.h>
#include <stddef.h>

struct Packet {
    char flag;   // 1바이트
    int seq;     // 4바이트
};

int main(int argc, char *argv[]) {
    // seq 오프셋이 1이 아니라 4에 있다.
    printf("=> %zu\n", offsetof(struct Packet, flag));   // 0
    printf("=> %lu\n", offsetof(struct Packet, seq));    // 4
    
    // 코드에서 보이는 것은 5바이트인데, 실제 사이즈는 8바이트이다.
    printf("~~~> %zu\n", sizeof(struct Packet));           // 8
    
    return 0;
}
```
```
 flag         seq
├────┼────┬────┬────┬────┤
│char│        int        │ 코드에서 보이는 크기: 5바이트
├────┼────┴────┴────┴────┤
0    1                   5
   
 flag                        seq
├────┼────┬────┬────┼────┬────┬────┬────┤
│char│░░░░░░░░░░░░░░│        int        │ 실제 메모리에 올라가는 크기: 8바이트
├────┼────┴────┴────┼────┴────┴────┴────┤
0    1   padding    4                   8
╠═══════════════════╬═══════════════════╣
```
가장 큰 자료형을 가진 멤버의 size 단위로 정렬되며 padding 이 심어진다.