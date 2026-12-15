# VAID / argentum-core — reproduction record (not an independent verifier)

This records [giskard09/argentum-core](https://github.com/giskard09/argentum-core)'s
two runs of VAID's A2A extension test vectors. It is kept honestly thin
because the underlying claim is more limited than "argentum-core verified
VAID": **argentum-core has no VAID verifier of its own.** Both runs
installed and called `vaid-a2a`'s own reference verifier
(`pip install vaid-a2a`, then `main`), not a second, independently written
implementation.

## What this is, and isn't

- **Is**: a reproduction of VAID's reference verifier's own results, run
  from argentum-core's side, on two vector sets (12 vectors, then 14).
- **Isn't**: an independent implementation, a second verifier agreeing
  with VAID, or evidence that a clean-room reading of the spec reaches the
  same verdicts. giskard09 corrected this distinction themselves after
  the initial report read as if it were independent:

  > "both runs ... ran the vaid-a2a **reference verifier itself**, not a
  > separate implementation — argentum-core has no VAID verifier of its
  > own"
  — [a2aproject/A2A#2028, issuecomment-6896207423](https://github.com/a2aproject/A2A/issues/2028#issuecomment-6896207423)

This repository exists to carry that correction forward accurately. The
vectors' own README (included below) tracks the same distinction: "a row
that runs the reference verifier itself is a reproduction of the
reference run, and is labelled as such."

## Result

- First run: 12/12 (`vaid-a2a` 0.1.1, `pip install vaid-a2a`) — [issuecomment-6123679775](https://github.com/a2aproject/A2A/issues/2028#issuecomment-6123679775)
- Second run: 14/14, all verdicts and error codes matching (`vaid-a2a`
  `main` / 0.2.0, after vectors 13-14 were added) — [issuecomment-6125938510](https://github.com/a2aproject/A2A/issues/2028#issuecomment-6125938510)

Both are reproductions of VAID's own reference verifier output, not a
second check of it.

## Contents

- [`extension.md`](extension.md) — the VAID A2A extension specification
  (`docs/a2a/v1/extension.md`) the vectors below test against.
- [`vectors/`](vectors/) — the 14 vectors covered by the second run
  (`01`-`14`), their generator, and the vectors' own `README.md`.

## Links

- argentum-core: [github.com/giskard09/argentum-core](https://github.com/giskard09/argentum-core)
- Correction thread: [a2aproject/A2A#2028](https://github.com/a2aproject/A2A/issues/2028)
- The VAID standard: [github.com/solara-associates/vaid](https://github.com/solara-associates/vaid)

## License

Apache-2.0, matching the VAID repository. See [`LICENSE`](LICENSE).
