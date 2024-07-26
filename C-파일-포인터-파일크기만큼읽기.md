파일 포인터 옮겨 파일 크기만큼 읽기
====================
```
== 파일 스트림 ==
int    fseek(파일포인터, 이동할크기, 기준점);  // 성공하면 0반환. 실패하면 -1 반환.
long   ftell(파일포인터);      // 파일포인터의 현재 위치 반환. 실패하면 -1 반환.
void   rewind(파일포인터);     // 파일포인터를 파일 처음으로 옮김.

== fseek 기준점 매크로 ==
SEEK_SET    파일의 처음 위치     fseek(fp, 0, SEEK_SET); // 파일 포인터를 파일의 처음에서 0만큼 이동 : 파일의 처음
SEEK_CUR    파일의 현재 위치     fseek(fp, -10, SEEK_CUR); // 파일 포인터를 현재 위치에서 역방향으로 -10 이동
SEEK_END    파일의 끝 위치       fseek(fp, 0, SEEK_END); // 파일 포인터를 파일의 끝에서 0만큼 이동 : 파일의 끝
```

## 파일 크기 구하기
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    long size;
    FILE *fp = fopen("Hello.txt", "rt");
    
    fseek(fp, 0, SEEK_END);  // 파일의 끝에서 0만큼 이동함:파일의 끝
    size = ftell(fp);
    
    printf("=> %ld", size);
    fclose(fp);
    
    return 0;
}
```
```
                                                             ftell(fp) =>>> 13 반환
      ┌▶fseek(fp, 0, SEEK_SET)                            ┌▶ fseek(fp, 0, SEEK_END)
pos   0   1   2   3   4   5   6   7   8   9   10  11  12  13
      ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
      │ H │ e │ l │ l │ o │ , │   │ W │ o │ r │ l │ d │ ! █
      └─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┴─┬─┘ 
index   0   1   2   3   4   5   6   7   8   9   10  11  12
```



## 파일 크기만큼 파일 읽기
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char *buffer;
    int size;
    int count;
    
    FILE *fp = fopen("Hello.txt", "rt");
    fseek(fp, 0, SEEK_END); // 파일 포인터를 파일의 끝으로 이동시킴
    size = ftell(fp);       // 현재 파일 포인터의 위치 == 파일의 크기
    
    buffer = malloc(size + 1);   // NUL 이 들어갈 공간까지 확보
    memset(buffer, 0, size + 1); // 버퍼 초기화(NUL 이 들어갈 공간까지)
    
    rewind(fp); // fseek(fp, 0, SEEK_SET); 와 동일함. 파일을 처음부터 읽기 위해 파일포인터를 처음으로 옮김.
    count = fread(buffer, size, 1, fp);
    printf("%s, size:%d, count: %d\n", buffer, size, count);
    
    fclose(fp);
    free(buffer);
    return 0;
}
// Hello, World!, size:13, count: 1
```
```
          0   1   2   3   4   5   6   7   8   9   10  11  12  13
          ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
Hello.txt │ H │ e │ l │ l │ o │ , │   │ W │ o │ r │ l │ d │ ! │
          ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┐
buffer    │ H │ e │ l │ l │ o │ , │   │ W │ o │ r │ l │ d │ ! │ \0│
          └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
                                                               NUL 이 들어갈 공간까지 확보해야 함.
```
