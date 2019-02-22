### 1. 정리

**오버로딩**
- 파이썬은 오버로딩을 지원하지 않는다(자바와 다름).
- 오버로딩 시도 시, 마지막에 선언한 함수만 출력된다.

**모듈**
- 모듈은 파이썬 파일이다.
- Import 시, 축약이 가능하다(예시: import numpy as np).

**경로**
- sys.path.append를 사용하여 path를 추가하면 영구적이지 않다.
- PYTHONPATH로 환경변수를 설정하면 영구적이다.

**패키지**
- __init__.py: 디렉토리 생성자이다.

**예외 처리**
- pass: 오류 회피 시 사용한다.
- raise: 오류를 발생시킨다.
- try, finally: 예외 발생 여부와 무관하게 항상 수행된다(파일 open 후 close 할 때 사용하면 좋다).

### 2. 보충
- 발생한 순서대로 try를 벗어난다.
- as 사용 시, 변수 중복은 상관 없다.

```Python
>>> def func():
...     try:
...         a=[1,2]; print(a[3]); 4/0;
...     except IndexError as e:
...         print(e)
...     except ZeroDivisionError as e:
...         print(e)
... 
>>> func()
list index out of range
>>> def func():
...     try:
...         4/0; a=[1,2]; print(a[3]);
...     except IndexError as e:
...         print(e)
...     except ZeroDivisionError as e:
...         print(e)
... 
>>> func()
division by zero
>>> def func():
...     try:
...         4/0; a=[1,2]; print(a[3]);
...     except IndexError as a:
...         print(a)
...     except ZeroDivisionError as b:
...         print(b)
... 
>>> func()
division by zero
```