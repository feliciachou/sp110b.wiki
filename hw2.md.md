``` c

// You need to add "DO" in front of "enum" , compiler "p" add "do"
else if (tk == Do){  
    next();
    a = e + 1;
    stmt();
    if (tk == While) next(); else { printf("%d: open while expected\n", line); exit(-1); }
    if (tk == '(') next(); else { printf("%d: open paren expected\n", line); exit(-1); }
    expr(Assign);
    if (tk == ')') next(); else { printf("%d: close paren expected\n", line); exit(-1); }
    if (tk == ';') next(); else { printf("%d: close ; expected\n", line); exit(-1); }
    *++e = BNZ; *++e = (int)a; // BNZ stands for jumping when it is not 0, here is jumping into the loop
  }
```

Source code : 
https://github.com/ccccourse/sp110b/issues/10#issuecomment-1069184569