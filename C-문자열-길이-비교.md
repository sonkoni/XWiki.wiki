문자열 길이 구하고 비교하기
==========
```c
== 문자열 길이 ==
size_t strlen(문자열); // string.h

== 문자열 비교 ==
int strcmp(왼쪽문자열, 오른쪽문자열); // string.h
아스키 비교. 동일하면 0 반환, 왼쪽문자열이 크면 양수 반환, 오른쪽문자열이 크면 음수 반환
```

## 문자열 길이
strlen 은 NUL 은 제외하고 순수 글자갯수만 반환한다.
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char *s1 = "Hello";
    char s2[] = "World";
    printf("%zu\n", strlen(s1));
    printf("%zu\n", strlen(s2));
    return 0;
}
// 5
// 5
```

## 문자열 비교
strcmp 는 두 문자열을 쌩 아스키로 비교한다. 반환값은 사용하지 말고 `-/0/+` 인지만 판단해야 한다. 윈도우는 `-1/0/1` 유닉스는 `-차이/0/+차이` 반환
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char s1[20];
    char s2[20];
    
    printf("문자열 두 개 입력: ");
    scanf("%s %s", s1, s2);
    
    char r;
    int ret = strcmp(s1, s2);
    if (ret && ret < 0) {
        r = '<';
    } else if (ret && ret > 0) {
        r = '>';
    } else {
        r = '=';
    }
    
    printf("%s %c %s", s1, r, s2);
    
    return 0;
}
// 문자열 두 개 입력: aaa abb
// aaa < abb
//
// 문자열 두 개 입력: aaa aaa
// aaa = aaa
//
// 문자열 두 개 입력: ac aaa
// ac > aaa
```