# How Detection Works

Two pipelines. Text scoring is the old one and still runs on every prompt and output. Provenance checking is the 3.x one and runs on every tool call.

## Text scoring

1. **Resolve input.** A string, or a chat transcript where only untrusted roles (`user`, `tool`, `function`) are scored by default.
2. **Normalise.** NFKC, strip invisible and bidi characters and Unicode tags, fold fullwidth, collapse whitespace; then decode percent and base64 encodings in passes; then fold homoglyphs; then lowercase. The order matters: decoding must run before homoglyph folding or it corrupts the encoded bytes. An index map back to the original string lets `stripPrompt` cut the original text.
3. **Score.** Every rule runs as a global, case-insensitive regex against the normalised text. First hit of a rule counts its full weight; repeats of the same rule count a quarter, so long benign text cannot accumulate its way to a block. Allowlists remove spans and rule ids before scoring. `normalizedScore = round(100 × (1 − e^(−raw/15)))`.
4. **Verdict.** `block` needs the score at or above the threshold (35 for input, 40 for output) and either one non-low-precision match or two distinct categories. A lone low-precision rule can only `flag`. `isMalicious` is exactly `action === 'block'`.
5. **Optional classifier.** With `ml: 'escalate'` the embedded n-gram model scores the same normalised text and can raise an allow or flag to block; it never lowers a verdict. It is off by default for the reasons in [[Benchmark]].

Output scanning skips homoglyph folding on purpose: folding digits to letters would destroy the SSN, card and API-key patterns it looks for.

## Provenance checking

Tool results are registered as untrusted sources with their identifiers (URLs, hosts, emails, paths, IPs, long tokens) and word and character shingles. Destinations the user names are trusted. When the model proposes a tool call, each argument leaf is compared against every source: exact substring, identifier equality, or shingle containment. The tool's sink class and the resulting flows go through the policy list, and the most severe verdict wins. Details, defaults and limits are in [[Tool-Call Guard]].

## Fail-closed

If any step throws, the verdict is `block` with a synthetic `internal-error` match. See [[Security Posture]].
