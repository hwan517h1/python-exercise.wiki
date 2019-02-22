## Chapter 4. 프로그램 입출력

[(Jump To Python 4장 참고)](https://wikidocs.net/23)

### 1. 정리
**함수 파라미터**
- 초기값을 설정한 파라미터는 뒤에 위치하는 것이 좋음
- 파리미터 개수가 미정일 경우: *args(입력들을 전부 모아서 튜플로 만듦)

```Python
>>> def add_mul(choice, *args): 
...     if choice == "add": 
...         result = 0 
...         for i in args: 
...             result = result + i 
...     elif choice == "mul": 
...         result = 1 
...         for i in args: 
...             result = result * i 
...     return result 
...
>>> result = add_mul('add', 1, 2, 3, 4, 5)
>>> print(result)
15
>>> result = add_mul('mul', 1, 2, 3, 4, 5)
>>> print(result)
120
```

- 키워드 파라미터: **kwargs(입력들을 전부 모아서 딕셔너리로 만듦)

```Python
>>> def print_kwargs(**kwargs):
...     print(kwargs)
...
>>> print_kwargs(a=1)
{'a': 1}
>>> print_kwargs(name='foo', age=3)
{'age': 3, 'name': 'foo'}
```

**lambda**
- 람다식은 함수 객체이다.
- 람다함수는 그 자체로 실제 이름이 없는 함수이며, 표현식이기 때문에 대입에서 우변에 사용될 수 있고, 변수에 바인딩하여 이름을 부여할 수 있다.

```Python
>>> # 변수에 바인딩하여 lambda에 이름을 부여한 경우
...
>>> dict = {'fun':lambda x, y: x + y}
>>> dict['fun'](3, 4)
7

>>> # lambda를 통한 가독성 향상 예시
...
>>> def f(g, a, b):
...     return g(a, b)
...
>>> def g(x, y):
...     return x * y
...
>>> f(g, 3, 4)
12
>>> def f(g, a, b):
...     return g(a, b)
...
>>> f(lambda a, b: a * b, 2, 3)
6
```

- 함수 map(), filter(), reduce() 등에 lambda를 활용할 수 있음
- map(): 함수를 iterable의 모든 요소에 적용하여 함수에 의해 변경된 값을 반환함
- filter(): 인자로 사용되는 함수는 처리되는 각 요소에 대해 boolean 값을 반환함(True를 반환하면 그 요소는 남게 되고, False를 반환하면 그 요소는 제거됨)

```Python
>>> # 함수 map()에 lambda를 사용한 예시 
...
>>> a = [1, 2, 3, 4]
>>> b = [5, 6, 7, 8]
>>> list(map(lambda x, y: x + y, a, b))
[6, 8, 10 ,12]

>>> # 함수 filter()에 lambda를 사용한 예시 
...
>>> foo = [2, 18, 9, 22, 17, 24, 8, 12, 27]
>>> list(filter(lambda x: x % 3 == 0, foo))
[18, 9, 24, 12, 27]
```

### 2. 보충
- 문자열 + 연산보다 format(), %를 사용하여 긴 문자열을 조작하는 것이 효율적이다.