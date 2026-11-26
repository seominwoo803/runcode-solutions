# 51. range 의 시작, 끝, 간격

**난이도:** ★★☆☆☆

## 문제

세 정수 start, stop, step 을 입력받아 range(start, stop, step) 이 만드는 수를 공백으로 구분해 한 줄로 출력하세요. 만들어지는 수가 하나도 없으면 없음 을 출력합니다. (stop 은 포함되지 않습니다)

[입력] start stop step (공백 구분)
[출력]
(range 가 만드는 수들, 공백 구분) 또는 없음

## 내 코드

```c
# 입력은 input() 으로 읽습니다 (예: n = int(input()))
flag = True
s, e, st = map(int, input().split())
for i in range(s, e, st) :
    if flag == True :
        flag = False

    print(i, end = " ")
if flag :
   print("없음")
```

## 모범 답안

```python
start, stop, step = map(int, input().split())
nums = [str(i) for i in range(start, stop, step)]
print(" ".join(nums) if nums else "없음")
```

_해결일: 2026-11-26_