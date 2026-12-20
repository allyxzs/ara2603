# Contributing to ARA 2603 · Seasons Chronicler · Mountains

Thank you for helping this local-first, trilingual earth and climate agent grow. Contributions in English, Portuguese, or Spanish are all welcome.

## How to contribute

1. Open an issue describing the change, bug, or translation improvement before large work, so effort is not duplicated.
2. Fork the repository and create a short-lived branch from `main`.
3. Make the smallest change that solves the problem. Keep `index.html` self-contained: no build step, no external fonts, trackers, or network calls.
4. Update documentation and the changelog when behaviour or wording changes.
5. Run the test suite (below) and open a pull request explaining what changed and how you verified it.

## Running the tests

The tests are a dependency-free Node script. With Node 20 or newer:

```bash
node tests/run.mjs
```

They check that the page carries the agent identity, the three languages, the interactive tool, local-storage notes, and that the repository files (READMEs, changelog, license, banner, tests) are present. CI runs the same command on every push and pull request; a green local run should mean a green CI run.

## Trilingual parity (EN / PT / ES)

- Every user-facing string must exist in English, Portuguese (pt-BR), and Spanish.
- Keep `README.md`, `README.pt-BR.md`, and `README.es.md` describing the same features in the same order.
- `docs/guide.md` keeps full EN/PT/ES sections; `examples/scenarios.md` keeps English scenarios with PT/ES summaries.
- Seasonal terms (snowline, phenology, leaf colour) need consistent translation — flag uncertain terms in the pull request.
- If you can only write one language, say so in the pull request. Never machine-translate silently without flagging it for review.

## Local-first principles

- **Offline by default:** the page must work from a local file with no network.
- **Data stays on the device:** the chronicle lives in browser local storage only; no accounts, analytics, advertising cookies, or uploads.
- **No dependencies:** plain HTML, CSS, and JavaScript; Node only for tests.
- **Honest limits:** a personal chronicle is a learning record, not a climate dataset; never present single-season observations as climate conclusions.
- **Accessible and lightweight:** semantic markup, keyboard-friendly controls, and respect for reduced-motion and small screens.

## Reporting problems

Include your browser, language setting, and the exact steps that reproduce the issue. For seasonal or climate wording, quote the sentence you believe is wrong and suggest a correction with a source.
