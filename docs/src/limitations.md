# Known limitations

> **Sources:** [Project status and evidence](https://github.com/bathron-network/n-spec#project-status), [n-spec public README][nsreadme], [WHY-N §1][w1], [§4][w4], [§9][w9], [N-SPEC v0.7 §14.2][n142], [§15.8][n158], [§12.11][n1211], and [APP-SPEC v1 draft status][appstatus].
> This page explains the limits of the cited specification revision; current project status is maintained on GitHub.

## Network and implementation

For network availability, implementation status and published releases, read [project status and evidence](https://github.com/bathron-network/n-spec#project-status).

The [project introduction](https://github.com/bathron-network/n-spec) identifies the public repositories and their roles.

## Application and qualification

The cited APP-SPEC revision is a draft and authorises no genesis. Reserved or unpublished provisions are not available implementation rules. Read its stated scope before using an application rule. [APP-SPEC v1 draft status][appstatus]; [application identifier reservations][pid]

The cited specification distinguishes architectural freeze from qualification. Its qualification requirements define the evidence needed to assess the implementation and its assumptions. [WHY-N §9][w9] Current decisions and supporting evidence belong in [project status](https://github.com/bathron-network/n-spec#project-status).

Internal tests and AI-model reviews do not constitute an external audit. Read [project status and evidence](https://github.com/bathron-network/n-spec#project-status) for audit reports and the applicable review gates.

## Initial production and exposure

Producers are managed by the project at startup. In that initial phase, no bound β < 1 on adversarial production weight is defensible: a burn has a cost, but it bounds neither concentration, key rental, corruption, coercion nor attrition. N makes quantitative claims only inside its published domain H_N, which assumes a bound on adversarial weight; this initial arrangement cannot substantiate that assumption. [WHY-N §1][w1]; [n-spec public README][nsreadme]

Real external exposure is zero at bootstrap. Any later exposure limit requires an applicable, published risk bound, and deliveries affected by the same reorganisation must be considered together. [N-SPEC v0.7 §14.2][n142], [§15.8][n158]

## Authenticated origin

Initialisation depends on a signed `BOOTSTRAP` package authenticated by a 3-of-4 release-key threshold. This is weak subjectivity: a new or long-absent node needs a recent authenticated origin before the published registry-agreement claim applies. An origin has no fork-choice power over a synchronised node. [WHY-N §4][w4]; [N-SPEC v0.7 §12.11][n1211]

## Language of the specification

The normative N specification is in French. These English pages explain it; they do not replace the normative text. The application draft is also in French. [n-spec public README][nsreadme]

## See also

[Network status](status.md), [How this project is built](how-this-project-is-built.md), [Where trust lives](trust.md), and [Depth and statuses](depth.md).

[w1]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/docs/WHY-N.md#1-what-was-abandoned-and-why

[w4]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/docs/WHY-N.md#4-weak-subjectivity

[w9]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/docs/WHY-N.md#9-qualification-reserves-qr-1--qr-10

[n142]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/spec/N-SPEC-v0.7.md#142-livraison

[n158]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/spec/N-SPEC-v0.7.md#158-exposition

[n1211]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/spec/N-SPEC-v0.7.md#1211-politique-release

[nsreadme]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/README.md

[appstatus]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/app/APP-SPEC-v1-draft.md#statut-et-portée

[pid]: https://github.com/bathron-network/n-spec/blob/eeef958381eaea23d7baf9d75fdb2a60c227f176/app/APP-SPEC-v1-draft.md#id-identifiant-applicatif-application_spec_id
