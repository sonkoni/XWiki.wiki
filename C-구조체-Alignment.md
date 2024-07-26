구조체 멤버정렬
====================
```
구조체 멤버 중 가장 큰 자료형 크기의 배수로 자동으로 정렬된다.
구조체 정렬이 발생해도 멤버 배치의 순서는 바뀌지 않는다.

구조체 멤버 위치 매크로
stddef.h
    offsetof(struct 구조체, 멤버)
    offsetof(구조체별칭, 멤버)

구조체 정렬 크기 조정(보통 사이즈는 1을 사용함)
    __attribute__((aligned(사이즈), packed))
```

컴퓨터에서 CPU 가 메모리에 접근할 때 32비트 CPU 는 4바이트 단위, 64비트 CPU 는 8바이트 단위로 접근한다([[포인터사이즈|C-DataModel]]로 메모리에 접근.). 그런데 만약 32비트 CPU 에서 4바이트 보다 작은 데이터에 접근하거나, 64비트 CPU 에서 8바이트 보다 작은 데이터에 접근하면 효율이 떨어지게 된다. 그래서 C 컴파일러는 CPU 가 메모리 데이터에 효율적으로 접근할 수 있도록 구조체를 일정한 크기로 정렬하게 된다.

예를 들어 15바이트나 17바이트 식이면 접근 효율이 떨어지므로, C 컴파일러는 2, 4, 8, 16 바이트 단위로 자동으로 정렬하게 되는 것이다.

하지만 구조체 멤버를 정렬하면 안 되는 경우도 있다. 연속된 일련의 데이터가 순서대로 구성되는 파일이나, 사진이나, 네트워크 데이터 등의 데이터를 정렬해버리면 정해놓은 규약에서 벗어나게 되므로 데이터 해석이 불가능하게 된다.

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
정렬이 자동으로 발생할 때 구조체 안에 있는 가장 큰 자료형을 기준으로 정렬한다. 여기서는 int 자료형이 제일 크므로, int 자료형의 크기인 4바이트가 정렬단위가 된다.

1바이트 크기인 char도 int 에 맞추기 위해 3개의 padding 공간을 채우고 있다.

## 구조체 정렬 크기 조정(보통 사이즈는 1을 사용함)
```
GCC:  __attribute__((aligned(사이즈), packed))
MS :  #pragma pack(push, 사이즈) ~~감싸기~~ #pragma pack(pop)
```
#### 예시) 구조체 전체 멤버를 1바이트 단위로 정렬
```c
// GCC 계열 - 맥에서는 이걸 쓴다.
struct Packet {
    char flag;
    int seq;
} __attribute__((aligned(1), packed));

// MS 계열 - 윈도우에서는 이걸 쓴다.
// 이후 코드가 전체 설정되므로 pop 을 싸줘야 부작용이 없다.
#pragma pack(push, 1)
struct Packet {
    char flag;
    int seq;
};
#pragma pack(pop)
```
CPU 최적화가 아니라 접근 속도가 떨어지겠지만, 코드에 보이는 것과 동일하게 멤버 오프셋을 조정할 수 있다.
```c
#include <stdio.h>
#include <stddef.h>

struct Packet {
    char flag;
    int seq;
} __attribute__((aligned(1), packed));

int main(int argc, char *argv[]) {
    printf("=> %zu\n", offsetof(struct Packet, flag));   // 0
    printf("=> %lu\n", offsetof(struct Packet, seq));    // 1
    printf("~~~> %zu\n", sizeof(struct Packet));         // 5
    return 0;
}
```
사이즈는 1 이외에도 2, 4, 8, 16도 지정할 수 있다. 하지만 위 코드에서 가장 큰 자료형을 가진 멤버가 4바이트이므로 8이나 16을 지정하더라도 8이 나온다.

```bash
# gcc 옵션에서 `-fpack-struct=사이즈` 옵션을 줘서 기본 정렬 속성을 바꿀 수도 있다.
# 아래처럼 하면 특별한 설정 없이도 모든 구조체의 팩 속성을 1로 해버린다... 이렇게 안 하는 게 낫겠다.
$ gcc struct_align.c -fpack-struct=1
```

## CPU의 비트수에 맞게 최적화 하는 방법
```c
struct Data {
    short mode;
    char count;
    int alignment;  // 사용하지 않지만 구조체를 4바이트 단위로 정렬하기 위한 멤버
};

struct Data {
    short mode;
    char count;
    long long alignment;  // 사용하지 않지만 구조체를 8바이트 단위로 정렬하기 위한 멤버
};
```
일부러 사용하지 않는 큰 크기의 자료형을 넣어서 최적화 하기도 한다. 여기서 멤버 alignment 는 실제로 사용하지는 않지만 컴파일러가 구조체를 CPU 에 따라 4 또는 8 바이트로 정렬하도록 알려주는 역할을 한다. 그런데 이 방법보다는 위의 컴파일러 지시자를 통해 만지는 것이 낫다.