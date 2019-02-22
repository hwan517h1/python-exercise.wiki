## **Python 스터디**
[(점프 투 파이썬 2장 참고)](https://wikidocs.net/11)
# **02. 자료형**

> 자료형(Data Type)은 컴퓨터 과학과 프로그래밍 언어에서 실수치, 정수, 불린 자료형 따위의 여러 종류의 데이터를 식별하는 분류로서, 더 나아가 해당 자료형에 대한 가능한 값, 해당 자료형에서 수행을 마칠 수 있는 명령들, 데이터의 의미, 해당 자료형의 값을 저장하는 방식을 결정한다. [(Wikipedia 인용)](https://ko.wikipedia.org/wiki/%EC%9E%90%EB%A3%8C%ED%98%95)
#

## **일반 자료형**
- 불린(Boolean), 문자(Character), 정수(Integer), 실수(Floating-point)
- 문자열(String)
#

## **Python 자료형 ✔︎**
- 불(Bool), 숫자(Number), 문자열(String)
- 리스트(List), 튜플(Tuple), 딕셔너리(Dictionary), 집합(Set)
- 변수
#

## **02-1. 숫자형**
- 숫자 = 정수 + 실수
    * 8진수(Octal), 16진수(Hexadecimal), 지수 표현
- 연산자
    * 제곱, 몫, 나머지

**예시 ➜**
~~~
>>> a = 1           # 양의 정수
>>> b = 0           # 0
>>> c = -0.1        # 음의 실수
>>> d = 0o77        # 8진수 (대문자 O도 가능함)
>>> e = 0xff        # 16진수 (대문자 X도 가능함)
>>> f = 3.14e-3     # 0.00314 (대문자 E도 가능함)

>>> a = 4
>>> b = 5
>>> a ** b
1024                # 제곱
>>> a // b
0                   # 몫 1
>>> b // a
1                   # 몫 2
>>> a % b
4                   # 나머지 1
>>> b & a
1                   # 나머지 2
~~~
#

## **02-2. 문자열 ✔︎**
- 생성
    * 한 줄인 경우: ", '
    * 여러 줄인 경우: """, '''
- 배열로 보기
    * 인덱싱(Indexing)
    * 슬라이싱(Slicing)
- 대입
    * 포매팅(Formatting)
- 연산
    * Concatenation: +
    * 곱하기: *
- 함수
    * len
    * count, find, index, join, upper, lower, lstrip, rstrip, strip, replace, split

**예시 ➜**
~~~
>>> line = "Naver's color is green"         # 따옴표 포함
>>> multiline = '''Color                    # 여러 줄
... Green
... '''
>>> multiline += line                       # Concatenation
>>> multiline
"Color\nGreen\nNaver's color is green"
>>> multiline + '%c' % '!'                  # 포매팅
"Color\nGreen\nNaver's color is green!"
>>> multiline.find('g')                     # 함수 find 이용
29
>>> multiline[multiline.find('g')].upper()  # 함수 upper 이용
'G'
>>> len(multiline)                          # 함수 len 이용
34
~~~
#

## **02-3. 리스트**
- 생성
    * [a, b, c, ...]
    * 요소: 어느 자료형이든 가능함(객체) ︎︎︎︎︎︎✔︎
- 배열로 보기
    * 인덱싱(Indexing)
    * 슬라이싱(Slicing)
    * 수정
    * 삭제: 함수 del 이용
- 연산
    * 더하기: +
    * 곱하기: *
- 함수
    * append, sort, reverse, index, insert, remove, pop, count, extend

**예시 ➜**
~~~
>>> a = list()
>>> a
[]                      # 비어 있음
>>> a.append(1)         # 함수 append 이용
>>> a.append([2, 3])    # 함수 append 이용
>>> a
[1, [2, 3]]
>>> a[0]                # 인덱싱 1
1
>>> a[-1]               # 인덱싱 2
[2, 3]
>>> a[1][1]             # 이중 리스트의 인덱싱
3
>>> b = a[:1]           # 슬라이싱
>>> b
[1]
>>> str(b[0]) + "st"    # 형 오류 유의
'1st'
~~~
#

## **02-4. 튜플**
- 리스트와 비교하기
    * 차이점: [] 대신 () 이용, 값 변경 불가능 ︎︎✔︎
    * 나머지는 동일함

**예시 ➜**
~~~
>>> t1 = (1, 2, 3, 4, 5)
>>> t2 = t1[1:3]    # 슬라이싱
>>> t3 = ('a', 'b')
>>> t2
(2, 3)
>>> t2 + t3         # 더하기
(2, 3, 'a', 'b')
~~~
#

## **02-5. 딕셔너리 ✔︎**
- 생성
    * {Key1:Value1, Key2:Value2, Key3:Value3, ...}
    * Key에는 변하지 않는 값을 사용하고(튜플은 가능하나 리스트와 딕셔너리는 불가능함), Value에는 변하는 값과 변하지 않는 값 모두 사용할 수 있음 ✔︎
- 특징
    * 순차적(ordered)인 리스트와 튜플과 다름(unordered): 순차성은 인덱싱과 슬라이싱의 전제임
    * Key가 중복된다면 1개를 제외한 나머지를 무시함
- 함수
    * keys, values, items, clear, get, in

**예시 ➜**
~~~
>>> dic = {'name':'Naver', 'birth':'19990602', '본사':'성남시'}
>>> dic
{'name': 'Naver', 'birth': '19990602', '본사': '성남시'}
>>> dic['본사']
'성남시'
>>> dic.get('본사')                     # 함수 get 이용
'성남시'
>>> dic.items()
dict_items([('name', 'Naver'), ('birth', '19990602'), ('본사', '성남시')])
>>> dic.keys()
dict_keys(['name', 'birth', '본사'])    # 객체 반환
>>> list(dic.keys())                   # 리스트로 변환
['name', 'birth', '본사']
~~~
#

## **02-6. 집합**
- 생성
    * set([1, 2, 3]), set("Hello")
    * 키워드 set을 이용함
- 특징
    * 딕셔너리처럼 순차적이지 않음(unordered): 인덱싱 이용하려면 변환 필요
    * 중복을 허용하지 않음: 필터 기능 ︎✔︎
- 연산
    * 교집합: &, 함수 intersection
    * 합집합: |, 함수 union
    * 차집합: -, 함수 difference
- 함수
    * add, update, remove

**예시 ➜**
~~~
>>> s1 = set([1, 2, 3])
>>> s2 = set([4, 5])
>>> s3 = set("Hello")
>>> s1
{1, 2, 3}
>> s3
{'l', 'o', 'H', 'e'}    # 순차적이지 않음
>>> l1 = list(s1)       # 인덱싱 이용할 때
>>> l1[0]
1
>>> s1.intersection(s2)
set()                   # 비어 있음
~~~
#

## **02-7. 불**
- 값: True, False
- 조건문과 자료형의 참과 거짓 ✔︎
- 불 연산: 함수 bool 이용함

**예시 ➜**
~~~
>>> a = 1
>>> b = 0
>>> c = ""
>>> bool(a)
True
>>> bool(b)
False
>>> bool(c)
False   # 문자열, 리스트, 튜플, 딕셔너리 등은 값이 비어 있으면 거짓이 됨
~~~
#

## **02-8. 변수**
- C나 Java와 다르게 Python은 변수에 저장된 값을 스스로 판단하여 자료형을 알아냄 ✔︎
- 생성: =(Assignment)를 통해 객체를 가리킴(주소)
- 복사
    * [:]
    * copy

**예시 ➜**
~~~
>>> i, j = 1, 2             # 다양한 방식으로 변수 생성 가능
>>> i
1
>>> j
2
>>> i, j = j, i             # 간단한 swap
>>> i
2
>>> j
1

>>> a = [1, 2, 3]
>>> b = a[:2]               # 복사 1
>>> b
[1, 2]
>>> from copy import copy   # 복사 2
>>> c = copy(a)
>>> c
[1, 2, 3]
~~~
#