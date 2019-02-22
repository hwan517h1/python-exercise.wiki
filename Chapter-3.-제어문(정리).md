## Chapter 3. 제어문

[(Jump To Python 3장 참고)](https://wikidocs.net/19)

### 1. 정리

**조건부 표현식**

```Python
if score >= 60:
    message = "success"
else:
    message = "failure"
```

위와 같은 식을 가독성을 높이기 위해 한 줄로 표현이 가능하다.

```Python
message = "success" if score >= 60 else "failure"
```
**x in (), x not in ()**

- x in 리스트, x not in 리스트
- x in 튜플, x not in 튜플
- x in 문자열, x not in 문자열

```Python
>>> 1 in [1, 2, 3]
True
>>> 'j' not in 'python'
True
```

**리스트 내포(List Comprehension)**
- [표현식 for 항목 in 객체 in 조건문]

```Python
>>> a = [1, 2, 3, 4]
>>> result = [num * 3 for num in a]
>>> print(result)
[3, 6, 9, 12]
```

### 2. 보충

- 함수 range의 인자는 항상 range(이상, 미만)이다.
- 역순도 가능하다(-- 연산 수행 가능함).

```Python
>>> for i in range(10, 1, -1):
...     print(i)
...
10
9
8
7
6
5
4
3
2

>>> for i in range(10, 1, -2):
...     print(i)
...
10
8
6
4
2
```

- 리스트는 중간에 변형이 가능하다.
- 자료 변형을 원하지 않으면 튜플을 이용한다.

```Python
>>> a=[1, 2, 3, 4, 5, 6, 7]
>>> for i in a:
...     print(a)
...     a[3] = 1000
...
[1, 2, 3, 4, 5, 6, 7]
[1, 2, 3, 1000, 5, 6, 7]
[1, 2, 3, 1000, 5, 6, 7]
[1, 2, 3, 1000, 5, 6, 7]
[1, 2, 3, 1000, 5, 6, 7]
[1, 2, 3, 1000, 5, 6, 7]
[1, 2, 3, 1000, 5, 6, 7]
```