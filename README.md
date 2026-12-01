# How to Master Functional Programming: The Complete 2027 Roadmap (Haskell, OCaml, Elixir, FP in JavaScript and Python)

> Learn functional programming from pure functions to monads, type-driven design and effect systems: a staged roadmap across Haskell, OCaml, Elixir, F#, and FP in JavaScript, TypeScript and Python, with exercises and free, legal books.

**Last reviewed: December 2026**

Functional programming (FP) changes how you think about code: fewer bugs from shared mutable state, programs built from small composable pieces, and types that rule out whole classes of errors. You do not need a maths degree to learn it. This roadmap shows you how to learn functional programming step by step, which language to pick, the best free books and courses, and the exercises that make the ideas stick, whether you want to master Haskell, write OCaml or Elixir professionally, or bring FP habits into JavaScript, TypeScript and Python.

Paid resources are marked **(paid)**. Free books listed are hosted by their authors or publishers or under open licenses.

---

## Table of contents

- [Why learn functional programming?](#why-learn-functional-programming)
- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [Which functional language should you learn?](#which-functional-language-should-you-learn)
- [Stage 1: FP habits in a language you already know](#stage-1-fp-habits-in-a-language-you-already-know)
- [Stage 2: Core concepts](#stage-2-core-concepts)
- [Stage 3: Your first real functional language](#stage-3-your-first-real-functional-language)
- [Stage 4: Types as design](#stage-4-types-as-design)
- [Stage 5: Functors, applicatives, monads (without the fear)](#stage-5-functors-applicatives-monads-without-the-fear)
- [Stage 6: Effects, concurrency and real systems](#stage-6-effects-concurrency-and-real-systems)
- [Stage 7: Mastery and theory](#stage-7-mastery-and-theory)
- [Language tracks](#language-tracks)
  - [Haskell](#haskell-track)
  - [OCaml](#ocaml-track)
  - [Elixir and Erlang](#elixir-and-erlang-track)
  - [F#](#f-track)
  - [Functional JavaScript and TypeScript](#functional-javascript-and-typescript-track)
  - [Functional Python](#functional-python-track)
  - [Clojure, Scala, Gleam, Elm, Racket](#other-languages-worth-knowing)
- [Concept glossary in plain words](#concept-glossary-in-plain-words)
- [Exercises and projects](#exercises-and-projects)
- [Free books](#free-books)
- [Common mistakes](#common-mistakes)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## Why learn functional programming?

- **Fewer bugs:** pure functions are easy to test and reason about; immutable data removes a whole class of race conditions and "who changed this?" bugs.
- **Better design:** making illegal states unrepresentable with types catches errors at compile time.
- **Concurrency:** immutable data and message passing (Erlang/Elixir) make concurrent systems much safer.
- **Transferable:** React, Redux, Rust, Swift, Kotlin, Java streams, C# LINQ, SQL and data pipelines all borrow FP ideas.
- **Real industry use:** Haskell (Standard Chartered, Mercury, Meta's Sigma spam-fighting system), OCaml (Jane Street, Tezos, parts of Docker for Mac), Elixir/Erlang (WhatsApp, Discord, telecom), F# (finance), Clojure (Nubank), Scala (data engineering).

---

## The roadmap at a glance

| Stage | Focus | Time estimate | You can... |
|---|---|---|---|
| 1 | FP style in JS/TS/Python | 2-3 weeks | Write code with pure functions, `map`/`filter`/`reduce`, no mutation |
| 2 | Core concepts: purity, immutability, higher-order functions, recursion, closures | 2-3 weeks | Explain referential transparency and refactor imperative code |
| 3 | A real FP language (Haskell, OCaml or Elixir) | 6-10 weeks | Build a small CLI or web service in it |
| 4 | Algebraic data types, pattern matching, type-driven design | 3-4 weeks | Model a domain so invalid states cannot compile |
| 5 | Functor, Applicative, Monad, Traversable, error handling | 4-6 weeks | Use `Maybe`/`Result`/`Either`, parse input with a parser combinator |
| 6 | Effects, state, concurrency, testing, real apps | 6-10 weeks | Ship a production-quality app with property-based tests |
| 7 | Advanced types, category theory basics, compilers, effect systems | ongoing | Read FP papers and design libraries |

Realistic: **6-9 months** to be comfortable in one FP language at 6-8 hours a week; mastery is a multi-year path.

---

## Which functional language should you learn?

| Language | Paradigm | Typing | Best for | Learning curve | Job market |
|---|---|---|---|---|---|
| **Haskell** | Pure, lazy | Static, very expressive | Learning FP deeply, compilers, fintech | Steep | Small but well-paid |
| **OCaml** | Functional-first, strict | Static, inferred | Compilers, tooling, trading, practical typed FP | Moderate | Small (Jane Street is the largest user) |
| **Elixir** | Functional, dynamic, actor model on the BEAM | Dynamic, with a growing gradual type system | Web backends, real-time, fault-tolerant systems | Gentle | Growing |
| **F#** | Functional-first on .NET | Static, inferred | .NET shops, domain modelling | Moderate | Niche |
| **Clojure** | Lisp on the JVM | Dynamic | Data-oriented apps | Moderate | Niche |
| **Scala** | FP + OOP on the JVM | Static | Data engineering (Spark), backends | Steep | Moderate |
| **Gleam** | Functional on the BEAM | Static | Type-safe BEAM services | Gentle | Very small |
| **TypeScript / JS** | Multi-paradigm | Static (TS) | Bringing FP into everyday web work | Low | Huge |
| **Python** | Multi-paradigm | Dynamic + hints | Data work with FP habits | Low | Huge |

### Best pick

- **To truly learn FP:** **Haskell**. It forces purity, so you cannot fall back on old habits.
- **For a practical typed FP language you can ship:** **OCaml** (or F# on .NET).
- **For a job building web backends:** **Elixir** with Phoenix.
- **No time for a new language:** do Stage 1 and 2 in TypeScript or Python, then pick one of the above when you are curious.

A good combination is Haskell for learning plus Elixir or OCaml for building.

---

## Stage 1: FP habits in a language you already know

**Time: 2-3 weeks.**

Practise these rules in JavaScript, TypeScript or Python:

1. Functions return values; they do not change their inputs.
2. Use `map`, `filter`, `reduce` (or comprehensions) instead of index loops.
3. Do not reassign variables (`const` in JS; avoid rebinding in Python).
4. Push side effects (I/O, time, randomness, logging) to the edges of the program. Keep a "functional core, imperative shell."
5. Prefer small functions you can compose.

```ts
// Imperative
const result = [];
for (const u of users) {
  if (u.active) result.push(u.email.toLowerCase());
}

// Functional
const emails = users
  .filter(u => u.active)
  .map(u => u.email.toLowerCase());
```

```python
from functools import reduce

def total_price(items):
    return sum(i["price"] * i["qty"] for i in items)

def compose(*fns):
    return reduce(lambda f, g: lambda x: g(f(x)), fns, lambda x: x)

slugify = compose(str.strip, str.lower, lambda s: s.replace(" ", "-"))
assert slugify("  Hello World ") == "hello-world"
```

| Resource | Type |
|---|---|
| [Professor Frisby's Mostly Adequate Guide to Functional Programming](https://github.com/MostlyAdequate/mostly-adequate-guide) | Free book (JS), from pure functions to monads |
| [Functional-Light JavaScript](https://github.com/getify/Functional-Light-JS) by Kyle Simpson | Free book on GitHub; pragmatic FP in JS |
| [Functional Programming HOWTO (Python docs)](https://docs.python.org/3/howto/functional.html) | Free, official |
| [Boundaries talk by Gary Bernhardt](https://www.destroyallsoftware.com/talks/boundaries) | Free talk: functional core, imperative shell |

---

## Stage 2: Core concepts

**Time: 2-3 weeks.** Learn each concept with a tiny example in your current language.

| Concept | One-line meaning | Why it matters |
|---|---|---|
| Pure function | Same input → same output, no side effects | Testable, cacheable, parallelisable |
| Referential transparency | You can replace a call with its result | Lets you reason by substitution |
| Immutability | Data never changes after creation | No hidden shared-state bugs |
| First-class functions | Functions are values | Enables higher-order functions |
| Higher-order functions | Take or return functions | `map`, `filter`, middleware, decorators |
| Closures | Functions capture their environment | Basis of partial application and modules |
| Currying / partial application | `f(a, b)` → `f(a)(b)` | Build specialised functions from general ones |
| Composition | `(f ∘ g)(x) = f(g(x))` | Build programs from small parts |
| Recursion | A function defined in terms of itself | Replaces loops; works naturally on trees |
| Declarative style | Say *what*, not *how* | Readable pipelines |
| Persistent data structures | Efficient immutable updates by sharing structure | Makes immutability practical |

**Best free resource for this stage:** [Structure and Interpretation of Computer Programs (SICP)](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/index.html), the classic MIT text, free from MIT Press. Chapters 1-2 cover these ideas beautifully. If SICP is too dense, [How to Design Programs (HtDP)](https://htdp.org/) is free online and gentler.

---

## Stage 3: Your first real functional language

**Time: 6-10 weeks.** Pick one track below ([Haskell](#haskell-track), [OCaml](#ocaml-track) or [Elixir](#elixir-and-erlang-track)) and stay with it until you have built something real.

Milestones for any language:

1. Install the toolchain and an editor with a language server.
2. Write functions with pattern matching and recursion.
3. Define your own data types (records, variants or structs).
4. Use the standard library's lists, maps, options/results.
5. Read and write files; parse command-line arguments.
6. Write tests, including at least one property-based test.
7. Build a small project (see [Exercises and projects](#exercises-and-projects)).

**Practice platform:** [Exercism](https://exercism.org/tracks) has free tracks with mentoring for Haskell, OCaml, Elixir, F#, Clojure, Scala, Gleam, Elm, Racket and more.

---

## Stage 4: Types as design

**Time: 3-4 weeks.**

- **Algebraic data types (ADTs):** product types (records/tuples: "A and B") and sum types (variants: "A or B").
- **Pattern matching** with exhaustiveness checking: the compiler tells you when you forgot a case.
- **Make illegal states unrepresentable:** instead of `{ isLoading: boolean; error?: string; data?: T }`, use `Loading | Failed of string | Loaded of T`.
- **Parse, don't validate:** convert untrusted input into precise types at the boundary, once.
- **Option/Maybe instead of null; Result/Either instead of exceptions** for expected failures.
- **Newtypes / opaque types** for IDs, emails, money.

```haskell
data Payment
  = Cash
  | Card { cardNumber :: CardNumber, expiry :: Expiry }
  | Invoice { dueDays :: Int }

describe :: Payment -> String
describe Cash          = "cash"
describe (Card _ _)    = "card"
describe (Invoice d)   = "invoice due in " ++ show d ++ " days"
```

```ts
// The same idea in TypeScript with a discriminated union
type Payment =
  | { kind: "cash" }
  | { kind: "card"; cardNumber: string; expiry: string }
  | { kind: "invoice"; dueDays: number };

function describe(p: Payment): string {
  switch (p.kind) {
    case "cash": return "cash";
    case "card": return "card";
    case "invoice": return `invoice due in ${p.dueDays} days`;
  }
}
```

| Resource | Type |
|---|---|
| [Designing with types series (F# for Fun and Profit)](https://fsharpforfunandprofit.com/series/designing-with-types/) | Free articles |
| [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) by Alexis King | Free essay; one of the most cited FP articles |
| [Domain Modeling Made Functional](https://pragprog.com/titles/swdddf/domain-modeling-made-functional/) by Scott Wlaschin | **(paid)** book; the best book on type-driven domain design |

---

## Stage 5: Functors, applicatives, monads (without the fear)

**Time: 4-6 weeks.** These are just reusable interfaces for "values in a context." Learn them in this order, with concrete examples first and laws second.

| Abstraction | Core operation | Plain-words meaning | Everyday example |
|---|---|---|---|
| **Semigroup / Monoid** | `<>` combine, `mempty` | Things you can combine, with an empty value | Strings, lists, sums, merging configs |
| **Functor** | `map` / `fmap` | Apply a function inside a context | `Array.map`, mapping over an `Option` |
| **Applicative** | `pure`, `<*>` | Combine independent contextual values | Validating several form fields and collecting all errors |
| **Monad** | `flatMap` / `>>=` / `bind` | Chain steps where each depends on the previous | `Promise.then`, `Option` chains, parsing |
| **Foldable / Traversable** | `fold`, `traverse` | Turn a list of effects into an effect of a list | `Promise.all`, validating each item of a list |

If you have used `Promise.then` with a function that returns a Promise, or `Array.flatMap`, you have already used a monad-like interface.

**Railway-oriented programming** is a great mental model for `Result` chains: see [Railway Oriented Programming](https://fsharpforfunandprofit.com/rop/) (free talk and slides).

**Parser combinators** are the best project for this stage: they use functors, applicatives and monads naturally. Build a JSON parser from scratch.

| Resource | Type |
|---|---|
| [Functors, Applicatives, And Monads In Pictures](https://www.adit.io/posts/2013-04-17-functors,_applicatives,_and_monads_in_pictures.html) | Free illustrated article |
| [Typeclassopedia (Haskell Wiki)](https://wiki.haskell.org/Typeclassopedia) | Free reference on the type class hierarchy |
| [Haskell MOOC part 2 (University of Helsinki)](https://haskell.mooc.fi/) | Free course; covers Functor, Monad, State and IO with exercises |

---

## Stage 6: Effects, concurrency and real systems

**Time: 6-10 weeks.**

- **Managing effects:** IO in Haskell, effect libraries (Haskell: `mtl`, `effectful`; TypeScript: [Effect](https://effect.website/); Scala: Cats Effect, ZIO), algebraic effects in OCaml 5.
- **State without mutation:** reducers, the State monad, event sourcing.
- **Concurrency models:** BEAM processes and supervisors (Elixir/Erlang), Software Transactional Memory (Haskell STM), OCaml 5 domains and effects-based schedulers (Eio).
- **Testing:** property-based testing with QuickCheck (Haskell), StreamData (Elixir), [Hypothesis](https://hypothesis.readthedocs.io/) (Python), [fast-check](https://fast-check.dev/) (JS/TS), QCheck (OCaml).
- **Performance:** laziness and space leaks (Haskell), tail recursion, strictness, persistent data structure costs, profiling.
- **Architecture:** functional core / imperative shell, ports and adapters, the Elm Architecture (model, update, view), which inspired Redux.

---

## Stage 7: Mastery and theory

- **Type systems:** Hindley-Milner inference, type classes vs modules and functors (ML), GADTs, type families, higher-kinded types, dependent types ([Idris](https://www.idris-lang.org/), [Agda](https://wiki.portal.chalmers.se/agda/), [Lean](https://lean-lang.org/)).
- **Theory:** lambda calculus, Curry-Howard correspondence, category theory for programmers.
- **Compilers and interpreters:** FP languages are excellent for writing them. Write an interpreter for a small language.
- **Read papers:** "Why Functional Programming Matters" (John Hughes), "Theorems for free!" (Philip Wadler), "Monads for functional programming" (Wadler).

| Resource | Type |
|---|---|
| [Why Functional Programming Matters](https://www.cse.chalmers.se/~rjmh/Papers/whyfp.html) by John Hughes | Free paper (author-hosted) |
| [Category Theory for Programmers](https://github.com/hmemcpy/milewski-ctfp-pdf) by Bartosz Milewski | Free (CC BY-SA) PDF compiled from the author's blog |
| [Software Foundations](https://softwarefoundations.cis.upenn.edu/) | Free; proofs and type theory in Rocq (Coq) |
| [Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/tapl/) by Benjamin Pierce | **(paid)** book; the standard type-systems text |
| [Programming Language Foundations in Agda](https://plfa.github.io/) | Free online book |
| [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) | Free online book |

---

## Language tracks

### Haskell track

**Setup:** install with [GHCup](https://www.haskell.org/ghcup/) (GHC compiler, Cabal, Stack, and the Haskell Language Server). Use VS Code with the Haskell extension.

| Step | Resource | Type |
|---|---|---|
| 1 | [Haskell MOOC (University of Helsinki)](https://haskell.mooc.fi/) | **Best pick.** Free, two parts, automatically graded exercises |
| 2 | [Learn You a Haskell for Great Good!](https://learnyouahaskell.github.io/) | Free online book (community-maintained edition, CC BY-NC-SA); friendly intro to basics |
| 3 | [CIS 1940 / CIS 194 Introduction to Haskell (UPenn)](https://www.cis.upenn.edu/~cis1940/spring13/) | Free course materials; the 2013 edition is a community favourite |
| 4 | [Haskell Programming from First Principles](https://haskellbook.com/) | **(paid)**; very thorough |
| 5 | [Effective Haskell](https://pragprog.com/titles/rshaskell/effective-haskell/) by Rebecca Skinner | **(paid)**; practical, modern |
| 6 | [What I Wish I Knew When Learning Haskell](https://smunix.github.io/dev.stephendiehl.com/hask/index.html) by Stephen Diehl | Free; dense survey of the ecosystem (mirror; check for updates) |

Other: [Haskell.org documentation](https://www.haskell.org/documentation/), [Hoogle](https://hoogle.haskell.org/) (search functions by type), [Haskell Discourse](https://discourse.haskell.org/).

**Haskell project ladder:** FizzBuzz with guards → word-frequency CLI → JSON parser with your own combinators → a REST API with [Servant](https://docs.servant.dev/) or Scotty → an interpreter for a tiny language.

### OCaml track

**Setup:** install via [opam](https://opam.ocaml.org/) following [ocaml.org's install guide](https://ocaml.org/install); build with [Dune](https://dune.build/); editor support via OCaml LSP. OCaml 5 added shared-memory parallelism (domains) and effect handlers; the 5.5 series is current as of late 2026.

| Step | Resource | Type |
|---|---|---|
| 1 | [OCaml Programming: Correct + Efficient + Beautiful (Cornell CS 3110)](https://cs3110.github.io/textbook/cover.html) | **Best pick.** Free textbook with a matching free video series |
| 2 | [Real World OCaml, 2nd ed.](https://dev.realworldocaml.org/) | Free online (paid print available); practical, uses Jane Street's Base/Core |
| 3 | [ocaml.org tutorials](https://ocaml.org/docs) | Free, official |
| 4 | [OCaml from the Very Beginning](https://johnwhitington.net/ocamlfromtheverybeginning/) by John Whitington | Free PDF from the author's site |
| 5 | [Jane Street tech blog](https://blog.janestreet.com/) | Free; production OCaml at scale |

**OCaml project ladder:** list utilities → a todo CLI with Dune and tests → a Lisp or calculator interpreter → a concurrent web crawler with Eio → a small type checker.

### Elixir and Erlang track

**Setup:** install Elixir (which brings Erlang/OTP) via the [official install page](https://elixir-lang.org/install.html). Use `mix` for projects and `iex` for the REPL. Elixir v1.19 (October 2025) and v1.20 (June 2026) brought set-theoretic type checking: the [v1.20 announcement](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released/) describes Elixir as now a gradually typed language.

| Step | Resource | Type |
|---|---|---|
| 1 | [Elixir official getting-started guide](https://hexdocs.pm/elixir/introduction.html) | **Best pick.** Free, official, excellent |
| 2 | [Elixir School](https://elixirschool.com/en) | Free community lessons, beginner to OTP |
| 3 | [Mix and OTP guide](https://hexdocs.pm/elixir/introduction-to-mix.html) | Free, official; builds a distributed key-value store |
| 4 | [Phoenix framework guides](https://hexdocs.pm/phoenix/overview.html) | Free, official; web apps and LiveView |
| 5 | [Elixir in Action, 3rd ed.](https://www.manning.com/books/elixir-in-action-third-edition) by Saša Jurić | **(paid)**; the best book on OTP concepts |
| 6 | [Programming Elixir](https://pragprog.com/titles/elixir16/programming-elixir-1-6/) by Dave Thomas | **(paid)** |
| 7 | [Learn You Some Erlang for Great Good!](https://learnyousomeerlang.com/) | Free online book; deepest free explanation of OTP and the BEAM |
| 8 | [Adopting Erlang](https://adoptingerlang.org/) | Free online book on running BEAM systems in production |

**Elixir project ladder:** recursion katas in `iex` → a GenServer-based rate limiter → a supervised job queue → a Phoenix LiveView real-time app (chat or multiplayer game) → a distributed cache across nodes.

### F# track

| Resource | Type |
|---|---|
| [F# for Fun and Profit](https://fsharpforfunandprofit.com/) | Free; one of the best FP sites in any language |
| [Microsoft F# docs](https://learn.microsoft.com/en-us/dotnet/fsharp/) | Free, official |
| [Domain Modeling Made Functional](https://pragprog.com/titles/swdddf/domain-modeling-made-functional/) | **(paid)** |

### Functional JavaScript and TypeScript track

| Tool / resource | What it is |
|---|---|
| [Mostly Adequate Guide](https://github.com/MostlyAdequate/mostly-adequate-guide) | Free book; best FP intro in JS |
| [Functional-Light JavaScript](https://github.com/getify/Functional-Light-JS) | Free book; pragmatic |
| [Effect](https://effect.website/) | TypeScript library for typed effects, errors, concurrency and dependency injection; the fp-ts author joined the Effect project and fp-ts users are encouraged to look at Effect |
| [fp-ts](https://gcanti.github.io/fp-ts/) | Haskell-style type classes in TypeScript (mature, in maintenance) |
| [Ramda](https://ramdajs.com/) | Curried, data-last utility functions |
| [Immer](https://immerjs.github.io/immer/) | Write "mutating" code that produces immutable updates |
| [fast-check](https://fast-check.dev/) | Property-based testing |
| [Elm guide](https://guide.elm-lang.org/) | Free; the Elm Architecture that inspired Redux |

JavaScript also gained non-mutating array methods (`toSorted`, `toReversed`, `toSpliced`, `with`), which make immutable code easier without libraries.

### Functional Python track

| Tool / resource | What it is |
|---|---|
| [Functional Programming HOWTO](https://docs.python.org/3/howto/functional.html) | Official guide |
| [functools](https://docs.python.org/3/library/functools.html), [itertools](https://docs.python.org/3/library/itertools.html), [operator](https://docs.python.org/3/library/operator.html) | Standard-library FP tools (`reduce`, `partial`, `cache`, `chain`, `groupby`) |
| [toolz](https://toolz.readthedocs.io/) | Functional utilities (`pipe`, `curry`, `compose`) |
| [returns](https://returns.readthedocs.io/) | Typed `Result`, `Maybe` and containers for Python |
| [Hypothesis](https://hypothesis.readthedocs.io/) | Property-based testing |
| `match` statements (Python 3.10+) | Structural pattern matching |
| `@dataclass(frozen=True)` and `tuple`/`frozenset` | Immutable data |

Python is not a functional language (no tail-call optimisation, limited lambdas), so apply FP where it helps: pure transformation functions, immutable data, pipelines, and pattern matching.

### Other languages worth knowing

| Language | Start here |
|---|---|
| Clojure | [Clojure for the Brave and True](https://www.braveclojure.com/clojure-for-the-brave-and-true/) (free online) |
| Scala | [Scala 3 Book](https://docs.scala-lang.org/scala3/book/introduction.html) (free, official) |
| Gleam | [Gleam language tour](https://tour.gleam.run/) (free, interactive) |
| Elm | [An Introduction to Elm](https://guide.elm-lang.org/) (free, official) |
| Racket | [How to Design Programs](https://htdp.org/) (free) |
| Roc | [Roc tutorial](https://www.roc-lang.org/tutorial) (free; young language) |

---

## Concept glossary in plain words

| Term | Plain words |
|---|---|
| Side effect | Anything a function does besides returning a value: printing, writing files, mutating variables |
| Pure function | No side effects, same output for the same input |
| Immutable | Cannot be changed after creation |
| Higher-order function | A function that takes or returns a function |
| Currying | Turning a multi-argument function into a chain of one-argument functions |
| Point-free style | Defining functions by composition without naming arguments |
| Algebraic data type | A type built from "and" (records) and "or" (variants) |
| Pattern matching | Branching on the shape of data, with the compiler checking all cases |
| Type class / trait / protocol | An interface many types can implement (`Show`, `Eq`, `Functor`) |
| Functor | A container you can `map` over |
| Monad | A context you can `flatMap` over, sequencing dependent steps |
| Lazy evaluation | Values computed only when needed (Haskell's default) |
| Tail call | A recursive call as the last action, which can run in constant stack |
| Referential transparency | An expression can be replaced by its value without changing behaviour |
| Actor / process | An isolated unit with its own state that communicates by messages (BEAM) |
| Supervisor | A process that restarts failed children ("let it crash") |

---

## Exercises and projects

### Warm-ups (any language)

1. Implement `map`, `filter`, `reduce` (fold) yourself with recursion.
2. Write `compose` and `pipe`.
3. Implement an immutable linked list and a persistent binary search tree.
4. Write `memoize` as a higher-order function.
5. Refactor a 50-line imperative function into a pipeline of pure functions.

### Intermediate

6. Model a vending machine or traffic light as a sum type plus a pure `transition` function.
7. Build a `Result`-based form validator that collects all errors (applicative style).
8. Write a JSON parser with parser combinators.
9. Solve [Advent of Code](https://adventofcode.com/) puzzles in your FP language; the puzzles suit recursion and folds.
10. Property-test a sorting function: output is sorted, same length, same elements.

### Projects

11. **Command-line tool:** a Markdown-to-HTML converter or log analyser.
12. **Interpreter:** a calculator, then a tiny Lisp with closures (in Haskell or OCaml).
13. **Web service:** Phoenix (Elixir), Servant (Haskell), Dream (OCaml) or Giraffe (F#) with a database.
14. **Real-time app:** Phoenix LiveView chat or multiplayer game with presence.
15. **Event-sourced system:** a bank account with commands, events and a pure fold that rebuilds state.

---

## Free books

All legally free from authors, publishers or open-licence sources:

| Book | Language | Link |
|---|---|---|
| Structure and Interpretation of Computer Programs | Scheme | [MIT Press](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/6515/sicp.zip/index.html) |
| How to Design Programs, 2nd ed. | Racket | [htdp.org](https://htdp.org/) |
| Learn You a Haskell for Great Good! | Haskell | [learnyouahaskell.github.io](https://learnyouahaskell.github.io/) |
| OCaml Programming: Correct + Efficient + Beautiful | OCaml | [cs3110.github.io](https://cs3110.github.io/textbook/cover.html) |
| Real World OCaml, 2nd ed. | OCaml | [dev.realworldocaml.org](https://dev.realworldocaml.org/) |
| Learn You Some Erlang for Great Good! | Erlang | [learnyousomeerlang.com](https://learnyousomeerlang.com/) |
| Adopting Erlang | Erlang/Elixir | [adoptingerlang.org](https://adoptingerlang.org/) |
| Mostly Adequate Guide to FP | JavaScript | [GitHub](https://github.com/MostlyAdequate/mostly-adequate-guide) |
| Functional-Light JavaScript | JavaScript | [GitHub](https://github.com/getify/Functional-Light-JS) |
| Clojure for the Brave and True | Clojure | [braveclojure.com](https://www.braveclojure.com/clojure-for-the-brave-and-true/) |
| Category Theory for Programmers | Haskell/C++ | [GitHub (PDF)](https://github.com/hmemcpy/milewski-ctfp-pdf) |
| Functional Programming in Lean | Lean | [lean-lang.org](https://lean-lang.org/functional_programming_in_lean/) |
| Programming Language Foundations in Agda | Agda | [plfa.github.io](https://plfa.github.io/) |

---

## Common mistakes

1. **Starting with category theory.** Learn concrete types (`Maybe`, `List`, `Result`) first; theory makes sense after practice.
2. **Reading monad tutorials instead of writing code.** Use them in a parser or validator and they click.
3. **Point-free everything.** Name arguments when it helps readability.
4. **Fighting the language.** Writing Java-style code in Haskell, or deep class hierarchies in Elixir.
5. **Ignoring performance.** Laziness can leak memory; naive recursion can blow the stack in languages without tail-call optimisation; copying large immutable structures can be slow without persistent data structures.
6. **Dogmatism.** In JS or Python, a local mutable variable inside a function is fine if the function stays pure from the outside.
7. **Switching languages too often.** Finish one track to a real project first.

---

## FAQ

**What is functional programming in simple terms?**
Building programs mostly from pure functions that transform immutable data, and combining small functions into larger ones.

**Is Haskell worth learning in 2027?**
For deeply understanding FP and type-driven design, yes. Even if you never use it at work, it improves how you write TypeScript, Rust, Swift or Kotlin.

**Haskell or OCaml first?**
Haskell if your goal is learning FP thoroughly; OCaml if you want a pragmatic, fast, strict language with simpler tooling and fewer abstractions to learn up front.

**Is Elixir a functional language?**
Yes: immutable data, functions and pattern matching, running on the Erlang VM (BEAM) with lightweight processes. It is dynamically typed but now has a gradual type system built into the compiler.

**Can I do functional programming in JavaScript or Python?**
Yes, to a good degree: first-class functions, closures, `map`/`filter`/`reduce`, immutability by discipline, and libraries such as Effect, Ramda, toolz and returns.

**Do I need maths to learn FP?**
No. Basic algebra intuition helps. Category theory is optional and best saved for later.

**How long does it take to learn Haskell?**
Most people need 2-3 months to be comfortable writing small programs, and 6-12 months to feel productive with monad transformers or effect libraries and the ecosystem.

**Are there jobs in functional programming?**
Fewer than in mainstream languages, but they exist in finance, blockchain, compilers, telecom and web backends (Elixir). FP skills also make you stronger in any language.

**What is a monad, really?**
A type with a way to wrap a value and a way to chain functions that return wrapped values (`flatMap`/`bind`), obeying a few laws. `Promise`, `Option` and lists are familiar examples.

**FP vs OOP?**
Not enemies. Most modern languages mix both. FP emphasises data and transformations; OOP emphasises objects with behaviour. Use FP ideas for logic and data flow even in OO codebases.

---

## Where to go next

- **Rust:** strongly FP-influenced (ADTs, pattern matching, iterators) with systems-level performance. Start with [The Rust Programming Language](https://doc.rust-lang.org/book/).
- **Compilers:** [Crafting Interpreters](https://craftinginterpreters.com/) (free online) and then write the interpreter in your FP language.
- **Formal methods:** Lean, Agda, or Rocq for proofs about programs.
- **Distributed systems on the BEAM:** OTP design principles in the [Erlang documentation](https://www.erlang.org/doc/system/design_principles.html).
- **Community:** [Haskell Discourse](https://discourse.haskell.org/), [OCaml Discuss](https://discuss.ocaml.org/), [Elixir Forum](https://elixirforum.com/).

---

## Contributing

Corrections and additions welcome.

- Only add books that are legally free (author, publisher or open licence) or mark them **(paid)**.
- Keep examples small and runnable; note the language version if it matters.
- Open an issue for broken links or outdated version information.

If this helped you, a star helps others find it.

## License

Content is licensed under [CC BY 4.0](LICENSE).

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
