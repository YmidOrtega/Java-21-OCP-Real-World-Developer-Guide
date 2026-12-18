# Java 21 OCP Real-World Developer Guide

**Study notes for the Oracle Certified Professional: Java SE 21 Developer exam (1Z0-830), written while
preparing for it.** Every chapter explains the topics with runnable examples, then closes with a summary,
the points the exam leans on, review questions and their worked answers. The notes are written in Spanish.

> Built on *OCP Oracle Certified Professional Java SE 21 Developer Study Guide* by Jeanne Boyarsky and Scott
> Selikoff (Sybex, Wiley), and following its chapters. A personal summary, not a substitute for the book.

## Where it stands

Chapters 1 to 13 are written, with 313 review questions answered. Chapter 14 is next.

| # | Chapter | Main topics | |
|---|---|---|---|
| — | Introduction | The exam, study strategy, objective map, initial assessment | done |
| 1 | Building blocks | Class structure, packages and imports, data types, variables and scope | done |
| 2 | Operators | Unary, binary, assignment and comparison operators, the ternary | done |
| 3 | Making decisions | `if`, `switch` and pattern matching, loops, flow control | done |
| 4 | Core APIs | `String`, `StringBuilder`, arrays, `Math`, dates and times | done |
| 5 | Methods | Method design, access modifiers, `static`, varargs, overloading | done |
| 6 | Class design | Inheritance, constructors, initialization, abstract classes, immutability | done |
| 7 | Beyond classes | Interfaces, enums, sealed classes, records, nested classes, polymorphism | done |
| 8 | Lambdas and functional interfaces | Lambdas, method references, built-in functional interfaces | done |
| 9 | Collections and generics | `List`, `Set`, `Queue`, `Map`, sorting, sequenced collections, generics | done |
| 10 | Streams | `Optional`, the Stream API, primitive streams, advanced pipelines | done |
| 11 | Exceptions and localization | Exception handling, resources, formatting values, internationalization | done |
| 12 | Modules | Modular programs, module declarations, services, migration | done |
| 13 | Concurrency | Threads, the Concurrency API, thread-safe code, parallel streams | done |
| 14 | I/O | Files and directories, I/O streams, NIO.2, serialization | pending |

## Read it

The notes are Markdown with [Obsidian](https://obsidian.md/) links (`[[...]]`). Open `src/` as a vault and
start from `Indice/`, one note per chapter linking to its sections. On GitHub they read fine, but the
internal links are not clickable.

To study with them: run the snippets in a JDK 21 project, answer the review questions before opening the
answers, and go over the summary and exam points last.

## Layout

```
src/
├── Indice/        One note per chapter, linking to its sections
└── Contenido/     The notes, one folder per chapter, with their images
```

## Notice

A personal, non-commercial study project, not affiliated with or endorsed by Oracle, Sybex/Wiley or the
book's authors. The book's content belongs to its authors and publisher. Oracle and Java are registered
trademarks of Oracle and/or its affiliates. For the exam's current format, price and objectives, see
[Oracle University](https://education.oracle.com/).

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/seal-dark.svg" />
  <img src="docs/img/seal-light.svg" alt="Seal: Java 21 OCP Guide, handbuilt by Ymid, exam 1Z0-830, study notes in Spanish, Obsidian, since 2026. Serial: review questions per chapter, 1 to 13, adding up to 313" width="880" />
</picture>

<sub>The serial is the number of review questions in each chapter, 1 to 13, counted from each
`Preguntas de repaso.md`.
Each tick of the ring is a question, with a long one opening each chapter. By [Ymid Ortega](https://github.com/YmidOrtega).</sub>
