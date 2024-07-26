시퀀스
====================
```
          시퀀스 자료형
 ┌──────┬──────┼─────┬────┬───────┐
list  tuple  range  str  bytes  bytesarray

공통기능
  값이 있는지 여부:   값 in 시퀀스객체         ; contains 검사로 bool 반환
  값이 없는지 여부:   값 not in 시퀀스객체     ; !contains 검사로 bool 반환
  시퀀스 객체 연결:   시퀀스객체1 + 시퀀스객체2  ; 덧셈 연산자로 이어붙인다.
  시퀀스 객체 반복:   시퀀스객체 * 정수        ; 곱셈 연산자로 횟수만큼 반복한다.

len(시퀀스객체)        # 시퀀스 객체의 요소 갯수(길이) 구하기
시퀀스객체[인덱스]       # 시퀀스 객체의 요소 접근
시퀀스객체[0]          # 첫 요소
시퀀스객체[-1]         # 마지막 요소
시퀀스객체[음수]        # 역순
시퀀스객체[인덱스] = 값  # 할당

del 시퀀스객체[인덱스]  # 해당 인덱스 삭제
```
### 특정 값이 있는지 확인하기
```py
arr = [0, 1, 2, 3, 4, 5]
isIn = 3 in arr
print(isIn)
# >>> True

isIn = 10 in arr
print(isIn)
# >>> False

isIn = 10 not in arr
print(isIn)
# >>> True
```

### 시퀀스 객체 연결하기
```py
# 시퀀스 객체 연결하기
a = [1, 2, 3, 4, 5]
b = [10, 20, 30, 40, 50]
print(a + b)
# >>> [1, 2, 3, 4, 5, 10, 20, 30, 40, 50]

# range 는 사용할 수 없다
k = range(0, 10) + range(10, 20)
print(k)
# >>> TypeError: unsupported operand type(s) for +: 'range' and 'range'

# 이때는 range 를 리스트 또는 튜플로 만들어서 연결하면 된다.
g = list(range(0, 5)) + list(range(10, 15))
print(g)
# >>> [0, 1, 2, 3, 4, 10, 11, 12, 13, 14]
```

### 문자열 연결하기
```py
# 문자열도 시퀀스다. 연결이 간단하다
h = 'hello, '
w = 'world'
print(h + w)
# >>> hello, world
```

### 문자열에 숫자 연결하기
```py
# 그냥 연결하면 자료형이 안 맞아서 연결이 안 된다.
k = 'hello: '
n = 23
print(k + n)
# >>> TypeError: can only concatenate str (not "int") to str

# 그래서 숫자를 문자로 바꿔서 연결하면 된다.
k = 'hello: '
n = 23
print(k + str(n))
# >>> hello: 23
```

### 시퀀스 반복하기
```py
a = [11, 22, 33]
print(a * 3)
# >>> [11, 22, 33, 11, 22, 33, 11, 22, 33]

# range 는 이 연산을 할 수 없다.
#   range(0, 4, 2) * 3 
# 이런 코드는 오류를 뱉는다.
# 그래서 리스트나 튜플로 바꾼 다음 반복해라.

print(list(range(0, 5, 2)) * 2)
# >>> [0, 2, 4, 0, 2, 4]
print(tuple(range(0, 5, 2)) * 2)
# >>> (0, 2, 4, 0, 2, 4)

# 문자열 연산자도 반복할 수 있다.
ts = 'hello'
print(ts * 3)
# >>> hellohellohello
```