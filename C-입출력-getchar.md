getchar로 문자 하나 입력받기
==============================
`getchar` 는 문자 하나를 입력받은 뒤 결과를 반환한다. 여러 개 입력해도 첫 번째 문자만 반환한다.

```c
printf("문자 입력하세요: ");
char c1 = getchar();
printf("==> %c", c1);
// 문자 입력하세요: t
// ==> t
```

`getchar`는 입력스트림 버퍼에서 하나씩 꺼내오기 때문에 실행할 때마다 버퍼에서 꺼낸다.

```c
printf("문자 3개 입력해봐: ");
printf("==> %c", getchar());
printf("%c", getchar());
printf("%c", getchar());
// 문자 3개 입력해봐: abc
// ==> abc
```

`putchar` 는 쌍을 이룬다. 그냥 단순하게 한 글자 뱉어낸다.
```c
char c2 = 'a';
putchar(c2);
// a
```