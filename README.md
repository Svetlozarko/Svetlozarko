# Hi, I'm Svetlozar

Second-year Computer and Software Engineering student at the Technical University of Sofia.
I work on systems programming in Rust: I contribute to the Wild linker and build my own chess engine. Open to internships.

**Open source**

- [Wild](https://github.com/wild-linker/wild), a fast Linux linker: ongoing contributor ([see merged PRs](https://github.com/wild-linker/wild/pulls?q=is%3Apr+author%3ASvetlozarko+is%3Amerged)). What I work on:
  - **Stack-unwinding data** (`.eh_frame`, SFrame): removing unused and duplicate records (1,235 → 3 CIEs on Wild's own build, matching GNU ld and lld) and fixing link failures caused by discarded duplicate C++ functions
  - **x86-64 code rewriting**: fixing a crash in instruction relaxation on unusual input

**Projects**

- [RustyNNUE](https://github.com/Svetlozarko/RustyNNUE): chess engine in Rust with NNUE evaluation, its own neural-network trainer and multithreaded Lazy SMP search

Contact: [svetlozartrifonov60@gmail.com](mailto:svetlozartrifonov60@gmail.com)
