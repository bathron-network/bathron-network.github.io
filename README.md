# BATHRON documentation

This repository contains the public explanation of BATHRON and its N engine.
The specification defines rules; these pages explain them through section references.

- [Project introduction](https://github.com/bathron-network/n-spec)
- [Project status and evidence](https://github.com/bathron-network/n-spec#project-status)
- [Documentation](https://bathron.org/docs/overview.html)
- [Normative specification](https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/README.md)
- [Application specification](https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/app/APP-SPEC-v1-draft.md#04-vocabulaire-et-identifiants-gelés)

Edit the book in [docs/src](docs/src/), following [STYLE v4](docs/STYLE.md).
The homepage source is [index.html](index.html). The site is maintained in English
only; visitors can use their browser’s automatic translation. Legacy translated
homepage URLs redirect to the homepage.

Build and check locally with the pinned mdBook executable available:

```sh
bash i18n/ci-check.sh
bash tools/docs-check.sh --offline
```

See [the checks guide](tools/README.md) for source verification and publication checks.
The single normative revision is recorded in [docs/NSPEC_REF](docs/NSPEC_REF);
every normative URL uses that revision. The checks reject an unresolved reference.

The deployment workflow runs the same documentation and English-only gates as
pull-request validation, before assembling the site. The generated book is not
committed; legacy homepage redirects are versioned.
