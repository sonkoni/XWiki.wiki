자료형 크기 구하기 `sizeof`
====================
```
sizeof 표현식  sizeof(자료형)  sizeof(표현식)
```

전용타입 `size_t`를 사용하며, printf 에서 `%zu` 로 받는다.

```c
int num1 = 0;

// sizeof 표현식 : 괄호 없이 쓴다.
size_t size = sizeof num1;
printf("num1의 크기: %zu\n", size);

// sizeof(자료형)
size_t size = sizeof(num1);
printf("num1의 크기: %zu\n", size);

// sizeof(표현식)
size_t size = sizeof(int);
printf("num1의 크기: %zu\n", size);
```
