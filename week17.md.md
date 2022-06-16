# XV6
xv6 is a modern reimplementation of Unix sixth edition in ANSI C for multiprocessor x86 systems. It is used for teaching purposes in MIT's Operating Systems Engineering (6.828) course.
## History and Back ground
For many years, MIT had no operating systems course. In the fall of 2002, one was created to teach operating systems engineering. In the course lectures, the class worked through [Sixth Edition Unix (aka V6)](https://pdos.csail.mit.edu/6.828/2012/xv6.html#v6) using John Lions's famous commentary. In the lab assignments, students wrote most of an exokernel operating system, eventually named Jos, for the Intel x86. Exposing students to multiple systems–V6 and Jos–helped develop a sense of the spectrum of operating system designs.

V6 presented pedagogic challenges from the start. Students doubted the relevance of an obsolete 30-year-old operating system written in an obsolete programming language (pre-K&R C) running on obsolete hardware (the PDP-11). Students also struggled to learn the low-level details of two different architectures (the PDP-11 and the Intel x86) at the same time. By the summer of 2006, we had decided to replace V6 with a new operating system, xv6, modeled on V6 but written in ANSI C and running on multiprocessor Intel x86 machines. Xv6's use of the x86 makes it more relevant to students' experience than V6 was and unifies the course around a single architecture. Adding multiprocessor support requires handling concurrency head on with locks and threads (instead of using special-case solutions for uniprocessors such as enabling/disabling interrupts) and helps relevance. Finally, writing a new system allowed us to write cleaner versions of the rougher parts of V6, like the scheduler and file system. 6.828 substituted xv6 for V6 in the fall of 2006.
## Purpose 
xv6 is simple enough to be covered in a semester, but still contains important concepts and organization of Unix. Since the PDP-11 machines were not widely used, and the original operating system was written in outdated pre-ANSI C, the course did not learn the original V6 code, but used xv6.
## self-documenting
A feature of the xv6 Makefile is the ability to generate a PDF of the entire source listing in a readable format. The entire printout is only 99 pages, including cross-references . This is reminiscent of the original V6 source code, which was published in a similar form in the book "Lions' Commentary on UNIX 6th Edition, with Source Code".


Refereces: 
https://zh.wikipedia.org/zh-tw/Xv6
https://pdos.csail.mit.edu/6.828/2012/xv6.html