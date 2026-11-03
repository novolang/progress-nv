# Changelog

All notable changes to progress-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-10-11

Every body. `stability = "experimental"`, the `novo` floor at the
release this was verified against (`>= 0.20.2`), and the interface
release's `todo()` tails gone without a trace: no signature, no effect
row and no refusal message moved.

The bodies were written against the interface release's own suites
(`tests/*_tests.nv`, 61 cases), with the release stamp removed and no
assertion changed in meaning — the ten `redundant-bool` rewrites are
`### Changed` below. `tests/progress_nv_edge_tests.nv` (31 cases) closes
what those suites do not reach — a wide label, a combining mark, an
escape sequence, a terminal narrower than the template's fixed fields, a
spinner's percentage, a plain and a silent display, a state with no
samples at all, and a writer that refuses.

### Added

- `progstate` — the sample trail (`recorded` keeps the last `window`
  samples), the smoothed rate as the weighted mean of the intervals,
  and the ETA in both forms.
- `progtmpl` — the parser with an offset in every refusal and a
  suggestion for a name that is a near miss, the width solving in
  `render_into` and `fit_to`, the three formatters and the two width
  rules.
- `progstyle` — the partial-cell fill, the spinner frames as a function
  of the instant, and the ASCII substitutions for the two end frames.
- `progdraw` — the tick and milestone policies, the four writers, and
  the erase/finish frames composed at `[]` so that only the write is
  `[e]`.
- `progmulti` — the cursor arithmetic (`drawn` is what the next frame
  moves up over), the plain form, and the four writers.
- `tests/progress_nv_edge_tests.nv` — the supplementary suite. One case
  builds a `ProgState` literal without the module name in front, because
  a qualified struct literal is a parse error (`bugs/language/`
  `a-qualified-struct-literal-is-a-parse-error`); the site carries the
  same note.

### Known

- **A message carrying colour codes is measured by what it prints.**
  Every width in this package goes through
  `textwrap.WrapWidth` → `uwidth`, and the rule handed to it drops
  escape sequences, so a coloured line is padded by its cells and not by
  its bytes — the short-by-nine-bytes defect a bar that padded by length
  would have. A test asserts the coloured line is the plain line
  character for character once the escapes are stripped.
- **A terminal narrower than the template's fixed fields** gets a line
  cut to the width: the excess comes out of the fields themselves, since
  a line wider than the terminal wraps and a wrapped line is a multi-bar
  that walks up the screen. Eighteen cells of fields in a terminal of
  eight is what the edge suite asserts, and it is the shape that made
  `render_into` grow its clamp.
- **A retired line's text is not written again.** `retire_finished`
  removes the finished lines from `lines` and counts them in `retired`,
  which `height` adds back so the frame after the retirement still moves
  over the rows the previous one wrote; but the published `ProgMulti`
  holds a count and no text, so a later `draw_all_to` cannot re-emit a
  retired line. In `ProgPlain` the milestone line was already written,
  which is where the "a hundred downloads are a hundred lines" reading
  holds.
- **A `{name:width}` suffix is parsed for every field and read by one.**
  `{pad:N}` is N spaces; on any other field the suffix is accepted and
  ignored, because a width on `{msg}` would have to mean "cut to N" or
  "pad to N" and the flexible field already answers both.
- **The template's counts carry no thousands separators.** `format_count`
  and `format_rate` group them (`1,024 rows`), and `{pos}/{len}` does
  not, deliberately: a field that gains a cell the moment a run passes a
  thousand is a line that changes width in the middle of the run. The
  two names are for the two uses.
- **A template with no flexible field renders narrower than the
  terminal**, at its fields' own width — `{pos_of_len} ({percent}%)` is
  fourteen cells at any width. `flexible_width` still answers what the
  flexible field would have had; there is no field to take it, and
  `render` does not invent one.
- **A plain multi line is the template's own render**, so two bars in a
  log are told apart by the message field. Every template this package
  publishes carries `{msg}`; a caller who parses a template without it
  gets lines that do not say which bar they belong to.
- **Three lines are excused rather than covered**, each with its reason
  at the site: the zero-weight-sum branch of `decayed_rate` and the
  empty-trail guard of `rate_samples`, both of which only their own
  caller's two-sample guard can reach, and the non-TTY guard of
  `progmulti.erased_into`, which both of its callers have already
  answered the mode for. Every other instrumented line under `src/` is
  covered by a suite.

### Changed

- **`progmulti.add`'s doc said "Answers the index"** and
  `retire_finished`'s said the retired lines "are written once by the
  next `draw_all_to`". Neither matches the published signature
  (`add` answers a `ProgMulti`) or a value that holds no retired text;
  both sentences were rewritten to what the implementation does. No
  assertion was touched — the oracle suite's own
  `test_a_bar_is_added_and_addressed_by_index` is what settled `add`.
- **Ten `== false` predicates in the five oracle suites** are now `not`
  (`novo.lint`'s `redundant-bool`). The sites are pre-existing — all ten
  are in the interface release — and the rewrite leaves every predicate
  identical; `novo.lint` answers 0 findings for each suite since.
- **Three unreachable branches were removed rather than excused**:
  `progtmpl.truncate_to` (a fast path whose only caller had already
  returned), the dead arm and the `tokens_text` indirection in
  `flexible_text`, and the redundant window guard in
  `progstate.smoothed_rate`.

This release requires novo 0.23.0 or later.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- humantime-nv: `^0.0.1` to `^0.1.0`.
- unicode-nv: `^0.0.1` to `^0.1.3`.
- textwrap-nv: `^0.0.1` to `^0.1.2`.
- ansi-nv: `^0.0.1` to `^0.2.2`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `progstate` — `ProgUnit`, `ProgPhase`, `ProgSmoothing`, `ProgSample`
  and `ProgState`; `start`, `start_spinner`, `advance`,
  `set_position`, `finish`, `abandon` and the builders; and the
  measurements `fraction`, `remaining`, `elapsed`, `rate`, `mean_rate`,
  `eta`, `eta_at`, `has_eta`, `eta_duration`, `elapsed_duration`. Every
  function `[]`.
- `progtmpl` — `ProgToken`, `ProgTemplate`, `ProgTmplError` and
  `impl Error for ProgTmplError`; `parse` with an offset in every
  refusal; the three default templates including the one
  `novo pkg add` would use; `render_into`, `render`, `render_token`;
  the layout measurements `fixed_width` and `flexible_width`; the
  shared `width_rule` / `width_rule_cjk`; and the three formatters.
- `progstyle` — `ProgStyle`; `style`, `ascii`, `spinner_only` and the
  builders; `bar`, `bar_into`, `filled_parts`; and `spinner_frame`,
  which is a function of the instant rather than of a counter.
- `progdraw` — `ProgMode`, `ProgTerm` and `ProgTick`; the terminal and
  tick constructors; `should_redraw` and `milestone_due` at `[]`;
  `frame_into` and `clear_into` at `[]`; `draw_to`, `draw_if_due`,
  `finish_to` and `clear_to` at `[e]`; and `now()` at `[time]`.
- `progmulti` — `ProgLine` and `ProgMulti`; `of`, `add`, `add_with`,
  `update`, `line`, `line_count`, `retire_finished`, `all_done`,
  `height`; `move_up_into` and `frame_all_into` at `[]`; and
  `draw_all_to`, `draw_all_if_due`, `finish_all_to`, `clear_all_to` at
  `[e]`.

### Known

- **The instant is an argument.** Nothing in `progstate`, `progtmpl`,
  `progstyle` or the `*_into` functions reads a clock, so "after 30
  seconds and 300 of 1000 items the estimate is 70 seconds" is an
  assertion rather than a wait.
- **The writer is an argument, and effect-polymorphic**
  (`fn draw_to<W: Write[e]>(…) [e]`), so a draw costs what the caller's
  writer costs — `[io]` for stderr, nothing for a `Buffer`.
- **The terminal width is an argument.** This package asks the terminal
  nothing; a library that queried it would be `[io]` everywhere,
  untestable, and wrong inside a pipe.
- **`progdraw.now()` is the only `[time]` function**, and the only
  reason the layer is `host` rather than `core`. Not split, because a
  bar with no way to ask the time is one every caller would have to
  complete themselves.
- **`now()` is wall time, not monotonic**, because `std.time` publishes
  no monotonic clock; `elapsed` clamps at zero rather than reporting a
  negative.
- **`eta_duration` answers `HtDuration` and not `?HtDuration`.** A
  `@value` struct cannot be an optional payload (E2015), so `eta`
  carries the `None` and `has_eta` is the predicate.
- **A non-TTY writer gets milestones**, and in `ProgPlain`
  `novo pkg add` would write exactly the line it writes today.
- **The width is cells**, through unicode-nv into textwrap-nv's
  `WrapWidth` — the same rule table-nv uses.
- **The multi-bar's height is a value the caller carries.** There is no
  hidden state, so `draw_all_to` answers the new display and the caller
  keeps it.
- **Four `core` dependencies**: humantime-nv, unicode-nv, textwrap-nv,
  ansi-nv. No device claim: this is a terminal package.
