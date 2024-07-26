두 점 사이의 거리 구하기
====================
```c
#include <stdio.h>
#include <math.h>

struct Point2D {
    int x;
    int y;
};

int main(int argc, char *argv[]) {
    struct Point2D p1;
    struct Point2D p2;
    
    p1.x = 30;
    p1.y = 20;
    
    p2.x = 60;
    p2.y = 50;
    
    int a = p2.x - p1.x;
    int b = p2.y - p1.y;
    
    double c = sqrt(pow(a, 2) + pow(b, 2));
    
    printf("=> %f, %f", c, hypot(a, b));
    
    return 0;
}
// => 42.426407, 42.426407
```

```
     • p2(60, 50)
    ╱│
   ╱ │     직선 p1-p2 의 길이 = √(x² + y²)
  ╱  │
 •───┘
p1(30, 20)
```
