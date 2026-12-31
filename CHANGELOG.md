# Changelog

## [0.5.0](https://github.com/state-machines/state_machines-yard/compare/v0.4.0...v0.5.0) (2026-12-31)


### Features

* document the event arguments of the event queries ([#16](https://github.com/state-machines/state_machines-yard/issues/16)) ([6c7d20e](https://github.com/state-machines/state_machines-yard/commit/6c7d20e205553d89cca60e34e824b262c561168e))

## [0.4.0](https://github.com/state-machines/state_machines-yard/compare/v0.3.0...v0.4.0) (2026-11-17)


### Features

* list a transition's own callbacks where the core runs them ([f63e27b](https://github.com/state-machines/state_machines-yard/commit/f63e27b6fcae11bac31356971addb65453cc147a))
* require state_machines-diagram 0.4.0 for transition callbacks ([0d72dc4](https://github.com/state-machines/state_machines-yard/commit/0d72dc40ea5a7d46a02bc428e4360ca1f66877f0))


### Bug Fixes

* document no callback method for do: nil or &nil ([b1d4e32](https://github.com/state-machines/state_machines-yard/commit/b1d4e3228145172268eaeb0083e53ec9909053f0))
* document transitions declared in a state's block ([71951c6](https://github.com/state-machines/state_machines-yard/commit/71951c67654d6720818e05b00df55a78812fd582))
* leave out a callback whose block argument has no to_proc ([e1b5d12](https://github.com/state-machines/state_machines-yard/commit/e1b5d12c05c78546ab8f0892db0cb700f71128f0))
* read a call whole when YARD's parser cuts its last argument ([a8ee0ed](https://github.com/state-machines/state_machines-yard/commit/a8ee0edd69878e6406bdecb02da322b023f243ae))
* read a callback method through parentheses and refuse every non-method ([0d5f024](https://github.com/state-machines/state_machines-yard/commit/0d5f024f11c0db7cd7db24264b9453d5448213a6))
* read a transition's before:/around:/after: as the methods they are ([482a37f](https://github.com/state-machines/state_machines-yard/commit/482a37fe78677afbede4189c3736211fb2a1f7ab))

## [0.3.0](https://github.com/state-machines/state_machines-yard/compare/v0.2.0...v0.3.0) (2026-11-17)


### Features

* document each event's transitions, guards and callbacks as text ([d79a9a1](https://github.com/state-machines/state_machines-yard/commit/d79a9a117b380183301659221bcc8664c451c021))
* document the guards and options the DSL declares ([75c2603](https://github.com/state-machines/state_machines-yard/commit/75c26039e59d00b61cfa12bf7524acdabfab3481))
* document transition callbacks ([3bb2645](https://github.com/state-machines/state_machines-yard/commit/3bb264539d585a49fadeaab663ba18b62bb06a04))


### Bug Fixes

* a code condition is never evaluated as a String condition ([47d25d6](https://github.com/state-machines/state_machines-yard/commit/47d25d688bdf80a6a61409a2d7eb1af84aa2d828))
* a documented machine is owned by a class named as the documented one ([82e8e5c](https://github.com/state-machines/state_machines-yard/commit/82e8e5ca9a6695adaf33a0dbb34e1e49b0ec881a))
* a reopened machine never publishes its earlier diagram ([1edc9b8](https://github.com/state-machines/state_machines-yard/commit/1edc9b87980d1202c72671deeb7c4494761bc557))
* code-valued state options and numeric names are documented as written ([d7a2c4b](https://github.com/state-machines/state_machines-yard/commit/d7a2c4b976b3cf5fd46258e9602660402e1a25f2))
* key documented machines by their fully qualified namespace ([5bf46b0](https://github.com/state-machines/state_machines-yard/commit/5bf46b095a91e9293cbdec8ae269bf8e16096aba))
* read callbacks through Callback#callables; require state_machines 0.303.0 ([8bd5e0d](https://github.com/state-machines/state_machines-yard/commit/8bd5e0db24a92e056fd53bf915c2d41dbb12f158))
* release-please bumps the gem version ([1115494](https://github.com/state-machines/state_machines-yard/commit/1115494011bf37913c7d5ff123a70b6e4f657dc6))
* reopened and inherited machines are documented as the core builds them ([84ac0ee](https://github.com/state-machines/state_machines-yard/commit/84ac0ee8d60e21cea536121af353a0b84a05ab2a))
* run RuboCop in the default task ([f5827cf](https://github.com/state-machines/state_machines-yard/commit/f5827cfb471d8ff14848fc562c3b94780226bf06))
* the Events text lists callbacks in the order the core runs them ([e568c5f](https://github.com/state-machines/state_machines-yard/commit/e568c5f9a0c665eba8b86d72fdaff423bc0a0496))

## [0.2.0](https://github.com/state-machines/state_machines-yard/compare/v0.1.0...v0.2.0) (2026-10-18)


### Features

* configurable renderer for yard diagrams ([3268679](https://github.com/state-machines/state_machines-yard/commit/326867993c1982bfc9fe2ccf406d6f3669f4608e))
* run tests with padded_cell on CRuby ([#13](https://github.com/state-machines/state_machines-yard/issues/13)) ([1b9201c](https://github.com/state-machines/state_machines-yard/commit/1b9201c114a1f8d28988430069527f1f7d1236dd))


### Bug Fixes

* require state_machines-mermaid ([eea3f26](https://github.com/state-machines/state_machines-yard/commit/eea3f26d8a53689ad184cfc4fe201fa6406c9c05))

## 0.1.0 (2025-03-18)


### Features

* add tests ([37d6f34](https://github.com/state-machines/state_machines-yard/commit/37d6f3482d98222dfbb4940cf1f2ba846d95ca5f))
