```py
# elif 와 else 는 단략평가이므로 실행되지 않을 수 있다.
# 어느 언어나 이런 건 똑같다.

x = int(input('숫자 하나 넣어봐: '))
if x == 1:
    pass        # 조건문에서 코드 생략. 보통 TODO 를 만들 때 사용한다.
elif x == 2:
    print('2 이다')
else:
    print('2 초과 값이다.')
    
print('== 끝 ==')
```

```py
# 불연산에서 None 이 False 로 취급되지만 None 과 False 는 다르다.
# 어느 언어나 false 와 null 은 다르잖아.
print(None == False)
# >>> False
print(None is False)
# >>> False
```