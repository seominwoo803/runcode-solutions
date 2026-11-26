# 10. input 으로 값을 읽어오기

**난이도:** ★☆☆☆☆

## 문제

공백으로 구분된 두 정수를 입력받아 두 수의 합을 아래 형식으로 출력하세요.

[입력] 정수 두 개 (공백 구분)
[출력]
(첫수) + (둘째수) = (합)

## 내 코드

```c
# 입력은 input() 으로 읽습니다 (예: n = int(input()))
li = list(map(int,input().split()))
print("{} + {} = {}".format(li[0],li[1], li[0]+li[1]))
```

## 모범 답안

```python
a, b = map(int, input().split())
print(f"{a} + {b} = {a + b}")
```

_해결일: 2026-11-26_