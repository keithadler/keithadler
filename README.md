### Keith Adler

I build independent checkers for Lean 4 proofs, so a proof doesn't have to be trusted on one program's word. Also synths, emulators and operating systems for old machines. San Francisco.

#### Checking proofs

- **[Tenet](https://github.com/keithadler/tenet)**: An independent Lean 4 kernel on .NET. Re-checks Lean exports from scratch; runs on the Lean Kernel Arena.
- **[tenet-hs](https://github.com/keithadler/tenet-hs)** · **[tenet-jvm](https://github.com/keithadler/tenet-jvm)**: The same job in Haskell and Java, written separately. A bug has to fool three codebases, not one.
- **[rh-trim](https://github.com/keithadler/rh-trim)**: The claimed Lean proof of the Riemann Hypothesis, checked whole by Tenet, tenet-jvm and nanoda. All three accepted it.
- **[tenet-sat](https://github.com/keithadler/tenet-sat)**: A parallel LRAT checker for SAT proofs: 4 to 19x faster than lrat-trim on SAT Competition proofs.
- **[tenet-zfc](https://github.com/keithadler/tenet-zfc)**: Lean 4 proofs translated mechanically into ZFC set theory (Metamath set.mm) and checked by three independent verifiers. The translator is untrusted; the checkers decide.

#### Working in Lean

- **[Lean Studio](https://github.com/keithadler/leanstudio)**: A desktop IDE for Lean 4 on macOS, Windows and Linux. Every proof re-checked by Tenet.
- **[LeanViz](https://github.com/keithadler/leanviz)**: Browse Mathlib by declaration: what each one uses, what uses it, and the axioms it rests on.
- **[lean-to-dot-net](https://github.com/keithadler/lean-to-dot-net)**: Prove a function in Lean, call it from C#.
- **[lean-linter](https://github.com/keithadler/lean-linter)**: Finds what the type checker can't: names that say the opposite of the statement, wrong docstrings, dead code.

#### Proved in Lean

[circuit-lean](https://github.com/keithadler/circuit-lean) (provably minimal Boolean circuits: all 222 four-input classes, matching Knuth's TAOCP table) ·
[square-game-lean](https://github.com/keithadler/square-game-lean) (the square achievement game, every open board size from 6 to 14) ·
[xlsx-lean](https://github.com/keithadler/xlsx-lean) ·
[lean-http1](https://github.com/keithadler/lean-http1) ·
[lean-x509](https://github.com/keithadler/lean-x509) ·
[lean-pkcs7cms](https://github.com/keithadler/lean-pkcs7cms) ·
[lean-aes](https://github.com/keithadler/lean-aes) ·
[lean-restic](https://github.com/keithadler/lean-restic)

#### Found by verification

- **CVE-2026-107212** (rated High): a malformed row number made excelize, the Go XLSX library, loop for days. Fix merged ([xlsx-lean](https://github.com/keithadler/xlsx-lean)).
- **X.509**: 28 certificates, each with one flaw, through 12 libraries; OpenSSL accepted 11, Java 13, the proved checker none. Go fixed `crypto/x509` after my report ([lean-x509](https://github.com/keithadler/lean-x509)).
- **CMS signatures**: OpenSSL, LibreSSL and .NET accept a signed message whose content type was changed after signing, with no key. Reported to all three ([lean-pkcs7cms](https://github.com/keithadler/lean-pkcs7cms)).
- **three.js**: a bundled example library evaluated scripts sent from a third-party relay; the maintainers removed it the day after my report.
- **HTTP request smuggling material** in Python's h11: diverges from a proved RFC 9112 reference on 5 of 21 vectors ([lean-http1](https://github.com/keithadler/lean-http1)).
- **Spreadsheet libraries**: three crashes in calamine, a non-terminating input and silent sheet loss in openpyxl ([xlsx-lean](https://github.com/keithadler/xlsx-lean)).
- **A published paper's theorem**: extending Linus Mixson's formal repair of Theorem 80 in arXiv:2608.25512, made its contracts non-vacuous with a real operation, showed by counterexample that renaming equivariance alone isn't enough, and extended it to codes that carry child names (five PRs, under review; [cordis-formalization](https://github.com/keithadler/cordis-formalization)).
- **Mathlib**: seven pull requests merged, mostly lemmas whose statements didn't match their names.
- **SAT solver claims**: certified all 20 answers of a new solver's run on fresh instances, with checked UNSAT proofs ([sat-shortcut-challenge](https://github.com/keithadler/sat-shortcut-challenge)).

#### Instruments and old machines

[Nuked-MT32](https://github.com/keithadler/Nuked-MT32) (Roland MT-32 from the silicon up) ·
[opendx7](https://github.com/keithadler/opendx7) ·
[pdsynth](https://github.com/keithadler/pdsynth) ·
[helm](https://github.com/keithadler/helm) ·
[zedsynth](https://github.com/keithadler/zedsynth) ·
[2eforthos](https://github.com/keithadler/2eforthos) (a Forth OS for the Apple //e) ·
[n64forthos](https://github.com/keithadler/n64forthos) ·
[cyloid](https://github.com/keithadler/cyloid) (Atari 2600) ·
[lazarus-ap](https://github.com/keithadler/lazarus-ap) (the Space Shuttle's flight computer)

Free Mac apps that each do one thing: **[keithadler.github.io](https://keithadler.github.io)**

[LinkedIn](https://www.linkedin.com/in/keithadler1) · [X @keithadler](https://x.com/keithadler)
