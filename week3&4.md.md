## interpreter 
An interpreter is a computer program that directly executes instructions written in a programming or scripting language, without requiring them previously to have been compiled into a machine language program. An interpreter generally uses one of the following strategies for program execution:
* Parse the source code and perform its behavior directly;
* Translate source code into some efficient intermediate representation or object code and immediately execute that;
* Explicitly execute stored precompiled bytecode made by a compiler and matched with the interpreter Virtual Machine.

## compiler 
A compiler is a special program that translates a programming language's into machine code, bytecode or another programming language.
Regardless of the source language or the type of output, a compiler must ensure that the logic of the output code always matches that of the input code and that nothing is lost when converting the code. A compiler is, in the strictest sense, a translator and must ensure that the output is correct and preserves all the original logic.

### How does a compiler work?
Compilers vary in the methods they use for analyzing and converting source code to output code. Despite their differences, they typically carry out the following steps:

* Lexical analysis. The compiler splits the source code into lexemes, which are individual code fragments that represent specific patterns in the code. The lexemes are then tokenized in preparation for syntax and semantic analyses.
* Syntax analysis. The compiler verifies that the code's syntax is correct, based on the rules for the source language. This process is also referred to as parsing. During this step, the compiler typically creates abstract syntax trees that represent the logical structures of specific code elements.
* Semantic analysis. The compiler verifies the validity of the code's logic. This step goes beyond syntax analysis by validating the code's accuracy. For example, the semantic analysis might check whether variables have been assigned the right types or have been properly declared.
* IR code generation. After the code passes through all three analysis phases, the compiler generates an intermediate representation (IR) of the source code. The IR code makes it easier to translate the source code into a different format. However, it must accurately represent the source code in every respect, without omitting any functionality.
* Optimization. The compiler optimizes the IR code in preparation for the final code generation. The type and extent of optimization depends on the compiler. Some compilers let users configure the degree of optimization.
* Output code generation. The compiler generates the final output code, using the optimized IR code.
typical compiler steps

## Compiler vs Interpreter 
| Compiler| INterpreter |
| --- | --- |
| Translates program one statement at a time.　|　Scans the entire program and translates it as a whole into machine code. |
|　Interpreters usually take less amount of time to analyze the source code. 
However, the overall execution time is comparatively slower than compilers.｜　Compilers usually take a large amount of time to analyze the source code. However, the overall execution time is comparatively faster than interpreters.｜
｜　No Object Code is generated, hence are memory efficient.｜　Generates Object Code which further requires linking, hence requires more memory.｜
｜　Programming languages like JavaScript, Python, Ruby use interpreters. |Programming languages like C, C++, Java use compilers. |


