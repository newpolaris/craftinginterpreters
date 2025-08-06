다음은 Lox의 전체 문법입니다. 언어의 각 부분을 소개하는 챕터에는 해당 문법 규칙이 포함되어 있지만, 여기서는 모든 규칙을 한 곳에 모았습니다.

## 구문 문법

구문 문법은 토큰의 선형 시퀀스를 중첩된 구문 트리 구조로 파싱하는 데 사용됩니다. 전체 Lox 프로그램(또는 단일 REPL 항목)과 일치하는 첫 번째 규칙부터 시작합니다.

```ebnf
program        → declaration* EOF ;
```

### 선언

프로그램은 일련의 선언이며, 이는 새로운 식별자를 바인딩하는 문 또는 다른 모든 문 유형입니다.

```ebnf
declaration    → classDecl
               | funDecl
               | varDecl
               | statement ;

classDecl      → "class" IDENTIFIER ( "<" IDENTIFIER )?
                 "{" function* "}" ;
funDecl        → "fun" function ;
varDecl        → "var" IDENTIFIER ( "=" expression )? ";" ;
```

### 문

나머지 문 규칙은 부수 효과를 생성하지만 바인딩을 도입하지는 않습니다.

```ebnf
statement      → exprStmt
               | forStmt
               | ifStmt
               | printStmt
               | returnStmt
               | whileStmt
               | block ;

exprStmt       → expression ";" ;
forStmt        → "for" "(" ( varDecl | exprStmt | ";" )
                           expression? ";"
                           expression? ")" statement ;
ifStmt         → "if" "(" expression ")" statement
                 ( "else" statement )? ;
printStmt      → "print" expression ";" ;
returnStmt     → "return" expression? ";" ;
whileStmt      → "while" "(" expression ")" statement ;
block          → "{" declaration* "}" ;
```

`block`은 문 규칙이지만 함수 본문과 같은 다른 몇 가지 규칙에서 비단말 기호로도 사용됩니다.

### 표현식

표현식은 값을 생성합니다. Lox에는 우선순위 수준이 다른 여러 단항 및 이항 연산자가 있습니다. 일부 언어의 문법은 우선순위 관계를 직접 인코딩하지 않고 다른 곳에서 지정합니다. 여기서는 각 우선순위 수준에 대해 별도의 규칙을 사용하여 명시적으로 만듭니다.

```ebnf
expression     → assignment ;

assignment     → ( call "." )? IDENTIFIER "=" assignment
               | logic_or ;

logic_or       → logic_and ( "or" logic_and )* ;
logic_and      → equality ( "and" equality )* ;
equality       → comparison ( ( "!=" | "==" ) comparison )* ;
comparison     → term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
term           → factor ( ( "-" | "+" ) factor )* ;
factor         → unary ( ( "/" | "*" ) unary )* ;

unary          → ( "!" | "-" ) unary | call ;
call           → primary ( "(" arguments? ")" | "." IDENTIFIER )* ;
primary        → "true" | "false" | "nil" | "this"
               | NUMBER | STRING | IDENTIFIER | "(" expression ")"
               | "super" "." IDENTIFIER ;
```

### 유틸리티 규칙

위의 규칙을 좀 더 깔끔하게 유지하기 위해 일부 문법은 재사용되는 몇 가지 헬퍼 규칙으로 분리됩니다.

```ebnf
function       → IDENTIFIER "(" parameters? ")" block ;
parameters     → IDENTIFIER ( "," IDENTIFIER )* ;
arguments      → expression ( "," expression )* ;
```

## 어휘 문법

어휘 문법은 스캐너가 문자를 토큰으로 그룹화하는 데 사용됩니다. 구문이 [문맥 자유][context free]인 반면, 어휘 문법은 [정규][regular]입니다 -- 재귀 규칙이 없다는 점에 유의하세요.

[context free]: https://en.wikipedia.org/wiki/Context-free_grammar
[regular]: https://en.wikipedia.org/wiki/Regular_grammar

```ebnf
NUMBER         → DIGIT+ ( "." DIGIT+ )? ;
STRING         → "\"" <any char except "\"">* "\"" ;
IDENTIFIER     → ALPHA ( ALPHA | DIGIT )* ;
ALPHA          → "a" ... "z" | "A" ... "Z" | "_" ;
DIGIT          → "0" ... "9" ;
```

```