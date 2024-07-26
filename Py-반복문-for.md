for in 시퀀스
====================
```
# 반복할 횟수를 지정하여 반복하기
for 변수 in range(횟수):
    반복할코드

for 변수 in range(이상, 미만):
    반복할코드

for 변수 in range(이상, 미만, 증가폭):
    반복할코드

# reversed 를 사용하여 시퀀스 결과를 반대로 뒤집음
for 변수 in reversed(range(...)):
    반복할코드

# 시퀀스 객체라면 모두 반복 가능
for i in list(...):
    반복할코드
```
```py
for i in range(5):
    print('Hello:', i)
# >>> Hello: 0
# >>> Hello: 1
# >>> Hello: 2
# >>> Hello: 3
# >>> Hello: 4

for j in range(5, 10):
    print('World:', j)
# >>> World: 5
# >>> World: 6
# >>> World: 7
# >>> World: 8
# >>> World: 9
    
for k in range(0, 10, 2):
    print('Hoho:', k)
# >>> Hoho: 0
# >>> Hoho: 2
# >>> Hoho: 4
# >>> Hoho: 6
# >>> Hoho: 8
    
for l in range(10, 0, -2):
    print('Huhu:', l)
# >>> Huhu: 10
# >>> Huhu: 8
# >>> Huhu: 6
# >>> Huhu: 4
# >>> Huhu: 2

# reversed 를 사용하여 시퀀스 결과를 반대로 뒤집음
for r in reversed(range(5)):
    print('Ruru:', r)
# >>> Ruru: 4
# >>> Ruru: 3
# >>> Ruru: 2
# >>> Ruru: 1
# >>> Ruru: 0

print(i, j, k, l, r)  # 루프를 나왔는데도 변수가 살아있다. 뭐여 이거...
# >>> 4 9 8 2, 0
```

### 시퀀스 반복
```py
for i in ['a', 'b', 'c', 'd']:
    print('Hello:', i)

# >>> Hello: a
# >>> Hello: b
# >>> Hello: c
# >>> Hello: d

for i in 'world':
    print('Hello,', i)
# >>> Hello, w
# >>> Hello, o
# >>> Hello, r
# >>> Hello, l
# >>> Hello, d
```