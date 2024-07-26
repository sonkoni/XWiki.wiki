```
deque(반복가능객체)
```
```py
from collections import deque

a = deque([10, 20, 30])
print(a)
# >>> deque([10, 20, 30])

a.append(500)
print(a)
# >>> deque([10, 20, 30, 500])

# 덱의 왼쪽 요소 하나를 제거
a.popleft()
print(a)
# >>> deque([20, 30, 500])

# 덱의 오른쪽 요소 하나를 제거
a.pop()
print(a)
# >>> deque([20, 30])
```