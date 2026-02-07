# Shooting Yourself in the Foot — 2026 Update

A modern add-on to the classic “How to Shoot Yourself in the Foot” programming language list: https://isip.piconepress.com/_ARCHIVES/20120627/about_us/lifestyle/humor/programming_languages/

## The list

- **Go**: You shoot yourself in the foot. The compiler approves. Six months later a goroutine leaks, a channel blocks, and prod panics two services away. SRE blames “whoever wrote that select.”
- **Rust**: You attempt to shoot yourself in the foot. The borrow checker denies the mutable reference to the trigger, demands a `'static` lifetime on your foot, and forces `unsafe` to proceed. You do it the C way—but now audited, verbose, and smug.
- **TypeScript**: You shoot yourself in the foot after exhaustively typing the gun, bullet trajectory, and foot anatomy. Runtime reveals the foot was `any` all along thanks to one untyped import from 2019.
- **JavaScript (2026 Edition)**: You shoot yourself in the foot. The bullet is a `Promise` that rejects in another tick. The stack trace is an async waterfall rendered in sourcemaps nobody enabled. `this` is `undefined` anyway.
- **Python**: You shoot yourself in the foot elegantly. It runs flawlessly in your notebook. Prod discovers the foot was rebound globally in a monkey-patched dependency three layers deep during a lazy import.
- **Kotlin**: You shoot yourself in the foot null-safely. The gun came from Java interop, so it was null anyway. The Elvis operator shrugs: `?.` → nothing happens.
- **Swift**: You shoot yourself in the foot, force-unwrapping the optional gun with `!`. Apple deprecates foot-shooting APIs next point release and gatekeeps the new `LowerLimbProtocol` behind iOS 20. Legacy devices keep bleeding quietly.
- **Dart**: You shoot yourself in the foot at 60 FPS with buttery-smooth hot reload. The Flutter widget tree repaints flawlessly. UX testers still say “it feels off” because physics are wrong in three transforms.
- **Ruby**: You shoot yourself in the foot with metaprogramming so beautiful you tweet it. Production gets shot back by a method redefined at runtime in a gem nobody pinned.
- **PHP (2026 Edition)**: You shoot yourself in the foot. It’s honestly fine now—strict types, attributes, JIT. The internet still assumes you’re the problem and quietly judges you.
- **Elixir**: You shoot yourself in the foot. The process crashes. The supervisor spawns a new foot process with state restored from ETS. Uptime 99.999%; your ego stays at 0.
- **Erlang**: You shoot yourself in the foot. The foot process dies. A new one spawns. Billing continues uninterrupted. You realize physical feet were always an implementation detail.
- **Haskell**: You define a pure function `shoot :: Foot -> InjuredFoot` that would shoot if forced. It stays unevaluated forever. You achieve enlightenment and mild malnutrition.
- **Clojure**: You shoot yourself in the foot inside seventeen nested parentheses. The foot is immutable, so you `assoc` a new injured foot onto the world state. It looks identical.
- **F#**: You shoot yourself in the foot with active patterns and computation expressions. The compiler emits a gentle warning that this is probably your foot. You nod sagely.
- **Scala**: You shoot yourself in the foot using a 47-typeclass implicit chain that solves the halting problem as a side effect. The team shoots you for the code review PTSD.
- **Julia**: You shoot yourself in the foot at C-like speeds—after the first run compiles for 45 seconds while you question your career. Second shot is instant and glorious.
- **R**: You shoot yourself in the foot. It emits a warning, then an error, then ggplot2 turns the wound into a violin plot. CRAN reviewers demand confidence intervals on the bleeding rate.
- **Zig**: You shoot yourself in the foot explicitly, with comptime checks and no hidden control flow. It’s 100% your fault, zero excuses, and somehow liberating.
- **Nim**: You shoot yourself in the foot. Syntax looks like Python, performance like C, metaprogramming like Lisp. Your org pretends Nim doesn’t exist while quietly using it in one critical binary.
- **Crystal**: You shoot yourself in the foot with Ruby-like syntax and static types. It compiles beautifully until you need a library and realize the ecosystem is still 2016-sized.
- **Lua**: You shoot yourself in the foot. The game engine tables it as `{damage = 100, crit = true}` and ships the feature. Players pay for foot-skin DLC.
- **Perl**: You shoot yourself in the foot then regex the wound into hieroglyphs. Six years later only you can maintain the injury.
- **Raku**: You shoot yourself in the foot in 42 grammars, all grammatically correct and unicode-aware. The language applauds your Unicode enthusiasm while blood pools.
- **Solidity**: You shoot yourself in the foot on mainnet. The transaction is immutable. The wound is tokenized, fractionalized, and yield-farmed in a FootDAO. Rug-pull imminent.
- **Terraform / HCL**: You declare `resource "shot" "foot" {}`. Thirty modules, providers, and remote state locks later your entire infrastructure is shot and billing $800/month for the privilege.
- **Regex**: You shoot yourself in the foot. The pattern matches “foot”, “root”, “foobar”, and half your database. You now own the pager.
- **YAML**: You shoot yourself in the foot with two spaces instead of four. Kubernetes silently drops the deployment; Helm shoots the cluster out of solidarity.
- **Makefile**: You shoot yourself in the foot because a tab became spaces. `make` rebuilds the leg wrong on CI only. The bug reproduces exclusively on full moons.

## Contributions

PRs welcome. Keep entries to 1–2 sentences. Prefer real failure modes over stereotypes.

