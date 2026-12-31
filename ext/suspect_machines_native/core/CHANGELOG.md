# Changelog

## [0.7.1](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.7.0...suspect-machines-v0.7.1) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([64a793a](https://github.com/seuros/suspect_machines/commit/64a793a2457afefab2b0b2b17943c3c6d066a6f9))

## [0.7.0](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.6.0...suspect-machines-v0.7.0) (2026-11-17)


### Features

* const Roster::new and displayable ConfigError ([aa41995](https://github.com/seuros/suspect_machines/commit/aa41995b34dcbc63719e630324f4f41f9e145e89))

## [0.6.0](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.5.1...suspect-machines-v0.6.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* scan names warm-up peers silent past a ceiling

### Features

* scan names warm-up peers silent past a ceiling ([612018f](https://github.com/seuros/suspect_machines/commit/612018f2ca946205ebbc9cff82951ef8350f8d89))

## [0.5.1](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.5.0...suspect-machines-v0.5.1) (2026-11-16)


### Bug Fixes

* revalidate Config#with_acceptable_pause through the core ([52ce530](https://github.com/seuros/suspect_machines/commit/52ce5309b1ffec9922b2e1ca3720f6090637bb96))

## [0.5.0](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.4.0...suspect-machines-v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2: exact readers, symbols! tables, struct-only field reads

### Features

* adopt matryona-machines 0.2: exact readers, symbols! tables, struct-only field reads ([180ab6b](https://github.com/seuros/suspect_machines/commit/180ab6bd465bf6b05cf076c732d036a0ef26045c))

## [0.4.0](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.3.0...suspect-machines-v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* core-validated sealed values, private Normal/Statistics/Suspect/Scan fields, Scan#suspects, clone-then-keep heartbeat

### Features

* core-validated sealed values, private Normal/Statistics/Suspect/Scan fields, Scan#suspects, clone-then-keep heartbeat ([e155c5f](https://github.com/seuros/suspect_machines/commit/e155c5f59aa257252775378d9763bd676a669ed9))

## [0.3.0](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.2.0...suspect-machines-v0.3.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats, Ruby mirrors the core. No compatibility aliases. Refusal::Duplicate is renamed SameInstant; Roster::forget returns Forgetting.

### Features

* Forgetting outcome, SameInstant refusal, Ruby Config, Detector and scan mirror the core ([c936cbe](https://github.com/seuros/suspect_machines/commit/c936cbe6840e915099cacf4589824c9e829d784c))

## [0.2.0](https://github.com/seuros/suspect_machines/compare/suspect-machines-v0.1.0...suspect-machines-v0.2.0) (2026-11-12)


### Features

* initial extraction ([9ae1485](https://github.com/seuros/suspect_machines/commit/9ae1485a042ea92dbdb26c143f19c40797247327))
