> 지도, 아무리 대략적이라도 있어야 합니다. 그렇지 않으면 모든 곳을 방황하게 됩니다. *반지의 제왕*에서 나는 누구도 주어진 하루에 갈 수 있는 거리 이상으로 가게 하지 않았습니다.

> <cite>J. R. R. Tolkien</cite>

우리는 모든 곳을 방황하고 싶지 않으므로, 출발하기 전에 이전 언어 구현자들이 그린 영토를 스캔해 보겠습니다. 그것은 우리가 어디로 가는지와 다른 사람들이 취한 대안 경로를 이해하는 데 도움이 될 것입니다.

먼저, 약어를 정하겠습니다. 이 책의 많은 부분은 언어의 *구현*에 관한 것이며, 이는 어떤 종류의 플라톤적 이상 형태에서 *언어 자체*와 구별됩니다. "스택", "바이트코드", "재귀 하강" 같은 것은 특정 구현이 사용할 수 있는 너트와 볼트입니다. 사용자의 관점에서, 결과 장치가 언어의 사양을 충실히 따르는 한, 그것은 모두 구현 세부 사항입니다.

우리는 그 세부 사항에 많은 시간을 보낼 테니, 매번 "언어 *구현*"이라고 써야 한다면 제 손가락이 닳을 것입니다. 대신, 구별이 중요하지 않으면 "언어"를 사용하여 언어나 구현, 또는 둘 다를 가리킬 것입니다.

## 언어의 부분

엔지니어들은 컴퓨팅의 암흑기부터 프로그래밍 언어를 구축해 왔습니다. 컴퓨터와 대화할 수 있게 되자마자, 우리는 그렇게 하는 것이 너무 어렵다는 것을 발견하고, 그들의 도움을 요청했습니다. 오늘날의 기계가 문자 그대로 백만 배 빠르고 저장 공간이 몇 배나 많음에도 불구하고, 프로그래밍 언어를 구축하는 방식이 거의 변하지 않았다는 것이 매력적입니다.

언어 디자이너들이 탐구한 영역은 방대하지만, 그들이 새긴 길은 <span name="dead">적습니다</span>. 모든 언어가 정확히 같은 경로를 따르지는 않습니다 -- 일부는 지름길을 하나나 둘 취합니다 -- 하지만 그렇지 않으면, Grace Hopper 제독의 첫 COBOL 컴파일러부터 Git 저장소 어딘가에 제대로 편집되지 않은 단일 README으로 "문서"가 구성된 뜨거운 새로운 JavaScript로 트랜스파일되는 언어까지 안심할 만큼 비슷합니다.

<aside name="dead">

확실히 막다른 길이 있으며, 인용이 없는 CS 논문의 슬픈 작은 막다른 골목과 메모리가 개별 바이트로 측정될 때만 의미가 있었던 지금은 잊힌 최적화가 있습니다.

</aside>

저는 구현이 선택할 수 있는 경로의 네트워크를 산을 오르는 것으로 시각화합니다. 프로그램의 원시 소스 텍스트, 문자 그대로 문자열로 시작합니다. 각 단계는 프로그램을 분석하고, 의미 -- 저자가 컴퓨터가 하기를 원하는 것 -- 가 더 분명해지는 더 높은 수준의 표현으로 변환합니다.

결국 우리는 정상에 도달합니다. 사용자의 프로그램에 대한 조감도를 가지며, 그들의 코드가 *의미하는 바*를 볼 수 있습니다. 우리는 산의 다른 쪽으로 하강을 시작합니다. 이 최고 수준의 표현을 점점 더 낮은 수준의 형태로 변환하여 CPU가 실제로 실행할 수 있는 것에 점점 더 가까워집니다.

<img src="image/a-map-of-the-territory/mountain.png" alt="The branching paths a language may take over the mountain." class="wide" />

각각의 그 길과 관심 지점을 추적해 보겠습니다. 우리의 여정은 사용자의 소스 코드의 맨 텍스트로 왼쪽에서 시작합니다:

<img src="image/a-map-of-the-territory/string.png" alt="var average = (min + max) / 2;" />

### 스캐닝

첫 번째 단계는 **스캐닝**이며, **렉싱** 또는 (누군가를 감동시키려 한다면) **어휘 분석**이라고도 합니다. 모두 거의 같은 의미입니다. "렉싱"이 사악한 슈퍼빌런이 할 것 같은 소리라서 좋아하지만, 약간 더 흔한 것 같아서 "스캐닝"을 사용할 것입니다.

**스캐너** (또는 **렉서**)는 문자들의 선형 스트림을 받아서 <span name="word">"단어"</span>에 더 가까운 것으로 덩어리화합니다. 프로그래밍 언어에서, 이러한 단어 각각은 **토큰**이라고 불립니다. 일부 토큰은 단일 문자입니다, '('와 ','처럼. 다른 것들은 여러 문자일 수 있습니다, 숫자('123'), 문자열 리터럴('"hi!"'), 식별자('min')처럼.

<aside name="word">

"Lexical"은 그리스어 뿌리 "lex"에서 왔으며, "단어"를 의미합니다.

</aside>

소스 파일의 일부 문자는 실제로 아무 의미가 없습니다. 공백은 종종 무의미하며, 주석은 정의상 언어에 의해 무시됩니다. 스캐너는 보통 이것들을 버리고, 의미 있는 토큰의 깨끗한 시퀀스를 남깁니다.

<img src="image/a-map-of-the-territory/tokens.png" alt="[var] [average] [=] [(] [min] [+] [max] [)] [/] [2] [;]" />

### 파싱

다음 단계는 **파싱**입니다. 여기서 우리의 구문이 **문법**을 얻습니다 -- 더 작은 부분으로부터 더 큰 표현과 문장을 구성하는 능력. 영어 수업에서 문장을 도표화한 적이 있나요? 그렇다면, 파서가 하는 일을 한 것입니다, 영어에는 수천 개의 "키워드"와 넘쳐나는 모호함의 풍요가 있다는 점을 제외하고. 프로그래밍 언어는 훨씬 간단합니다.

**파서**는 토큰의 평평한 시퀀스를 취하고 문법의 중첩된 성질을 반영하는 트리 구조를 구축합니다. 이러한 트리에는 몇 가지 다른 이름이 있습니다 -- **파스 트리** 또는 **추상 구문 트리** -- 원시 언어의 구문 구조에 얼마나 가까운지에 따라 다릅니다. 실제로, 언어 해커들은 보통 **구문 트리**, **AST**, 또는 종종 그냥 **트리**라고 부릅니다.

<img src="image/a-map-of-the-territory/ast.png" alt="An abstract syntax tree." />

파싱은 컴퓨터 과학에서 인공 지능 커뮤니티와 밀접하게 연결된 길고 풍부한 역사를 가지고 있습니다. 오늘날 프로그래밍 언어를 파싱하는 데 사용되는 많은 기술은 원래 AI 연구자들이 컴퓨터가 우리와 대화하게 하려고 *인간* 언어를 파싱하기 위해 고안되었습니다.

인간 언어는 그 파서들이 처리할 수 있는 엄격한 문법에 너무 지저분하다는 것이 밝혀졌지만, 프로그래밍 언어의 더 간단한 인공 문법에는 완벽하게 맞았습니다. 아쉽게도, 우리 결함 있는 인간들은 여전히 그 단순한 문법을 잘못 사용하므로, 파서의 작업에는 **구문 오류**를 보고하는 것도 포함됩니다.

### 정적 분석

첫 두 단계는 모든 구현에서 꽤 비슷합니다. 이제, 각 언어의 개별 특성이 작용하기 시작합니다. 이 시점에서, 우리는 코드의 구문 구조를 압니다 -- 어떤 표현이 어디에 중첩되어 있는지 같은 것 -- 하지만 그 이상은 알지 못합니다.

'a + b' 같은 표현에서, 우리는 'a'와 'b'를 더한다는 것을 알지만, 그 이름들이 무엇을 가리키는지 모릅니다. 그것들은 지역 변수인가요? 전역인가요? 어디에 정의되었나요?

대부분의 언어가 하는 첫 번째 분석은 **바인딩** 또는 **해결**이라고 합니다. 각 **식별자**에 대해, 그 이름이 어디에 정의되었는지 찾고 둘을 연결합니다. 여기서 **스코프**가 작용합니다 -- 특정 이름이 특정 선언을 가리키는 데 사용될 수 있는 소스 코드의 영역입니다.

언어가 <span name="type">정적으로 타입</span>이라면, 이것이 타입 체크를 하는 때입니다. 'a'와 'b'가 어디에 선언되었는지 알게 되면, 그들의 타입도 알아낼 수 있습니다. 그런 다음 그 타입들이 서로 더하는 것을 지원하지 않으면, **타입 오류**를 보고합니다.

<aside name="type">

The language we'll build in this book is dynamically typed, so it will do its
type checking later, at runtime.

</aside>

Take a deep breath. We have attained the summit of the mountain and a sweeping
view of the user's program. All this semantic insight that is visible to us from
analysis needs to be stored somewhere. There are a few places we can squirrel it
away:

* Often, it gets stored right back as **attributes** on the syntax tree
  itself -- extra fields in the nodes that aren't initialized during parsing
  but get filled in later.

* Other times, we may store data in a lookup table off to the side. Typically,
  the keys to this table are identifiers -- names of variables and declarations.
  In that case, we call it a **symbol table** and the values it associates with
  each key tell us what that identifier refers to.

* The most powerful bookkeeping tool is to transform the tree into an entirely
  new data structure that more directly expresses the semantics of the code.
  That's the next section.

Everything up to this point is considered the **front end** of the
implementation. You might guess everything after this is the **back end**, but
no. Back in the days of yore when "front end" and "back end" were coined,
compilers were much simpler. Later researchers invented new phases to stuff
between the two halves. Rather than discard the old terms, William Wulf and
company lumped those new phases into the charming but spatially paradoxical name
**middle end**.

### 중간 표현

You can think of the compiler as a pipeline where each stage's job is to
organize the data representing the user's code in a way that makes the next
stage simpler to implement. The front end of the pipeline is specific to the
source language the program is written in. The back end is concerned with the
final architecture where the program will run.

In the middle, the code may be stored in some <span name="ir">**intermediate
representation**</span> (**IR**) that isn't tightly tied to either the source or
destination forms (hence "intermediate"). Instead, the IR acts as an interface
between these two languages.

<aside name="ir">

There are a few well-established styles of IRs out there. Hit your search engine
of choice and look for "control flow graph", "static single-assignment",
"continuation-passing style", and "three-address code".

</aside>

This lets you support multiple source languages and target platforms with less
effort. Say you want to implement Pascal, C, and Fortran compilers, and you want
to target x86, ARM, and, I dunno, SPARC. Normally, that means you're signing up
to write *nine* full compilers: Pascal&rarr;x86, C&rarr;ARM, and every other
combination.

A <span name="gcc">shared</span> intermediate representation reduces that
dramatically. You write *one* front end for each source language that produces
the IR. Then *one* back end for each target architecture. Now you can mix and
match those to get every combination.

<aside name="gcc">

If you've ever wondered how [GCC][] supports so many crazy languages and
architectures, like Modula-3 on Motorola 68k, now you know. Language front ends
target one of a handful of IRs, mainly [GIMPLE][] and [RTL][]. Target back ends
like the one for 68k then take those IRs and produce native code.

[gcc]: https://en.wikipedia.org/wiki/GNU_Compiler_Collection
[gimple]: https://gcc.gnu.org/onlinedocs/gccint/GIMPLE.html
[rtl]: https://gcc.gnu.org/onlinedocs/gccint/RTL.html

</aside>

There's another big reason we might want to transform the code into a form that
makes the semantics more apparent...

### 최적화

Once we understand what the user's program means, we are free to swap it out
with a different program that has the *same semantics* but implements them more
efficiently -- we can **optimize** it.

A simple example is **constant folding**: if some expression always evaluates to
the exact same value, we can do the evaluation at compile time and replace the
code for the expression with its result. If the user typed in this:

```java
pennyArea = 3.14159 * (0.75 / 2) * (0.75 / 2);
```

we could do all of that arithmetic in the compiler and change the code to:

```java
pennyArea = 0.4417860938;
```

Optimization is a huge part of the programming language business. Many language
hackers spend their entire careers here, squeezing every drop of performance
they can out of their compilers to get their benchmarks a fraction of a percent
faster. It can become a sort of obsession.

We're mostly going to <span name="rathole">hop over that rathole</span> in this
book. Many successful languages have surprisingly few compile-time
optimizations. For example, Lua and CPython generate relatively unoptimized
code, and focus most of their performance effort on the runtime.

<aside name="rathole">

If you can't resist poking your foot into that hole, some keywords to get you
started are "constant propagation", "common subexpression elimination", "loop
invariant code motion", "global value numbering", "strength reduction", "scalar
replacement of aggregates", "dead code elimination", and "loop unrolling".

</aside>

### 코드 생성

We have applied all of the optimizations we can think of to the user's program.
The last step is converting it to a form the machine can actually run. In other
words, **generating code** (or **code gen**), where "code" here usually refers to
the kind of primitive assembly-like instructions a CPU runs and not the kind of
"source code" a human might want to read.

Finally, we are in the **back end**, descending the other side of the mountain.
From here on out, our representation of the code becomes more and more
primitive, like evolution run in reverse, as we get closer to something our
simple-minded machine can understand.

We have a decision to make. Do we generate instructions for a real CPU or a
virtual one? If we generate real machine code, we get an executable that the OS
can load directly onto the chip. Native code is lightning fast, but generating
it is a lot of work. Today's architectures have piles of instructions, complex
pipelines, and enough <span name="aad">historical baggage</span> to fill a 747's
luggage bay.

Speaking the chip's language also means your compiler is tied to a specific
architecture. If your compiler targets [x86][] machine code, it's not going to
run on an [ARM][] device. All the way back in the '60s, during the
Cambrian explosion of computer architectures, that lack of portability was a
real obstacle.

<aside name="aad">

For example, the [AAD][] ("ASCII Adjust AX Before Division") instruction lets
you perform division, which sounds useful. Except that instruction takes, as
operands, two binary-coded decimal digits packed into a single 16-bit register.
When was the last time *you* needed BCD on a 16-bit machine?

[aad]: http://www.felixcloutier.com/x86/AAD.html

</aside>

[x86]: https://en.wikipedia.org/wiki/X86
[arm]: https://en.wikipedia.org/wiki/ARM_architecture

To get around that, hackers like Martin Richards and Niklaus Wirth, of BCPL and
Pascal fame, respectively, made their compilers produce *virtual* machine code.
Instead of instructions for some real chip, they produced code for a
hypothetical, idealized machine. Wirth called this **p-code** for *portable*,
but today, we generally call it **bytecode** because each instruction is often a
single byte long.

These synthetic instructions are designed to map a little more closely to the
language's semantics, and not be so tied to the peculiarities of any one
computer architecture and its accumulated historical cruft. You can think of it
like a dense, binary encoding of the language's low-level operations.

### 가상 머신

If your compiler produces bytecode, your work isn't over once that's done. Since
there is no chip that speaks that bytecode, it's your job to translate. Again,
you have two options. You can write a little mini-compiler for each target
architecture that converts the bytecode to native code for that machine. You
still have to do work for <span name="shared">each</span> chip you support, but
this last stage is pretty simple and you get to reuse the rest of the compiler
pipeline across all of the machines you support. You're basically using your
bytecode as an intermediate representation.

<aside name="shared" class="bottom">

The basic principle here is that the farther down the pipeline you push the
architecture-specific work, the more of the earlier phases you can share across
architectures.

There is a tension, though. Many optimizations, like register allocation and
instruction selection, work best when they know the strengths and capabilities
of a specific chip. Figuring out which parts of your compiler can be shared and
which should be target-specific is an art.

</aside>

Or you can write a <span name="vm">**virtual machine**</span> (**VM**), a
program that emulates a hypothetical chip supporting your virtual architecture
at runtime. Running bytecode in a VM is slower than translating it to native
code ahead of time because every instruction must be simulated at runtime each
time it executes. In return, you get simplicity and portability. Implement your
VM in, say, C, and you can run your language on any platform that has a C
compiler. This is how the second interpreter we build in this book works.

<aside name="vm">

The term "virtual machine" also refers to a different kind of abstraction. A
**system virtual machine** emulates an entire hardware platform and operating
system in software. This is how you can play Windows games on your Linux
machine, and how cloud providers give customers the user experience of
controlling their own "server" without needing to physically allocate separate
computers for each user.

The kind of VMs we'll talk about in this book are **language virtual machines**
or **process virtual machines** if you want to be unambiguous.

</aside>

### 런타임

We have finally hammered the user's program into a form that we can execute. The
last step is running it. If we compiled it to machine code, we simply tell the
operating system to load the executable and off it goes. If we compiled it to
bytecode, we need to start up the VM and load the program into that.

In both cases, for all but the basest of low-level languages, we usually need
some services that our language provides while the program is running. For
example, if the language automatically manages memory, we need a garbage
collector going in order to reclaim unused bits. If our language supports
"instance of" tests so you can see what kind of object you have, then we need
some representation to keep track of the type of each object during execution.

All of this stuff is going at runtime, so it's called, appropriately, the
**runtime**. In a fully compiled language, the code implementing the runtime
gets inserted directly into the resulting executable. In, say, [Go][], each
compiled application has its own copy of Go's runtime directly embedded in it.
If the language is run inside an interpreter or VM, then the runtime lives
there. This is how most implementations of languages like Java, Python, and
JavaScript work.

[go]: https://golang.org/

## 지름길과 대안 경로

That's the long path covering every possible phase you might implement. Many
languages do walk the entire route, but there are a few shortcuts and alternate
paths.

### 싱글 패스 컴파일러

Some simple compilers interleave parsing, analysis, and code generation so that
they produce output code directly in the parser, without ever allocating any
syntax trees or other IRs. These <span name="sdt">**single-pass
compilers**</span> restrict the design of the language. You have no intermediate
data structures to store global information about the program, and you don't
revisit any previously parsed part of the code. That means as soon as you see
some expression, you need to know enough to correctly compile it.

<aside name="sdt">

[**Syntax-directed translation**][pass] is a structured technique for building
these all-at-once compilers. You associate an *action* with each piece of the
grammar, usually one that generates output code. Then, whenever the parser
matches that chunk of syntax, it executes the action, building up the target
code one rule at a time.

[pass]: https://en.wikipedia.org/wiki/Syntax-directed_translation

</aside>

Pascal and C were designed around this limitation. At the time, memory was so
precious that a compiler might not even be able to hold an entire *source file*
in memory, much less the whole program. This is why Pascal's grammar requires
type declarations to appear first in a block. It's why in C you can't call a
function above the code that defines it unless you have an explicit forward
declaration that tells the compiler what it needs to know to generate code for a
call to the later function.

### 트리 워크 인터프리터

Some programming languages begin executing code right after parsing it to an AST
(with maybe a bit of static analysis applied). To run the program, the
interpreter traverses the syntax tree one branch and leaf at a time, evaluating
each node as it goes.

This implementation style is common for student projects and little languages,
but is not widely used for <span name="ruby">general-purpose</span> languages
since it tends to be slow. Some people use "interpreter" to mean only these
kinds of implementations, but others define that word more generally, so I'll
use the inarguably explicit **tree-walk interpreter** to refer to these. Our
first interpreter rolls this way.

<aside name="ruby">

A notable exception is early versions of Ruby, which were tree walkers. At 1.9,
the canonical implementation of Ruby switched from the original MRI (Matz's Ruby
Interpreter) to Koichi Sasada's YARV (Yet Another Ruby VM). YARV is a
bytecode virtual machine.

</aside>

### 트랜스파일러

<span name="gary">Writing</span> a complete back end for a language can be a lot
of work. If you have some existing generic IR to target, you could bolt your
front end onto that. Otherwise, it seems like you're stuck. But what if you
treated some other *source language* as if it were an intermediate
representation?

You write a front end for your language. Then, in the back end, instead of doing
all the work to *lower* the semantics to some primitive target language, you
produce a string of valid source code for some other language that's about as
high level as yours. Then, you use the existing compilation tools for *that*
language as your escape route off the mountain and down to something you can
execute.

They used to call this a **source-to-source compiler** or a **transcompiler**.
After the rise of languages that compile to JavaScript in order to run in the
browser, they've affected the hipster sobriquet **transpiler**.

<aside name="gary">

The first transcompiler, XLT86, translated 8080 assembly into 8086 assembly.
That might seem straightforward, but keep in mind the 8080 was an 8-bit chip and
the 8086 a 16-bit chip that could use each register as a pair of 8-bit ones.
XLT86 did data flow analysis to track register usage in the source program and
then efficiently map it to the register set of the 8086.

It was written by Gary Kildall, a tragic hero of computer science if there
ever was one. One of the first people to recognize the promise of
microcomputers, he created PL/M and CP/M, the first high-level language and OS
for them.

He was a sea captain, business owner, licensed pilot, and motorcyclist. A TV
host with the Kris Kristofferson-esque look sported by dashing bearded dudes in
the '80s. He took on Bill Gates and, like many, lost, before meeting his end in
a biker bar under mysterious circumstances. He died too young, but sure as hell
lived before he did.

</aside>

While the first transcompiler translated one assembly language to another,
today, most transpilers work on higher-level languages. After the viral spread
of UNIX to machines various and sundry, there began a long tradition of
compilers that produced C as their output language. C compilers were available
everywhere UNIX was and produced efficient code, so targeting C was a good way
to get your language running on a lot of architectures.

Web browsers are the "machines" of today, and their "machine code" is
JavaScript, so these days it seems [almost every language out there][js] has a
compiler that targets JS since that's the <span name="js">main</span> way to get
your code running in a browser.

[js]: https://github.com/jashkenas/coffeescript/wiki/list-of-languages-that-compile-to-js

<aside name="js">

JS used to be the *only* way to execute code in a browser. Thanks to
[WebAssembly][], compilers now have a second, lower-level language they can
target that runs on the web.

[webassembly]: https://github.com/webassembly/

</aside>

The front end -- scanner and parser -- of a transpiler looks like other
compilers. Then, if the source language is only a simple syntactic skin over the
target language, it may skip analysis entirely and go straight to outputting the
analogous syntax in the destination language.

If the two languages are more semantically different, you'll see more of the
typical phases of a full compiler including analysis and possibly even
optimization. Then, when it comes to code generation, instead of outputting some
binary language like machine code, you produce a string of grammatically correct
source (well, destination) code in the target language.

Either way, you then run that resulting code through the output language's
existing compilation pipeline, and you're good to go.

### Just-in-time compilation

This last one is less a shortcut and more a dangerous alpine scramble best
reserved for experts. The fastest way to execute code is by compiling it to
machine code, but you might not know what architecture your end user's machine
supports. What to do?

You can do the same thing that the HotSpot Java Virtual Machine (JVM),
Microsoft's Common Language Runtime (CLR), and most JavaScript interpreters do.
On the end user's machine, when the program is loaded -- either from source in
the case of JS, or platform-independent bytecode for the JVM and CLR -- you
compile it to native code for the architecture their computer supports.
Naturally enough, this is called **just-in-time compilation**. Most hackers just
say "JIT", pronounced like it rhymes with "fit".

The most sophisticated JITs insert profiling hooks into the generated code to
see which regions are most performance critical and what kind of data is flowing
through them. Then, over time, they will automatically recompile those <span
name="hot">hot spots</span> with more advanced optimizations.

<aside name="hot">

This is, of course, exactly where the HotSpot JVM gets its name.

</aside>

## 컴파일러와 인터프리터

Now that I've stuffed your head with a dictionary's worth of programming
language jargon, we can finally address a question that's plagued coders since
time immemorial: What's the difference between a compiler and an interpreter?

It turns out this is like asking the difference between a fruit and a vegetable.
That seems like a binary either-or choice, but actually "fruit" is a *botanical*
term and "vegetable" is *culinary*. One does not strictly imply the negation of
the other. There are fruits that aren't vegetables (apples) and vegetables that
aren't fruits (carrots), but also edible plants that are both fruits *and*
vegetables, like tomatoes.

<span name="veg"></span>

<img src="image/a-map-of-the-territory/plants.png" alt="A Venn diagram of edible plants" />

<aside name="veg">

Peanuts (which are not even nuts) and cereals like wheat are actually fruit, but
I got this drawing wrong. What can I say, I'm a software engineer, not a
botanist. I should probably erase the little peanut guy, but he's so cute that I
can't bear to.

Now *pine nuts*, on the other hand, are plant-based foods that are neither
fruits nor vegetables. At least as far as I can tell.

</aside>

So, back to languages:

* **컴파일링**은 소스 언어를 다른 -- 보통 더 낮은 수준의 -- 형태로 번역하는 *구현 기술*입니다. 바이트코드나 기계 코드를 생성할 때, 컴파일링하는 것입니다. 다른 고급 언어로 트랜스파일할 때도 컴파일링입니다.

* 언어 구현이 "**컴파일러**"라고 할 때, 소스 코드를 다른 형태로 번역하지만 실행하지 않는다는 의미입니다. 사용자는 결과 출력을 스스로 실행해야 합니다.

* 반대로, 구현이 "**인터프리터**"라고 할 때, 소스 코드를 받아 즉시 실행한다는 의미입니다. 프로그램을 "소스에서" 실행합니다.

사과와 오렌지처럼, 일부 구현은 분명히 컴파일러이고 *인터프리터가 아닙니다*. GCC와 Clang은 C 코드를 기계 코드로 컴파일합니다. 최종 사용자는 그 실행 파일을 직접 실행하며, 어떤 도구가 그것을 컴파일했는지조차 모를 수 있습니다. 그래서 그것들은 C의 *컴파일러*입니다.

Matz의 Ruby의 표준 구현의 오래된 버전에서, 사용자는 소스에서 Ruby를 실행했습니다. 구현은 그것을 파싱하고 구문 트리를 횡단하여 직접 실행했습니다. 내부나 사용자에게 보이는 형태로 다른 번역이 발생하지 않았습니다. 그래서 이것은 Ruby의 *인터프리터*였습니다.

하지만 CPython은 어떨까요? 그것을 사용하여 Python 프로그램을 실행할 때, 코드는 파싱되고 내부 바이트코드 형식으로 변환되며, VM 내부에서 실행됩니다. 사용자의 관점에서, 이것은 분명히 인터프리터입니다 -- 그들은 소스에서 프로그램을 실행합니다. 하지만 CPython의 비늘 같은 피부 아래를 보면, 확실히 컴파일링이 일어나고 있습니다.

답은 그것이 <span name="go">둘 다</span>라는 것입니다. CPython은 인터프리터 *이고*, 컴파일러를 *가집니다*. 실제로, 대부분의 스크립팅 언어가 이 방식으로 작동합니다, 보시다시피:

<aside name="go">

[Go 도구][go]는 훨씬 더 원예학적인 호기심입니다. `go build`를 실행하면, Go 소스 코드를 기계 코드로 컴파일하고 멈춥니다. `go run`을 입력하면, 그것을 하고, 생성된 실행 파일을 즉시 실행합니다.

그래서 `go`는 컴파일러 *입니다* (코드를 실행하지 않고 컴파일하는 도구로 사용할 수 있음), 인터프리터 *입니다* (소스에서 프로그램을 즉시 실행하도록 호출할 수 있음), 그리고 컴파일러를 *가집니다* (인터프리터로 사용할 때, 여전히 내부적으로 컴파일링함).

[go tool]: https://golang.org/cmd/go/

</aside>

<img src="image/a-map-of-the-territory/venn.png" alt="A Venn diagram of compilers and interpreters" />

그 중첩 영역이 우리의 두 번째 인터프리터가 사는 곳입니다, 왜냐하면 내부적으로 바이트코드로 컴파일하기 때문입니다. 그래서 이 책은 명목상 인터프리터에 관한 것이지만, 컴파일링도 다룰 것입니다.

## 우리의 여정

그것은 한 번에 모두 받아들이기 많은 것입니다. 걱정 마세요. 이 챕터는 모든 조각을 *이해*해야 하는 챕터가 아닙니다. 그냥 그것들이 있고 대략 어떻게 맞는지 알기를 바랍니다.

이 지도는 이 책에서 안내하는 경로 너머의 영토를 탐구할 때 여러분을 잘 섬길 것입니다. 저는 여러분이 스스로 나서서 그 산 전체를 방황하기를 갈망하게 하고 싶습니다.

하지만, 이제 우리의 여정이 시작될 때입니다. 부츠끈을 조이고, 배낭을 조이세요, 따라오세요. <span name="here">여기</span>부터, 여러분이 집중해야 할 것은 여러분 앞의 경로뿐입니다.

<aside name="here">

이제부터, 산 비유 전체를 완화할 것을 약속합니다.

</aside>

<div class="challenges">

## 도전 과제

1.  좋아하는 언어의 오픈 소스 구현을 선택하세요. 소스 코드를 다운로드하고 그것을 살펴보세요. 스캐너와 파서를 구현하는 코드를 찾아보세요. 그것들은 손으로 작성되었나요, 아니면 Lex와 Yacc 같은 도구로 생성되었나요? (`.l` 또는 `.y` 파일은 보통 후자를 암시합니다.)

1.  Just-in-time compilation은 동적으로 타입된 언어를 구현하는 가장 빠른 방법이지만, 모든 것이 그것을 사용하지 않습니다. JIT를 *하지 않는* 이유는 무엇일까요?

1.  C로 컴파일하는 대부분의 Lisp 구현은 Lisp 코드를 즉시 실행할 수 있게 하는 인터프리터도 포함합니다. 왜일까요?

</div>
