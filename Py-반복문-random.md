```py
import random

# 난수
print(random.random())
# >>> 0.27819754204746483

# 난수의 생성 범위 지정
a = random.randint(1, 9)  # 1과 9 사이의 난수
print(a)
# >>> 3

i = 0
while i != 3:
    i = random.randint(1, 5)
    print(i)
# >>> 2
# >>> 5
# >>> 3
```