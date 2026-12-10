# Hi, I'm Svetlozar

Second-year Computer and Software Engineering student at the Technical University of Sofia.
I work on systems programming in Rust: I contribute to the Wild linker and build my own chess engine. Open to internships.

**Open source**

- [Wild](https://github.com/wild-linker/wild), a fast Linux linker: ongoing contributor ([all merged PRs](https://github.com/wild-linker/wild/pulls?q=is%3Apr+author%3ASvetlozarko+is%3Amerged)). Highlights:
  - [#3133](https://github.com/wild-linker/wild/pull/3133): drop `.eh_frame` CIEs left unused after garbage collection
  - [#3155](https://github.com/wild-linker/wild/pull/3155): write identical CIEs only once (1,113 → 3 on Wild's own build, matching GNU ld and lld)
  - [#3162](https://github.com/wild-linker/wild/pull/3162): accept Wild's own `-r` output for C++ code with duplicate inline functions
- [Reckless](https://github.com/codedeliveryservice/Reckless) chess engine: [#1145](https://github.com/codedeliveryservice/Reckless/pull/1145), a `Syzygy50MoveRule` UCI option (open)

**Projects**

- [RustyNNUE](https://github.com/Svetlozarko/RustyNNUE): chess engine in Rust with NNUE evaluation, its own neural-network trainer and multithreaded Lazy SMP search

Contact: [svetlozartrifonov60@gmail.com](mailto:svetlozartrifonov60@gmail.com)
