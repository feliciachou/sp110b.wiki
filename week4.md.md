# C0
The programming language C0 is a carefully crafted subset of the C aimed at teaching introductory algorithms and imperative programming. It is restricted enough to permit a straightforward safe implementation in which attempts to access an array element out of bounds array can be reliably detected. This eliminates a class of insidious bugs that are difficult to diagnose or detect through testing, as numerous security problems with commercial software attest.

As a consequence the language soundly supports a conservative garbage collector to reclaim memory, rather than relying on
error-prone explicit memory management. It is intended that all operations are completed defined, although even correct programs may abort when they run out of memory. The combination of these features allow us to soundly reason about contracts and loop invariants, which constitute a new language layer. More about the differences and the transition to C in a separate document; in this document we introduce the language itself. We assume the reader has some familiarity with programming, but not necessarily with C.

## Grammar
### Lexical tokens
We have the following classes of tokens: identifiers, numerical constants, string literals, character literals, separators, operators, and reserved keywords. In addition there is whitespace, which is a regular space, horizontal and vertical tab, newline, formfeed and comments. Whitespace separates
tokens, but is otherwise ignored. Other control (non-printing) characters in input constitute an error.
Comments may be on a single line, starting with // and ending with newline, or delimited, starting with /* and ending with */. Delimited comments must be properly nested. When annotations are parsed and checked, the first character of a comment must not be @, which would start an annotation.
Compiler directives are always on a single line and have the form #use followed by whitespace and then either a library literal <liblit> or a strin literal <strlit>. Other top-level directives starting with # are ignored, but may produce a warning.
We present the token classes as regular expressions. [Square brackets] surround enumerations of single characters or character ranges like a-z, <angle brackets> surround nonterminals in the grammar.

```
<id> ::= [A-Za-z_][A-Za-z0-9_]*
<num> ::= <decnum> | <hexnum>
<decnum> ::= 0 | [1-9][0-9]*
<hexnum> ::= 0[xX][0-9a-fA-F]+
<strlit> ::= "<schar>*"
<chrlit> ::= ’<cchar>’
<liblit> ::= <<lchar>*>
<schar> ::= <nchar> | <esc>
<cchar> ::= <nchar> | <esc> | " | \0
<nchar> ::= (normal printing character except ")
<lchar> ::= (normal printing character except >)
<esc> ::= \n | \t | \v | \b | \r | \f | \a
| \\ | \’ | \"
<sep> ::= ( | ) | [ | ] | { | } | , | ;
<unop> ::= ! | ~ | - | *
<binop> ::= . | -> | * | / | % | + | - | << | >>
| < | <= | >= | > | == | !=
| & | ^ | | | && | || | ? | :
<asnop> ::= = | += | -= | *= | /= | %= | <<= | >>=
| &= | ^= | |=
<postop> ::= -- | ++
```

References : 
https://c0.cs.cmu.edu/docs/c0-reference.pdf