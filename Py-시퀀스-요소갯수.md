시퀀스 요소갯수 구하기
====================
```
len(시퀀스객체)
```
```py
### 리스트와 튜플의 요소 갯수 구하기
a = ['a', 'b', 'c', 'd', 'e']
b = ('a', 'b', 'c', 'd')
print(len(a), len(b))
# >>> 5 4

### range 의 숫자 생성 갯수 구하기
c = range(0, 10, 2)
print(tuple(c), len(c))
# >>> (0, 2, 4, 6, 8) 5

### 문자열 길이 구하기
h = 'hello world!'
print(len(h))
# >>> 12

### UTF-8 문자열 바이트 수 구하기
# 한글을 utf-8 로 저장하면 한 글자당 3바이트이다.
# 따라서 다음 5개의 문자는 15바이트이다.
hh = '안녕하세요'
uu = hh.encode('utf-8')
print(type(uu), len(uu))
# >>> <class 'bytes'> 15
```