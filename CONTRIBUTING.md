# Contributing to ARA 2701 — Field Biologist · Birds

Thank you for helping this local-first, trilingual field-biology agent ask better questions about birds — and answer them honestly.

## Ways to contribute
- **Correct a fact:** cite primary literature, a reliable field guide or an authoritative dataset, and name the mechanism or trait that changes (flight, feeding, breeding, sensory ecology).
- **Add a fact, species or question:** prefer observable, non-invasive traits and state the hypothesis or protocol the addition enables. Flag anything that would need permits, ethics review or licensed handling — this project does not authorise those activities.
- **Improve wording:** clearer mechanism language, better local bird names, or a correction in EN, PT or ES.
- **Report a bug:** browser, language, search term or quiz step, expected versus actual. Never include precise nest, roost or colony locations.

## Run it locally
Open `index.html` in a modern browser. No build step, dependencies or server.

## Run the tests
```bash
node tests/run.mjs
```
Use Node 20, as CI does. Tests must pass before and after your change; when adding facts, species or questions, update test expectations in the same pull request so counts and language parity remain verified.

## i18n rules: EN/PT/ES parity
- Every user-visible string, field fact and quiz question exists in English, Portuguese and Spanish; no language falls back to another.
- Change all three versions in the same commit, keeping measurements, dates and species meaning identical while adapting local names naturally.
- Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes, and mirror `docs/guide.md` across its EN/PT/ES sections.
- Verify search finds each fact from trait vocabulary in every language.

## Local-first principles
- No accounts, tracking, analytics, network calls or external runtime assets.
- Preferences live only in `localStorage` under the `ara2701:` namespace; never store sensitive wildlife locations.
- The page must work offline from a single `index.html` and degrade gracefully without storage.
- Evidence over anecdote: label uncertainty, sample limits and alternative explanations in examples and guidance.

## Pull requests
One topic per pull request. Describe the field question or protocol improved, state your testing (`node tests/run.mjs` plus manual EN/PT/ES checks), and cite sources. Contributions are licensed under the repository's MIT license.
