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
| Compiler| Interpreter |
| --- | --- |
| Translates program one statement at a time.　|　Scans the entire program and translates it as a whole into machine code. |
| Interpreters usually take less amount of time to analyze the source code. However, the overall execution time is comparatively slower than compilers.| Compilers usually take a large amount of time to analyze the source code. However, the overall execution time is comparatively faster than interpreters|
| No Object Code is generated, hence are memory efficient.|Generates Object Code which further requires linking, hence requires more memory. |
| Programming languages like JavaScript, Python, Ruby use interpreters. |Programming languages like C, C++, Java use compilers.|

## Universal Grammar 
Universal grammar (UG), is the theory of the genetic component of the language faculty, usually credited to Noam Chomsky. The basic postulate of UG is that there are innate constraints on what the grammar of a possible human language could be. When linguistic stimuli are received in the course of language acquisition, children then adopt specific syntactic rules that conform to UG. The advocates of this theory emphasize and partially rely on the poverty of the stimulus (POS) argument and the existence of some universal properties of natural human languages . However, the latter has not been firmly established, as some linguists have argued languages are so diverse that such universality is rare. It is a matter of empirical investigation to determine precisely what properties are universal and what linguistic capacities are innate.
## Semantic theory of truth
The semantic conception of truth, which is related in different ways to both the correspondence and deflationary conceptions, is due to work by Polish logician Alfred Tarski.
### Tarski's theory of truth
To formulate linguistic theories without semantic paradoxes such as the liar paradox, it is generally necessary to distinguish the language that one is talking about (the object language) from the language that one is using to do the talking (the metalanguage). In the following , quoted text is use of the object language, while unquoted text is use of the metalanguage; a quoted sentence (such as "P") is always the metalanguage's name for a sentence, such that this name is simply the sentence P rendered in the object language. In this way, the metalanguage can be used to talk about the object language; Tarski's theory of truth (Alfred Tarski 1935) demanded that the object language be contained in the metalanguage.

Tarski's material adequacy condition, also known as Convention T, holds that any viable theory of truth must entail, for every sentence "P", a sentence of the following form (known as "form (T)")

Tarski developed the theory to give an inductive definition of truth as follows. (See T-schema)

For a language L containing ¬ ("not"), ∧ ("and"), ∨ ("or"), ∀ ("for all"), and ∃ ("there exists"), Tarski's inductive definition of truth looks like this:

1. A primitive statement "A" is true if, and only if, A.
2. "¬A" is true if, and only if, "A" is not true.
3. "A∧B" is true if, and only if, "A" is true and "B" is true.
4. "A∨B" is true if, and only if, "A" is true or "B" is true or ("A" is true and "B" is true).
5. "∀x(Fx)" is true if, and only if, for all objects x; "Fx" is true.
6. "∃x(Fx)" is true if, and only if, there is an object x for which "Fx" is true.

These explain how the truth conditions of complex sentences (built up from connectives and quantifiers) can be reduced to the truth conditions of their constituents. The simplest constituents are atomic sentences. A contemporary semantic definition of truth would define truth for the atomic sentences as follows:

An atomic sentence F(x1,...,xn) is true (relative to an assignment of values to the variables x1, ..., xn)) if the corresponding values of variables bear the relation expressed by the predicate F.
Tarski himself defined truth for atomic sentences in a variant way that does not use any technical terms from semantics, such as the "expressed by" above. This is because he wanted to define these semantic terms in the context of truth. Therefore it would be circular to use one of them in the definition of truth itself. Tarski's semantic conception of truth plays an important role in modern logic and also in contemporary philosophy of language. It is a rather controversial point whether Tarski's semantic theory should be counted either as a correspondence theory or as a deflationary theory.

### Kripke's theory of truth
Kripke's theory of truth (Saul Kripke 1975) is based on partial logic (a logic of partially defined truth predicates instead of Tarski's logic of totally defined truth predicates) with the strong Kleene evaluation scheme.

## Backus normal form (BNF) 
A metasyntax notation for context-free grammars, often used to describe the syntax of languages used in computing, such as computer programming languages, document formats, instruction sets and communication protocols. They are applied wherever exact descriptions of languages are needed: for instance, in official language specifications, in manuals, and in textbooks on programming language theory.
![image](https://user-images.githubusercontent.com/79677946/173980213-760e75a5-5798-4c40-81b0-75c799d126c6.png)

References :
https://www.programiz.com/article/difference-compiler-interpreter
https://en.wikipedia.org/wiki/Interpreter_(computing)
https://www.techtarget.com/whatis/definition/compiler#:~:text=A%20compiler%20is%20a%20special,as%20Java%20or%20C%2B%2B.
https://en.wikipedia.org/wiki/Universal_grammar
https://www.wikiwand.com/en/Semantic_theory_of_truth#/google_vignette
https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form