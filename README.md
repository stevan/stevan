Engineering leader and language designer. Twelve years at Booking.com as 
Principal Developer and team lead, creator of Moose, and lately designing 
small languages and compilers.

### Language & runtime work
- [Moose](https://github.com/moose/Moose) – the object system used across much of
  the Perl ecosystem (more than 3,000 CPAN distributions depend on it)
- p5-MOP ([original](https://github.com/stevan/p5-mop-original),
  [redux](https://github.com/stevan/p5-mop-redux)) – a metaobject protocol for
  Perl 5, which led through Corinna ([Cor](https://github.com/stevan/Cor), an early
  transpiler) to Perl's core [`class` feature](https://perldoc.perl.org/perlclass)

### Interpreters & compilers
- [ts-slight](https://github.com/stevan/ts-slight) – a small Lisp interpreter in
  TypeScript, written mostly by hand: control state is data the scheduler owns,
  so processes, suspension and faults are ordinary operations
- [a64-slight](https://github.com/stevan/a64-slight) – the language begun in
  ts-slight, as a native compiler: a Lisp on an actor runtime, compiled to AArch64
  and x86-64, written by an AI agent to my design
- [curly](https://github.com/stevan/curly) – a subset of Perl 5.42 compiled through
  C to native code, with perl as the oracle for its tests, written by an AI agent
  the same way

### How I build with AI
- [esoteric-language-workbench](https://github.com/stevan/esoteric-language-workbench) –
  my process for building languages with an AI agent, which built a64-slight and
  curly: golden tests from independent models, a decision log and a referee
  implementation, green at every step

[LinkedIn](https://www.linkedin.com/in/stevanlittle/) · [MetaCPAN](https://metacpan.org/author/STEVAN)
