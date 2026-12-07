# Contributing to translated-lyrics

## Commit Message Convention

This project uses [Conventional Commits](https://www.conventionalcommits.org/).

### Format

```
type(scope): lowercase description
```

### Rules

- **Types:** `feat`, `fix`, `refactor`, `perf`, `docs`, `style`, `chore`, `ci`, `test`, `lint`
- **Scopes** (optional): `lyrics`, `cli`, `deps`, `readme`, `toolchain`, `test`, or other relevant area
- **Description:** always lowercase after the colon, no trailing period, brief (3-7 words preferred)
- **Breaking changes:** append `!` before the colon (e.g. `feat(cli)!: remove deprecated flag`)
- **Code identifiers** in descriptions should be wrapped in backticks (e.g. `` chore(deps): update `rand` ``)

### Pull Request Titles

Pull request titles must follow the same Conventional Commits format as commit messages, using the same `type(scope): lowercase description` pattern. The title of a squash-merged pull request becomes the commit message on the default branch, so the same rules apply.

### Merge Commits

A merge commit message must also follow the Conventional Commits format. Whenever `git merge` creates a merge commit, such as during a non-fast-forward merge, always supply an explicit message rather than accepting the default `Merge branch '…'` text that Git generates. For example, use `git merge --no-ff -m "chore(merge): integrate feature branch" feature-branch`. This rule is especially important for AI agents, which tend to run `git merge` without reviewing or overriding the default commit message.

## Code Style

Automated tools enforce formatting (`cargo fmt`) and linting (`cargo clippy --workspace --all-targets`). The following conventions are **not** enforced by those tools and must be followed manually.

### Trait Bounds

Prefer `where` clauses over inline bounds when there are multiple constraints:

```rust
impl<Key, Value> MyTrait for MyStruct<Key, Value>
where
    Key: Hash + Eq,
    Value: Clone + Default,
```

### Error Handling

- Minimize `unwrap()` in non-test code; use proper error propagation. `unwrap()` is acceptable in tests and for provably infallible operations (with a comment explaining why). When deliberately ignoring an error, use `.ok()` with a comment explaining why.

### Conditional Test Skipping: `#[cfg]` vs `#[cfg_attr(..., ignore)]`

When a test cannot run under certain conditions, such as on the wrong platform, prefer `#[cfg_attr(..., ignore)]` over `#[cfg(...)]` to skip it. The test still compiles on every configuration and is only skipped at runtime. This approach catches type errors and regressions that a `#[cfg]` skip would hide.

Use `#[cfg]` on tests **only** when the code cannot compile under the condition. An example is a test that uses platform-specific types or functions gated behind `#[cfg]`.

Prefer including a reason string in the `ignore` attribute to explain why the test is skipped.

```rust
// Good: test compiles everywhere, skipped at runtime on non-unix
#[test]
#[cfg_attr(not(unix), ignore = "only unix path separators are tested")]
fn unix_path_logic() { /* uses hardcoded unix paths but no unix-only types */ }

// Good: test CANNOT compile on non-unix (uses unix-only types)
#[cfg(unix)]
#[test]
fn unix_only_types() { /* uses OsStrExt which only exists on unix */ }
```

### Test Module Imports

The rules below apply identically to inline and external test modules; placement does not affect the import style.

#### Prefer an explicit brace list over `use super::*;`

Tests should declare which symbols they use. A glob hides the surface area of the module under test, silently absorbs newly added items, and breaks grep for callers of any given symbol.

```rust
// Good: each symbol under test is named.
use super::{CollectionName, ParseCollectionNameError, VideoTitle};

// Avoid: pulls every public item from the parent, including items
// the test never references.
use super::*;
```

A glob is acceptable only when a module intentionally re-exports its own payload for consumers, for example `use super::prelude::*;` where `prelude` is a deliberate internal API. In that case the glob targets the prelude rather than the parent itself.

#### Import each item from its canonical path

When a test needs a symbol that does not live in its direct parent module, import it from the module that defines it rather than through a name the parent happens to bring into its own scope with `use` or `pub use`. In Rust, a plain `use` does not re-export; it introduces a binding in the parent's namespace that a child module can still reference through `super::`. A `pub use` additionally exposes the binding to outside callers. Both forms are fragile dependencies for a test: the canonical path remains valid regardless of how the parent reorganizes its own imports, while the indirect path breaks the moment the parent reshapes its own `use` statements.

```rust
// In `src/foo/tests.rs`, when `SomeType` is defined in `crate::bar`:

// Good: canonical path, stable across parent refactors.
use crate::bar::SomeType;

// Avoid: relies on `src/foo.rs` containing `use crate::bar::SomeType;`
// at the top of the file. Removing or renaming that line in the
// parent silently breaks the test's import.
use super::SomeType;
```

This rule applies whether the parent's binding is a private `use` or a `pub use`, because either kind is often an incidental import rather than part of the module's public contract.

### Dependency Injection for Tests

Some code paths cannot be reached by a real fixture. An interactive loop that blocks on the real terminal, a layout that depends on the live terminal size, and double-click timing that depends on wall-clock readings are all examples. For these paths we adopt the dependency-injection-for-tests pattern from [pnpm's Rust code style guide](https://github.com/pnpm/pnpm/blob/74a2dc9027/pacquet/CODE_STYLE_GUIDE.md#dependency-injection-for-tests), the convention every Rust crate in pnpm follows. The side effects a function needs are expressed as capability traits, production supplies a real provider, and a test supplies a fake.

#### When to reach for it

The default remains real fixtures: temporary directories, the fake-programs-on-`PATH` pattern, and integration tests. Reach for a dependency-injection seam only for paths that real fixtures cannot reach portably.

- Terminal input loops and terminal geometry, which have no portable real fixture.
- Wall-clock timing that would otherwise make a test depend on how fast the machine runs.
- Filesystem error branches that the host will not reproduce on demand.
- Process-global state.

The upstream guide names the opposite smell as well: a function that carries a `Sys` generic but is only ever exercised through real fixtures is over-designed. If no test substitutes a fake for the seam, remove the generic and call the real operation directly.

#### Naming

- The generic parameter is named `Sys`.
- The production provider is named `Host`.
- A capability trait is named for the action it performs, such as `ReadEvent` or `WindowSize`, or for a plain noun where that reads better, such as `Clock`.
- A fake is named for its behavior, such as `Scripted` for one that replays a recorded sequence or `FailingRead` for one that always returns an error.

#### Shape

Define one capability trait per side effect, with static methods that take no `&self`, because the provider holds no state of its own.

```rust
pub(crate) trait ReadEvent {
    fn read_event() -> io::Result<Event>;
}

pub(crate) trait WindowSize {
    fn window_size() -> io::Result<(u16, u16)>;
}

pub(crate) trait Clock {
    fn now() -> SystemTime;
}
```

Carry the capabilities as a single `Sys` generic with multiple bounds rather than one generic per capability. The `play-with-lyrics-tui` selector loops are a concrete example: their bound is `Sys: ReadEvent + WindowSize + Clock`.

Keep capabilities at the level of leaf primitives, and compose higher-level behavior as ordinary free functions on top of them. The loop reads the current time through `Sys::now()` and feeds it to a pure `is_double_click(previous, now, row)` rather than asking a capability whether a click was a double click. The pure function is then testable on its own, with no seam at all.

#### Add capabilities as needs arise

Capabilities are introduced one at a time, as a test needs to reach a new path. In `play-with-lyrics-tui`, `ReadEvent` came first so the event handling could run without a TTY. `WindowSize` was added when the size-dependent layout, namely the native-name header, narrow-terminal truncation, and visible-row windowing, needed deterministic coverage. `Clock` was added when double-click detection would otherwise have depended on real timing. Each new capability is one more trait, one more bound on the same `Sys`, and one more `impl` block on `Host`, leaving the existing code untouched.

#### Fakes and their state are function-scoped

This is the key point. Each test defines its own fake `struct`, and, when the fake needs state, its own `static` for that state, both inside the test body. Rust allows `static`, `struct`, `const`, and `impl` items inside a function, and a function-local `static` still has `'static` lifetime, so each test stays self-contained and shares nothing with the others. The one fake implements every capability the loop requires.

Do not hoist the fake or its state to module scope to share it across tests, and do not reach for `thread_local!` to paper over such sharing. The per-test `static` removes the sharing entirely. For a consumable sequence, rather than the upstream guide's constant `static FAKE_NOW`, a `static EVENTS: Mutex<VecDeque<Event>> = Mutex::new(VecDeque::new())` works as a function-local item.

Small stateless helpers may stay at module scope, since they hold no state. Event constructors, an error builder, a default-size function, and a frozen clock are all fine to share.

#### A worked example

The capability traits and the production provider live in one module. `Host` reads from the real terminal.

```rust
use crossterm::event::{Event, read};
use crossterm::terminal::size;
use std::io;
use std::time::SystemTime;

pub(crate) trait ReadEvent {
    fn read_event() -> io::Result<Event>;
}

pub(crate) trait WindowSize {
    fn window_size() -> io::Result<(u16, u16)>;
}

pub(crate) trait Clock {
    fn now() -> SystemTime;
}

/// The production provider: it reads from the real terminal.
pub(crate) struct Host;

impl ReadEvent for Host {
    fn read_event() -> io::Result<Event> {
        read()
    }
}

impl WindowSize for Host {
    fn window_size() -> io::Result<(u16, u16)> {
        size()
    }
}

impl Clock for Host {
    fn now() -> SystemTime {
        SystemTime::now()
    }
}
```

The public entry point is a thin wrapper that sets up the terminal and then runs the inner loop with `Host`. The inner loop is generic over `Sys` and holds all the logic worth testing.

```rust
pub fn select_video(
    videos: &[Video],
    query: &mut String,
    selected: Option<usize>,
) -> io::Result<Navigation> {
    let mut guard = TerminalGuard::enter()?;
    select_video_loop::<Host>(&mut guard.output, videos, query, selected)
}

pub(crate) fn select_video_loop<Sys>(
    output: &mut impl Write,
    videos: &[Video],
    query: &mut String,
    selected: Option<usize>,
) -> io::Result<Navigation>
where
    Sys: ReadEvent + WindowSize + Clock,
{
    // Reads events through `Sys::read_event()`, the terminal size through
    // `Sys::window_size()`, and the clock through `Sys::now()`.
    // ...
}
```

A test defines its own scripted queue and its own fake, both inside the test body, and runs the loop with the fake in place of `Host`. The fake implements every capability the loop requires.

```rust
#[test]
fn select_video_filters_then_selects() {
    static EVENTS: Mutex<VecDeque<Event>> = Mutex::new(VecDeque::new());
    struct Scripted;
    impl ReadEvent for Scripted {
        fn read_event() -> io::Result<Event> {
            pop_scripted(&EVENTS)
        }
    }
    impl WindowSize for Scripted {
        fn window_size() -> io::Result<(u16, u16)> {
            standard_size()
        }
    }
    impl Clock for Scripted {
        fn now() -> SystemTime {
            SystemTime::UNIX_EPOCH + Duration::from_secs(1_762_678_056)
        }
    }

    let videos = vec![video("Alpha"), video("Beta")];
    // Type "beta" so only the second row matches, then select it.
    EVENTS.lock().unwrap().extend([
        press(KeyCode::Char('b')),
        press(KeyCode::Char('e')),
        press(KeyCode::Char('t')),
        press(KeyCode::Char('a')),
        press(KeyCode::Enter),
    ]);
    let chosen =
        select_video_loop::<Scripted>(&mut Vec::new(), &videos, &mut String::new(), None).unwrap();
    assert_eq!(chosen, Navigation::Selected(1));
}
```

Here `press` and `pop_scripted` are the stateless helpers that stay at module scope, while `EVENTS` and `Scripted` belong to the one test that uses them. See `lib/play-with-lyrics-tui/src/host.rs` for the capabilities and `Host`, `lib/play-with-lyrics-tui/src/selectors/video.rs` for the `select_video` wrapper and its `select_video_loop`, and the `lib/play-with-lyrics-tui/src/selectors/test_*.rs` modules for the tests.

### Test Data

Test fixtures must use placeholder or generic content, never real-world material. Video titles, collection names, filenames, and lyric bodies that appear in tests must be invented placeholders or plainly generic strings. None of them may be the name of a real song, the name of a real performer, or the text of real lyrics.

The existing integration tests set the pattern. A title such as `【示例表演者】《示例歌曲》Example Song [ExampleID]`, in which `示例` is Chinese for "sample", names a performer, a song, and an identifier that are all plainly invented. Lyric bodies stay just as generic, using filler lines such as `line one` and `line two` or a single placeholder word such as `Hello`.

Two reasons motivate the convention. First, it keeps the fixtures free of third-party copyrighted material, so the repository never stores lyrics that it has no right to distribute. Second, it makes the intent of each test obvious, because a reader can tell at a glance that a value is a stand-in chosen for the test rather than data that carries meaning of its own.

### Using `pipe-trait`

This codebase uses the [`pipe-trait`](https://docs.rs/pipe-trait) crate for method-chaining through unary functions, keeping code in a natural left-to-right reading order. Import it as `use pipe_trait::Pipe;`.

Any callable that takes a single argument works with `.pipe()`. This includes free functions, closures, newtype constructors, enum variant constructors, `Some`, `Ok`, `Err`, and trait methods such as `From::from`.

#### When to use pipe

**Chaining through a unary function at the end of an expression chain:**

```rust
// Good: pipe keeps the chain flowing left-to-right
entry.file_name().pipe(OsStringDisplay::from).pipe(Some)
```

**Avoiding deeply nested function calls:**

```rust
// Nested calls are harder to read
let data = serde_json::from_reader::<_, JsonData>(stdin());

// Prefer piping instead
let data = stdin().pipe(serde_json::from_reader::<_, JsonData>);
```

**Continuing a method chain through a free function and back to methods:**

```rust
// Good: pipe bridges from methods to a free function and back
path_buf
    .pipe_as_ref(fs::read_to_string)
    .map(|content| content.trim().to_owned())
```

#### When NOT to use pipe

**Simple standalone function calls.** Pipe adds noise with no readability benefit:

```rust
// Bad: unnecessary pipe
let result = value.pipe(foo);

// Good: just call the function directly
let result = foo(value);
```

### Using `command-extra`

This codebase uses the [`command-extra`](https://docs.rs/command-extra) crate to build `std::process::Command` values in a chainable, owned style. Import it as `use command_extra::CommandExtra;`.

The standard `Command` builder methods, such as `arg`, `env`, and `current_dir`, take `&mut self` and return `&mut Command`. This makes them unsuitable for method chains that end in an owned value. The `CommandExtra` extension trait provides owned counterparts that take ownership and return an owned `Command`, enabling fluent one-expression construction:

```rust
// Good: fully chainable, owned style
let output = Command::new("my-tool")
    .with_arg("--flag")
    .with_arg(value)
    .output()
    .expect("spawn my-tool");

// Avoid: mutable-reference style, cannot chain with owned methods
let mut cmd = Command::new("my-tool");
cmd.arg("--flag");
cmd.arg(value);
let output = cmd.output().expect("spawn my-tool");
```

The trait provides an owned counterpart for each standard builder method, and the names follow three prefix patterns. Methods that add or set a value keep the `with_*` prefix: `with_arg`, `with_args`, `with_current_dir`, `with_env`, `with_envs`, `with_stdin`, `with_stdout`, and `with_stderr`. Removal takes the `without_*` prefix, so `without_env` is the counterpart of `env_remove`. Clearing takes the `with_no_*` prefix, so `with_no_env` is the counterpart of `env_clear`.

### Parser Combinators

Several of the text formats in this repository are parsed in a small parser-combinator style rather than with a single regex or a `serde` derive. Examples are `Timestamp::take` in `lib/lyrics-core/src/timestamp.rs`, `Bracketed::take` in `lib/generate-subtitles/src/credits_parse.rs`, the credit-line helpers in that same file (`take_role`, `take_until_role`, `take_cell_separator`), the whitespace helpers both parsers share in `lib/generate-subtitles/src/take.rs` (`take_leading_whitespace`, `take_non_whitespace`), and the line parsers of `lib/generate-subtitles/src/parse.rs`. Each of these functions consumes a leading prefix of its input and returns both the parsed value and the unconsumed tail. A larger grammar is then assembled by threading that tail from one parser into the next, in a single left-to-right pass. The style follows the parse-don't-validate principle: a successful parse turns shape into a type once, and downstream code relies on that type rather than re-checking the same bytes.

#### When to use them

Reach for a `take`-style parser in these situations.

- The grammar is layered, so that each layer consumes a prefix and hands the remaining tail to the next layer. The credit-line parser is the clearest case, because it alternates role cells, separators, and name regions across one pass over the line.
- A parser must consume a leading prefix and leave the rest untouched for a different parser to interpret. `Timestamp::take` reads the nine-character `MM:SS.mmm` prefix and leaves the caller to decide what the tail means.
- You want to establish a shape once and never re-check it. A `Bracketed` value is guaranteed by construction to open and close with a matching bracket, so the renderer never re-validates it.

#### When not to use them

Prefer a simpler tool in these situations.

- A single straightforward pass already expresses the rule and there is no leading-prefix or tail-threading structure to exploit, for example a `split`, `trim`, or `strip_prefix` over the whole input.
- The format is already covered by `serde`, `toml`, or a similar deserializer. Let the derive own the parse rather than hand-rolling one.

#### Conventions

- **Name the function `take`**, or `take_<thing>` for a free helper. The name signals that the function consumes a prefix and returns the tail, in contrast to a `TryFrom` implementation that must consume the entire input.
- **Return the unconsumed tail alongside the value.** Three return shapes are in use, chosen by how the parser can fail.
  - `Result<(T, &str), E>` when the parser must distinguish a shape mismatch from a value that has the right shape but fails a range check. `Timestamp::take` uses this shape, where `ShapeMismatch` means "no timestamp here, route the line elsewhere" while the out-of-range variants mean "this looked like a timestamp but its fields are invalid".
  - `Option<(T, &str)>` when absence is the only failure mode, so a missing match simply tells the caller to try something else. `Bracketed::take` and `NameSegmentPair::take` use this shape.
  - `(&str, &str)` when the parser always succeeds and merely splits the input into a consumed run and a tail, either of which may be empty. `take_leading_whitespace` and `take_cell_separator` use this shape.
- **Split shape errors from range errors, following parse-don't-validate.** A shape error reports that the prefix is not the construct at all, and callers usually recover by trying a different branch. A range error reports that the prefix has the right shape but carries an out-of-range value, which is a hard failure that should surface to the user. Keep the two as distinct error variants so that callers can react to each differently.
- **Let the tail carry more than the text when the text alone is not enough.** A grammar read line by line needs more than the remaining characters: the parser that reports a diagnostic needs the line number, and the parser reading the inside of an `<additive>` region needs to know that it is there. The lyrics parser therefore threads an `Input` value that carries the unread text together with the index naming the line it stands at and the region enclosing it. Its parsers return `Result<(T, Input), ParseLyricsError>`. The rule is the same either way: a parser hands back the position the next one starts from, and the caller never recomputes that position from the length of what was matched.
- **Pair `take` with a `TryFrom` when whole-input parsing is also needed.** `Bracketed` exposes `Bracketed::take` for prefix consumption and `TryFrom<&str>` for the whole-string case, where the latter calls `take` and then requires the tail to be empty. Defining the whole-input parser in terms of the prefix parser keeps the two from drifting apart.

### Unicode Escape Codes

Write Unicode characters in string literals as the literal glyph whenever the character is visible in a monospaced editor. The `\u{...}` escape sequence is reserved for characters whose visual form is absent, ambiguous, or easily confused with something else. Every other character belongs in the source as itself, including ASCII, CJK characters, Latin letters with diacritics, accented Cyrillic, Arabic-Indic digits, full-width digits, and full-width punctuation.

Writing a visible character as an escape code has no benefit. It makes the source line harder to read at the call site, harder to search for with the literal character, and indistinguishable at a glance from legitimate escapes for invisible characters. Reviewers learn to skim past `\u{...}` sequences, and that habit lets the genuinely invisible ones slip through.

#### When to keep the escape

Use `\u{...}` only for characters whose glyph is absent, ambiguous, or easily confused with something else. Prefer Rust's named escapes such as `\n`, `\t`, `\r`, and `\0` when they exist, and fall back to `\u{...}` for the remaining cases. Add an explanatory comment when the context does not make the escape's purpose obvious. Examples:

- `\u{3000}` IDEOGRAPHIC SPACE, which renders as blank space and is visually indistinguishable from the regular `\u{0020}` SPACE.
- `\u{200B}` ZERO WIDTH SPACE and other zero-width characters.
- Combining marks written on their own, outside a grapheme that makes their purpose clear.
- Control characters in the range `\u{0000}` through `\u{001F}`, the delete character `\u{007F}`, and the range `\u{0080}` through `\u{009F}`.

#### Examples

- **Full-width digit.** Write `"００:00.000"` rather than `"\u{FF10}\u{FF10}:00.000"`.
- **Full-width colon.** Write `"role：name"` rather than `"role\u{FF1A}name"`.
- **Ideographic space.** Write `"role：name\u{3000}role：name"` rather than `"role\u{FF1A}name\u{3000}role\u{FF1A}name"`. The full-width colons switch to their literal glyphs because they are visible, while the ideographic space stays escaped because its glyph is not.
- **ASCII digit or letter.** Write `"01"` rather than `"\u{0030}\u{0031}"`.

#### Editor note

Some editors and some chat-style interfaces silently re-escape pasted Unicode characters on save or on copy. When that happens, do not try to type the glyph back in by hand. Use a command-line replacement instead, for example:

```sh
perl -CSD -i -pe 's/\\u\{ff10\}/\x{ff10}/gi' path/to/file
```

So far this behavior has only been observed with [Claude Code Web](https://claude.ai/code/).

## Setup

Install the required Rust toolchain and components before running any checks:

```sh
rustup toolchain install "$(< rust-toolchain)"
rustup component add --toolchain "$(< rust-toolchain)" rustfmt clippy
```

To run the spell check locally, install the Node.js dependencies with [pnpm](https://pnpm.io):

```sh
pnpm install --frozen-lockfile
```

## Automated Checks

Before submitting, ensure:

- `cargo fmt -- --check` passes
- `cargo clippy --workspace --all-targets` passes
- `cargo test --workspace` passes

You can run all of these with:

```sh
cargo fmt -- --check && cargo clippy --workspace --all-targets && cargo test --workspace
```

> [!IMPORTANT]
> Always run the full Rust test suite before committing, even for seemingly trivial changes such as documentation edits, comment changes, or config updates. Any change can break formatting, linting, or tests.

> [!NOTE]
> If a sync test fails, read its error message carefully and run the exact command it tells you to run.

### Spell Check

Run the [CSpell](https://cspell.org) spell check when a change may introduce new words:

```sh
pnpm exec cspell lint --no-progress --gitignore '**'
```

