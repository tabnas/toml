# Agents Guide — shared spec fixtures

`spec/*.tsv` holds the cross-runtime conformance fixtures. All three
runtimes run the same files, so a change here affects TypeScript, Go and
Rust together — edit with that in mind.

## Format

Tab-separated, one case per line, with a header row naming the columns
(`input` `expected`). Blank lines are skipped.

| Column | Meaning |
|---|---|
| `input` | TOML source. |
| `expected` | The parse result as JSON. |

### What the loader actually does — mind these

There is one loader now, from `@tabnas/support`, in three languages written
to behave identically. Its
[reference](https://github.com/tabnas/support/blob/main/doc/reference.md)
is the authority; what matters here:

- **Escapes.** `\n`, `\r`, `\t` and `\\` are decoded in the `input` column
  only. A backslash IS writable now — `\\` — where before neither loader
  decoded it and the guidance was to keep backslashes out of fixtures.
  `expected` is raw JSON, which carries its own escape rules and must not
  be decoded twice; it used to be decoded, which was the same cell meaning
  two things depending on which runtime read it.
- **A `#`-leading row is still data** as long as it has a tab — which
  every data row does. That is exactly the rule `comments.tsv` needs, and
  it is the shared loader's rule, not a local quirk. A `#`-leading line
  with NO tab is a comment and is skipped; there are none here.
- Every runtime splits on every tab and reads the columns by name from the
  header.

## The divergence register — `test/divergent.tsv`

Separate from `spec/`, and read by `ts/test/divergent.test.ts`,
`go/divergent_test.go` and `rs/tests/divergent_test.rs` rather than by the
shared runner.

It records the places the ports **disagree**, with a column per port,
and it is **not a fixture**. A fixture fails when behaviour regresses. This
fails **both ways**: when a port is repaired to agree with the others, the
row still claims they differ, so the suite goes red and names the row to
delete. A divergence recorded as a passing test of current behaviour
survives its own repair, with nothing red — which is how the 2026-08 fleet
audit found 29 recorded claims contradicted by execution.

| column | meaning |
|---|---|
| `input` | TOML source, escape-decoded as in `spec/`. |
| `ts`, `go`, `rust` | what each port produces: a JSON value, `ERROR:<code>`, or `ERROR:<code>@<row>:<col>` when the position is the disagreement. |
| `why` | the audit item, and where the repair lives. |

**Position is opt-in.** A cell with no `@row:col` is satisfied by any
position; one that has it is compared on both.

The register holds three classes of row today.

The first two rows are the **astral column unit**, and they are
*permanent*: TypeScript counts UTF-16 code units, so an astral character
advances the column by two, and Go counts runes, so it advances by one.
Rust counts Unicode scalar values, the same unit as a Go rune, so the
`rust` column repeats the `go` one on both rows. There are two answers
here and three ports. Forced by the scan unit and recorded in
`parser/DIVERGENCE.md`. Do not delete them on a sweep — nothing is going to
close them.

One more row records a **lax hexadecimal escape**: `a = "\\u12g4"` reads
as U+0012 in TypeScript and Rust, because the canonical scan accepts every
ASCII letter and then takes the longest hexadecimal prefix, and Go rejects
it with `invalid_unicode`. **Go's rejection is the repair TARGET**, which
is what makes this a real question rather than a sweep: `"\u12g4"` is
invalid TOML -- the format requires exactly four hexadecimal digits --
so Go is the only one of the three that is right, and the two that move
are TypeScript and Rust.

The last two rows are the **depth guard**, and they are permanent like the
astral rows: the Rust port refuses a document nested past 127 levels with
the engine's `cancel`, through a parse guard of its own that counts every
container the value sits in -- the inline tables and arrays jsonic's guard
counted, and the tables a dotted key or a header nests through, which it
never saw (tabnas/toml#78) -- where TypeScript and Go parse it. The `ts`
and `go` cells hold the 128-level value, which is why those two rows are
long. The exact boundaries are pinned in `rs/tests/toml_test.rs`; the rows
are the shared record that the other two ports do not refuse them. Do not
delete them on a sweep.

Another class, the **position of a key conflict**, closed on 2026-10-03.
TypeScript answered `1:1` for a header's conflict, raising on `ctx.t0`
after its engine had emptied that slot for the action, where Go and Rust
pointed at the key being redefined. `ts/src/toml.ts` raises on the
matched key token, `r.o0`, now, so every port points at the key, and the
row was deleted when its TypeScript cell went red. The positions are held
by each port's own key-conflict test instead: `key-conflict-is-diagnosed`
in `ts/test/toml.test.ts`, `go/key_conflict_test.go` and
`key_conflicts_are_diagnosed` in `rs/tests/toml_test.rs`.

One difference that belongs in the register cannot be written into it. A
lone surrogate (`a = "\\ud801"`) survives in a JavaScript string and folds
to U+FFFD in Go and Rust, whose characters are Unicode scalar values. The
cells are JSON, and the JSON decoders in two of the three halves fold a
lone surrogate while reading the `ts` cell itself, so all three cells
compare equal and the row asserts nothing. It stays in prose, in
`parser/DIVERGENCE.md` and `rs/README.md`, until the cell vocabulary can
carry it.

Every half of the register compares its own cell against **every** other
runtime column. Reading one other column made a row that only `rust`
disagrees on read as vacuous, so the class above could not be written down.

The astral rows started as four rows of **audit P5**, Go advancing the
error column in *bytes*. That defect is repaired (#51), so the two BMP
rows went; the two astral rows moved with it and only the byte half of
their gap closed, so they were re-attributed rather than deleted. A row
whose number changes is not automatically a row that has served its
purpose.

**Measure against the published releases.** Every suite, CI's included,
runs against the releases that `go/go.mod`, `rs/Cargo.lock` and a fresh
install of `ts/package.json` resolve, from the registries: the shared
`polyglot-ci` workflow clones and links no other repository (admin
ADR-34). Until 10 December 2026 it cloned each `tabnas` dependency and
wired a `go work use` / npm symlink over it, so the suites ran against
`parser`'s `main`, and the measurements recorded before then were taken
against sibling checkouts. A number measured against a checkout that
`admin/scripts/link.sh` wired in is for local work only.

This repo had **never been probed cross-runtime** beyond its fixtures: the
fleet probe assumed one Go plugin surface and this repo exports the other,
so it failed to compile and reported "COULD NOT RUN". These are the first
such measurements it has.

The runners are local for now; `tabnas/support#14` makes the mechanism
shared, and the vocabulary here is the one it standardises.

## Who runs what

- TypeScript: `ts/test/toml-tsv.test.ts` — `makeRunner(...).dir(...)`.
- Go: `go/toml_tsv_test.go` — `support.Runner{...}.Dir(t, dir)`.
- Rust: `rs/tests/parity_test.rs` — `Runner::new(...).dir(...)`.

Fixtures are discovered by **listing the directory**, so a new `.tsv` runs
in every runtime at once. They used to be named in a list per runtime, and
a fixture wired into one runtime only would have proved nothing.

An `ERROR:` row pins the error **code** in every runtime, with no allowances.
Go used to accept any rejection, which hid a divergence on `"unterminated`:
`unexpected` in TypeScript, `unterminated_string` in Go. Tightening the
comparison surfaced it; running it down showed TypeScript's string matcher
returning a valid token for an unterminated string — so the `unexpected` came
from the grammar tripping over the one leftover character, not from any
diagnosis, and where nothing was left over malformed TOML parsed silently.
TypeScript is fixed; every runtime answers `unterminated_string`.

## The conformance counts — `test/conformance.tsv`

Also separate from `spec/`, and read by every runtime's half of the
BurntSushi/toml-test harness: `ts/test/toml.test.ts`,
`go/toml_valid_test.go` and `rs/tests/toml_valid_test.rs`. One row per
runtime, and the numbers are **exact, not floors**, for the reasons that
file's own header gives. The `rust` row reproduces the `ts` row.

## Rules

- Prefer adding a fixture here over a one-off in-language assertion when a
  case is expressible as input → output. That is what keeps the runtimes
  honest against each other.
- TypeScript is canonical. If the runtimes disagree, the TS behaviour is
  the expected value — unless another port has exposed a genuine TS defect, or the
  difference is one of the intentional divergences the root `AGENTS.md`
  records, which stay out of these shared fixtures.
- A new fixture must pass in EVERY runtime before it counts:
  `go test ./...` from `go/`, `cargo test --all-targets` from `rs/`, and
  **`npm run build && npm test`** from `ts/`. Plain `npm test` runs the
  previously compiled `dist-test/`, so it can pass without ever loading a
  newly added fixture.
