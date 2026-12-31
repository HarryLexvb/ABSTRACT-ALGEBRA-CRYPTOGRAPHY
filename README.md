# Algebra-Abstracta-Criptografia-Discretas-III

Coursework for the Abstract Algebra (Discrete Structures III) course: academic C++ programs written in 2021,
with their reports and slides. They cover strings, classical ciphers, number theory, random numbers,
primality tests and RSA. The code is kept as a record of the course and is not meant for real use.

## Repository map

```text
exercises/                 practice programs
  strings/                 textbook string exercises 18.7 to 18.27
  classical-ciphers/       scytale, rail fence, Caesar, brute force, affine
  number-theory/           modulo, Euclidean algorithm, modular inverse
  random-numbers/          random function and random generator classes
coursework/assignments/    graded course work (control-1)
research/                  research topics: code, report, slides and timings together
final-projects/rsa/        RSA final project and its earlier versions
docs/                      catalogue, build guide and content map
```

- [Catalogue](docs/catalog.md): what every folder contains.
- [Build guide](docs/building.md): dependencies, NTL and commands per operating system.
- [Content map](docs/content-map.md): where each file was before the reorganization.

The line between `exercises/` and `coursework/` follows the content: only the first assessment
(`control-1`) is identified as graded work. The three research topics have their own reports.

## Contents

| Project | What it contains | Build |
| --- | --- | --- |
| `exercises/strings/18.7-rot13-cipher` | ROT13 cipher | A |
| `exercises/strings/18.11-concatenate-first-and-last-name` | Join a first and last name | A |
| `exercises/strings/18.12-empty-original-exercise` | Empty submission | none |
| `exercises/strings/18.19-insert-asterisks-at-midpoint` | Insert characters in the middle of a string | A |
| `exercises/strings/18.21-tokenize-punctuation-separated-text` | Replace punctuation and split into tokens | A |
| `exercises/strings/18.22-reverse-string-with-iterators` | Print a line backwards with iterators | A |
| `exercises/strings/18.27-selection-sort-strings` | Selection sort of strings | A |
| `exercises/classical-ciphers/scytale` | Scytale transposition cipher | A |
| `exercises/classical-ciphers/rail-fence` | Rail fence cipher, single file | A |
| `exercises/classical-ciphers/rail-fence-improved` | Rail fence cipher split into a class | A |
| `exercises/classical-ciphers/caesar-cipher` | Caesar cipher | A |
| `exercises/classical-ciphers/caesar-brute-force` | Brute force of the Caesar cipher | A |
| `exercises/classical-ciphers/affine-cipher` | Affine cipher | A |
| `exercises/number-theory/modulo` | Modulo operation | A |
| `exercises/number-theory/euclidean-algorithm` | Greatest common divisor | A |
| `exercises/number-theory/modular-inverse` | Modular inverse | A |
| `exercises/random-numbers/random-function` | Small random number function | A |
| `exercises/random-numbers/random-generator-classes` | Large random numbers and primes (RC4, DES, Miller-Rabin) | B, Windows |
| `coursework/assignments/control-1` | Three independent programs: text blocks, string to integer, integer to string | C |
| `research/modular-exponentiation` | Exponentiation algorithms, report, slides, timings | D |
| `research/primality-and-random-numbers` | Random generators and primality tests, report, slides, tables | D, Windows |
| `research/gcd-and-bezout` | GCD algorithms and Bezout coefficients, report, slides, timings | D |
| `final-projects/rsa/final-version` | Block RSA with digital signature, formal report | B, Windows |
| `final-projects/rsa/earlier-versions/version-0` | First RSA version with small integers | A |
| `final-projects/rsa/earlier-versions/blocks-v3` | Block RSA with NTL | B, Windows |
| `final-projects/rsa/earlier-versions/blocks-digital-signature` | Block RSA with digital signature | B, Windows |

## RSA final project

The RSA final project (`final-projects/rsa/final-version/`) was a joint work by Cledy Becerra, Massiel Oviedo
and Harold Alejandro Villanueva Borda. That attribution covers the final version only, not the folders under
`earlier-versions/`.

On the covers of the other course documents, fellow students appear as "Integrante 2" and "Integrante 3".

## Dependencies

- A C++17 compiler. Tested with TDM-GCC 10.3 on Windows.
- [NTL](https://libntl.org/) 11.6.0 for build types B and D. See the [build guide](docs/building.md).
- `windows.h` and `psapi` for the projects marked Windows.
- CMake is optional. Only the folders that have a `CMakeLists.txt` support it.

## Building

Run each command in Git Bash from the project folder. `$NTL` is the NTL folder (see the build guide).

| Type | Command |
| --- | --- |
| A | `g++ -std=c++17 *.cpp -o program.exe` |
| B | `g++ -std=c++14 -I"$NTL/include" -Iinclude main.cpp src/*.cpp "$NTL/libntl.a" -lpsapi -o program.exe` |
| C | `g++ -std=c++17 ejercicio1.cpp -o ejercicio1.exe` (same for 2 and 3) |
| D | `g++ -std=c++14 -I"$NTL/include" main.cpp "$NTL/libntl.a" -lpsapi -o program.exe` |

**Compiled and linked** on Windows: every program except `exercises/strings/18.12-empty-original-exercise`.
**Executed:** none of the programs as published. Only the `remove_sign` routine of the two signature
exercises was run, from a temporary test harness, to check that the synthetic samples verify.

## Independent programs and shared code

Every folder is an independent program: no file includes another from a different folder. Several NTL
projects carry their own copy of `cryptomath` and `random` (some copies are identical, others changed
between versions). The copies are kept so that each version builds as it was written.

## Sample data and third-party text

- The signature samples in `final-projects/rsa/final-version` and
  `final-projects/rsa/earlier-versions/blocks-digital-signature` are synthetic. They
  replace earlier samples, were generated for this publication, and their senders' private keys were not kept.
  The numbers next to the name in the `firma` string are placeholders.
- The long sample message used by the RSA programs and printed in the report is an excerpt from the Wikipedia
  article [RSA (cryptosystem)](https://en.wikipedia.org/wiki/RSA_(cryptosystem)), licensed under
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
  The text matches revision
  [1027606895](https://en.wikipedia.org/w/index.php?oldid=1027606895) (8 June 2021), the last one before it
  was added to this project on 6 July 2021, except for one character (comparing letters and digits only).
- The comments in `exercises/strings/` quote short exercise statements from a C++ textbook.

## Known limitations

- `exercises/strings/18.12-empty-original-exercise/main.cpp` is empty, as in the original work, so it does not link.
- The two new signature samples (1234 and 1851 digits) are commented out, as the originals were. Their receiver
  is the key the program currently builds and the sender public key is written with them. They are
  alternatives to the active code, so comment out any conflicting declarations before enabling them.
- The RSA sample keys are written in the source code. Never use these programs to protect real information.
- Linux and macOS builds have not been tested.
- Reports, slides and source comments are in their original language. Screenshots inside the reports show the
  folder names used in 2021.

## Authorship and license

Coursework by Harold Alejandro Villanueva Borda ([HarryLexvb](https://github.com/HarryLexvb)). Some PDF
documents carry their own list of authors on the cover. No license is declared.
