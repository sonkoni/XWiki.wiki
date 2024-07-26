> [[stdio.h|C-stdio.h]]

puts
==============================
문자열을 간단히 표준출력. 줄바꿈까지 해준다.
```c
int puts(const char *str);
// 성공하면 음수가 아닌 값을 반환. 실패하면 EOF(-1) 반환
// printf("%s\n", str); 와 동일. 줄바꿈해준다.
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char *hh = "hello";
    puts(hh);
    puts(hh);
    return 0;
}
// hello
// hello
```
