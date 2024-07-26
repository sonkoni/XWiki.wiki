익명 구조체와 익명 공용체 활용
====================

## 구조체 내의 이름없는 구조체
구조체 내의 이름없는 구조체는 없는 것과 똑같다. 이름없는 구조체의 크기만큼 전체 구조체의 공간이 늘어난다.
```c
#include <stdio.h>

struct World {
    struct { // 이름없는 구조체
        int x;
        int y;
        int z;
    };
    int n;
};

int main(int argc, char *argv[]) {
    struct World w1 = {11, 12, 13, 99};
    struct World w2;
    w2.x = 21;
    w2.y = 22;
    w2.z = 23;
    w2.n = 99;
    printf("World: %zu\n", sizeof(struct World));
    printf("--> %d, %d, %d, %d\n", w1.x, w1.y, w1.z, w1.n);
    printf("--> %d, %d, %d, %d\n", w2.x, w2.y, w2.z, w2.n);
    return 0;
}
// World: 16
// --> 11, 12, 13, 99
// --> 21, 22, 23, 99

//
//   World   [ x ][ y ][ z ][ n ]  :: 16 Bytes
//           └─────────────┘
//               struct
```

## 구조체 내의 이름없는 공용체
x,y,z 모두 같은 공간을 가리킨다. 이름없는 공용체는 첫 int 공간을 공유하게 된다.
```c
#include <stdio.h>

struct World {
    union { // 이름없는 공용체
        int x;
        int y;
        int z;
    };
    int n;
};

int main(int argc, char *argv[]) {
    struct World w1 = {11, 99};
    struct World w2;
    w2.y = 22;
    w2.n = 99;
    printf("World: %zu\n", sizeof(struct World));
    printf("--> %d, %d, %d, %d\n", w1.x, w1.y, w1.z, w1.n);
    printf("--> %d, %d, %d, %d\n", w2.x, w2.y, w2.z, w2.n);
    return 0;
}
// World: 8
// --> 11, 11, 11, 99
// --> 22, 22, 22, 99

//
//           [ z ]
//           [ y ]
//   World   [ x ][ n ] :: 8 Bytes
//           └───┘
//           union
```

## 공용체 내의 이름없는 구조체
각각의 x, y, z 가 서로 다른 배열인덱스를 가리키게 된다. 즉, 배열공간과 구조체공간이 일치하며 포개져 공유된다.
```c
#include <stdio.h>

union Hello {
    struct { // 이름없는 구조체
        int x;
        int y;
        int z;
    };
    int v[3];
};

int main(int argc, char *argv[]) {
    printf("Hello: %zu\n", sizeof(union Hello));

    union Hello h1 = {11, 12, 13};
    printf("--> %d, %d, %d :: %d, %d, %d\n", h1.x, h1.y, h1.z, h1.v[0], h1.v[1], h1.v[2]);

    union Hello h2;
    h2.v[0] = 21; h2.v[1] = 22; h2.v[2] = 23;
    printf("--> %d, %d, %d :: %d, %d, %d\n", h2.x, h2.y, h2.z, h2.v[0], h2.v[1], h2.v[2]);

    union Hello h3;
    h2.x = 31; h2.y = 32; h2.z = 33;
    printf("--> %d, %d, %d :: %d, %d, %d\n", h2.x, h2.y, h2.z, h2.v[0], h2.v[1], h2.v[2]);
    return 0;
}
// Hello: 12
// --> 11, 12, 13 :: 11, 12, 13
// --> 21, 22, 23 :: 21, 22, 23
// --> 31, 32, 33 :: 31, 32, 33

//                struct
//           ┌─────────────┐
//           ❮ x ❯❮ y ❯❮ z ❯
//   Hello   [ 0 ][ 1 ][ 2 ] :: 12 Bytes
//           └─────────────┘
//                array
```

## 공용체 내의 이름없는 공용체
공용체 내부에서 x, y, z 가 배열 인덱스 0번을 공유하는 형태다.
```c
#include <stdio.h>

union Hello {
    union { // 이름없는 공용체
        int x;
        int y;
        int z;
    };
    int v[3];
};

int main(int argc, char *argv[]) {
    printf("Hello: %zu\n", sizeof(union Hello));

    union Hello h4;
    h4.v[0] = 21; h4.v[1] = 22; h4.v[2] = 23;
    printf("--> %d, %d, %d :: %d, %d, %d\n", h4.x, h4.y, h4.z, h4.v[0], h4.v[1], h4.v[2]);

    return 0;
}
// Hello: 12
// --> 21, 21, 21 :: 21, 22, 23

//           union
//           ┌───┐
//           ❮ z ❯
//           ❮ y ❯
//           ❮ x ❯
//   Hello   [ 0 ][ 1 ][ 2 ] :: 12 Bytes
//           └─────────────┘
//                array
```

## 이런 거 어디다 쓰냐?
다음 Vector3 구조체처럼 멤버를 x, y, z 로 접근하면서도 배열로도 접근하기 위해서 쓴다. 즉, 같은 갑을 형태를 달리해서 접근할 때.
```c
#include <stdio.h>

struct Vector3 {
    union { // 이름없는 공용체
        struct { // 이름없는 구조체
            float x;
            float y;
            float z;
        };
        float v[3]; // 좌표배열
    };
    int tag;
};


int main(int argc, char *argv[]) {
    struct Vector3 pos;
    for (int i = 0; i < 3; i++) {
        pos.v[i] = 1.0f; // 배열에 자료 꼽기
    }
    pos.tag = 27;

    printf("%f, %f, %f : %d\n", pos.x, pos.y, pos.z, pos.tag);

    return 0;
}
```
```
Vector3   [ x ][ y ][ z ][tag]  :: 16 Bytes
          └─────────────┘
         union(arry/struct)
```

