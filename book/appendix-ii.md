여러분의 교양을 위해, [우리가 만든 작은 스크립트][generator]가 jlox의 구문 트리 클래스를 자동으로 생성하기 위해 만든 코드가 여기 있습니다.

[generator]: representing-code.html#metaprogramming-the-trees

## 표현식

표현식은 "[코드 표현하기](representing-code.html)"에서 소개된, 우리가 처음 보게 되는 구문 트리 노드입니다. 주 Expr 클래스는 특정 표현식 유형에 대해 디스패치하는 데 사용되는 방문자 인터페이스를 정의하고, 다른 표현식 하위 클래스를 중첩 클래스로 포함합니다.

^code expr

### 할당 표현식

변수 할당은 "[문과 상태](statements-and-state.html#assignment)"에서 소개됩니다.

^code expr-assign

### 이항 표현식

이항 연산자는 "[코드 표현하기](representing-code.html)"에서 소개됩니다.

^code expr-binary

### 호출 표현식

함수 호출 표현식은 "[함수](functions.html#function-calls)"에서 소개됩니다.

^code expr-call

### Get 표현식

속성 접근, 또는 "get" 표현식은 "[클래스](classes.html#properties-on-instances)"에서 소개됩니다.

^code expr-get

### 그룹화 표현식

표현식을 그룹화하기 위해 괄호를 사용하는 것은 "[코드 표현하기](representing-code.html)"에서 소개됩니다.

^code expr-grouping

### 리터럴 표현식

리터럴 값 표현식은 "[코드 표현하기](representing-code.html)"에서 소개됩니다.

^code expr-literal

### 논리 표현식

논리 `and` 및 `or` 연산자는 "[제어 흐름](control-flow.html#logical-operators)"에서 소개됩니다.

^code expr-logical

### Set 표현식

속성 할당, 또는 "set" 표현식은 "[클래스](classes.html#properties-on-instances)"에서 소개됩니다.

^code expr-set

### Super 표현식

`super` 표현식은 "[상속](inheritance.html#calling-superclass-methods)"에서 소개됩니다.

^code expr-super

### This 표현식

`this` 표현식은 "[클래스](classes.html#this)"에서 소개됩니다.

^code expr-this

### 단항 표현식

단항 연산자는 "[코드 표현하기](representing-code.html)"에서 소개됩니다.

^code expr-unary

### 변수 표현식

변수 접근 표현식은 "[문과 상태](statements-and-state.html#variable-syntax)"에서 소개됩니다.

^code expr-variable

## 문

문은 표현식과 독립적인 구문 트리 노드의 두 번째 계층을 형성합니다. 우리는 "[문과 상태](statements-and-state.html)"에서 처음 몇 개를 추가합니다.

^code stmt

### 블록 문

지역 범위를 정의하는 중괄호 블록 문은 "[문과 상태](statements-and-state.html#block-syntax-and-semantics)"에서 소개됩니다.

^code stmt-block

### 클래스 문

클래스 선언은 놀랍지 않게도 "[클래스](classes.html#class-declarations)"에서 소개됩니다.

^code stmt-class

### 표현식 문

표현식 문은 "[문과 상태](statements-and-state.html#statements)"에서 소개됩니다.

^code stmt-expression

### 함수 문

함수 선언은 예상대로 "[함수](functions.html#function-declarations)"에서 소개됩니다.

^code stmt-function

### If 문

`if` 문은 "[제어 흐름](control-flow.html#conditional-execution)"에서 소개됩니다.

^code stmt-if

### Print 문

`print` 문은 "[문과 상태](statements-and-state.html#statements)"에서 소개됩니다.

^code stmt-print

### Return 문

반환할 함수가 필요하므로 `return` 문은 "[함수](functions.html#return-statements)"에서 소개됩니다.

^code stmt-return

### 변수 문

변수 선언은 "[문과 상태](statements-and-state.html#variable-syntax)"에서 소개됩니다.

^code stmt-var

### While 문

`while` 문은 "[제어 흐름](control-flow.html#while-loops)"에서 소개됩니다.

^code stmt-while