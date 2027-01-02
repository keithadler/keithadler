![Keith Adler — Lean 4, formal verification, systems and synthesizers](./banner.svg)

**Who checks the proof checker?** I build independent implementations of Lean’s kernel so I can ask a second program to check the same proof. After 35 years building production systems, I’m especially interested in what happens when two implementations disagree.

[LinkedIn](https://www.linkedin.com/in/keithadler1) · [X](https://x.com/keithadler) · [Free Mac apps](https://keithadler.github.io) · San Francisco

## Start here

| Project | What you can do |
| --- | --- |
| **[Tenet](https://github.com/keithadler/tenet)** | Recheck a Lean 4 export from scratch on .NET. Compare it with independent kernels in [Haskell](https://github.com/keithadler/tenet-hs) and [Java](https://github.com/keithadler/tenet-jvm). |
| **[Lean Studio](https://github.com/keithadler/leanstudio)** | Write Lean on macOS, Windows or Linux and get a second check from Tenet inside the editor. |
| **[LeanViz](https://github.com/keithadler/leanviz)** | Pick a theorem in Mathlib and trace its dependencies down to the axioms. |
| **[Heartgrid](https://github.com/keithadler/heartgrid)** | Play a puzzle game where Lean proves the shortest solution length for every room. |

## Security and compliance

**How do you know a system follows your policy?** One way I approach security and compliance is to turn written rules into checks that run every time software changes.

My tool [frostagent](https://github.com/keithadler/frostagent) compares what an AI agent’s tools can do with what its policy allows. It flags capabilities the policy doesn’t explicitly permit. It can also fail a build if a tool’s description or schema changes after review.

## What a second check can catch

A single malformed row number could keep a spreadsheet reader busy for days. My [spreadsheet verification work](https://github.com/keithadler/xlsx-lean) led to a fix in Excelize. In [certificate validation](https://github.com/keithadler/lean-x509), I compared 12 libraries on 28 certificates with one flaw each. Go updated its X.509 implementation after my report.

<details>
<summary><strong>More findings and contributions</strong> · protocols, libraries and mathematics</summary>

- **CMS signatures**: OpenSSL, LibreSSL and .NET accept a signed message whose content type was changed after signing, with no key. Reported to all three ([lean-pkcs7cms](https://github.com/keithadler/lean-pkcs7cms)).
- **three.js**: a bundled example library evaluated scripts sent from a third-party relay; the maintainers removed it the day after my report.
- **HTTP request smuggling material** in Python's h11: diverges from a proved RFC 9112 reference on 5 of 21 vectors ([lean-http1](https://github.com/keithadler/lean-http1)).
- **Spreadsheet libraries**: three crashes in calamine, a non-terminating input and silent sheet loss in openpyxl ([xlsx-lean](https://github.com/keithadler/xlsx-lean)).
- **A published paper's theorem**: extending Linus Mixson's formal repair of Theorem 80 in arXiv:2608.25512, made its contracts non-vacuous with a real operation, showed by counterexample that renaming equivariance alone isn't enough, and extended it to codes that carry child names (five PRs, under review; [cordis-formalization](https://github.com/keithadler/cordis-formalization)).
- **Mathlib**: seven pull requests merged, mostly lemmas whose statements didn't match their names.
- **SAT solver claims**: certified all 20 answers of a new solver's run on fresh instances, with checked UNSAT proofs ([sat-shortcut-challenge](https://github.com/keithadler/sat-shortcut-challenge)).

</details>

## On the workbench

- **[Tenet ZFC](https://github.com/keithadler/tenet-zfc)** translates Lean proofs into Metamath so three independent verifiers can check the result.
- **[Tenet SAT](https://github.com/keithadler/tenet-sat)** checks SAT proofs in parallel. [Circuit Lean](https://github.com/keithadler/circuit-lean) uses SAT proofs to establish minimal circuit sizes for all 222 classes of four-input Boolean functions.
- **[RH Trim](https://github.com/keithadler/rh-trim)** maps and shrinks a claimed Lean proof of the Riemann Hypothesis. Kernel acceptance checks the formal statement under its assumptions. Whether that statement captures the intended mathematics is a separate question.

<details>
<summary><strong>More Lean projects</strong> · compilers, games and file formats</summary>

[Call Lean from C#](https://github.com/keithadler/lean-to-dot-net) · [Lint Lean declarations](https://github.com/keithadler/lean-linter) ·
[square-game-lean](https://github.com/keithadler/square-game-lean) (the square achievement game, every open board size from 6 to 14) ·
[xlsx-lean](https://github.com/keithadler/xlsx-lean) ·
[lean-http1](https://github.com/keithadler/lean-http1) ·
[lean-x509](https://github.com/keithadler/lean-x509) ·
[lean-pkcs7cms](https://github.com/keithadler/lean-pkcs7cms) ·
[lean-aes](https://github.com/keithadler/lean-aes) ·
[lean-restic](https://github.com/keithadler/lean-restic)

</details>

## After hours

I also build synthesizers and write software for old machines, from the [Roland MT-32](https://github.com/keithadler/Nuked-MT32) to a [Forth OS for the Apple //e](https://github.com/keithadler/2eforthos).

<details>
<summary><strong>Explore the instruments and machines</strong></summary>

[Nuked-MT32](https://github.com/keithadler/Nuked-MT32) (Roland MT-32 from the silicon up) ·
[opendx7](https://github.com/keithadler/opendx7) ·
[pdsynth](https://github.com/keithadler/pdsynth) ·
[helm](https://github.com/keithadler/helm) ·
[zedsynth](https://github.com/keithadler/zedsynth) ·
[2eforthos](https://github.com/keithadler/2eforthos) (a Forth OS for the Apple //e) ·
[n64forthos](https://github.com/keithadler/n64forthos) ·
[cyloid](https://github.com/keithadler/cyloid) (Atari 2600) ·
[lazarus-ap](https://github.com/keithadler/lazarus-ap) (the Space Shuttle's flight computer)

</details>

<sub>Profile text and banner © 2026 Keith Adler, [CC BY 4.0](LICENSE). Each linked project has its own license.</sub>
