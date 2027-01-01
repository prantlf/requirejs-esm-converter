# Changes

## [3.1.0](https://github.com/prantlf/requirejs-esm-converter/compare/v3.0.0...v3.1.0) (2027-01-01)

### Features

* Upgrade dependencies ([fb3bd2d](https://github.com/prantlf/requirejs-esm-converter/commit/fb3bd2d7762519843a087546838bb680062e4d8d))

### Bug Fixes

* Add missing bin script ([6b13786](https://github.com/prantlf/requirejs-esm-converter/commit/6b137868956ea71702755878279ccf407c7e09b9))

## [3.0.0](https://github.com/prantlf/requirejs-esm-converter/compare/v2.2.0...v3.0.0) (2026-10-24)

### Chores

* Upgrade, convert to ESM ([85cf045](https://github.com/prantlf/requirejs-esm-converter/commit/85cf045e3d86f420e4755c1d7c5eddd3065ca82a))

### BREAKING CHANGES

Exports are now divided to ESM and CJS. This remains
from the previous version and thus it shouldn't break anything.
Nevertheless, it needs to be tested. The scripts in the bin directory
are ESM now and need Node.js 22 or newer. This shouldn't be a problem
today either.

## [2.2.0](https://github.com/prantlf/requirejs-esm-converter/compare/v2.1.0...v2.2.0) (2026-05-03)

### Features

* Upgrade dependencies ([787fcaa](https://github.com/prantlf/requirejs-esm-converter/commit/787fcaab66697b084b83ff4d874dd84e98168716))

## [2.1.0](https://github.com/prantlf/requirejs-esm-converter/compare/v2.0.0...v2.1.0) (2025-12-07)

### Features

* Upgrade dependencies ([9ecae88](https://github.com/prantlf/requirejs-esm-converter/commit/9ecae88b372c68ce8d2431f1de19af57dc199882))

## [2.0.0](https://github.com/prantlf/requirejs-esm-converter/compare/v1.3.0...v2.0.0) (2025-11-09)

### Features

* Remove "use strict" from the output ESM source ([954cd92](https://github.com/prantlf/requirejs-esm-converter/commit/954cd92cadf265e30c1ee5a09223ea56a3c892bd))

### BREAKING CHANGES

Removing of the `"use strict"` statement was documented, but not implemented. Fixing it now could be seen as a breaking change.

## [1.3.0](https://github.com/prantlf/requirejs-esm-converter/compare/v1.2.0...v1.3.0) (2025-05-14)

### Features

* Upgrade dependencies ([615c812](https://github.com/prantlf/requirejs-esm-converter/commit/615c8125ea174ec96a997c609fec53a27b197588))

## [1.2.0](https://github.com/prantlf/requirejs-esm-converter/compare/v1.1.0...v1.2.0) (2024-12-25)

### Features

* Upgrade dependencies ([7e05377](https://github.com/prantlf/requirejs-esm-converter/commit/7e053778ab86c3b7484d5eab6749da32f7b6f893))
* Support named modules and write import map ([9268a87](https://github.com/prantlf/requirejs-esm-converter/commit/9268a8767b2632653583359c76afa5da123527bc))

## [1.1.0](https://github.com/prantlf/requirejs-esm-converter/compare/v1.0.4...v1.1.0) (2024-07-27)

### Features

* Upgrade dependencies ([1624437](https://github.com/prantlf/requirejs-esm-converter/commit/1624437ce2f00b4a03a3e8d13433e7c1540b5844))

## [1.0.4](https://github.com/prantlf/requirejs-esm-converter/compare/v1.0.3...v1.0.4) (2023-05-05)

### Bug Fixes

* Upgrade dependencies ([292b93d](https://github.com/prantlf/requirejs-esm-converter/commit/292b93d9201a10e6d8439a42df4f74197e63aa40))

## [1.0.3](https://github.com/prantlf/requirejs-esm-converter/compare/v1.0.2...v1.0.3) (2022-08-28)

### Bug Fixes

* Upgrade runtime dependencies ([2af2ae0](https://github.com/prantlf/requirejs-esm-converter/commit/2af2ae0d12f7c73359bc376044a7b367b7929a68))

## [1.0.2](https://github.com/prantlf/requirejs-esm-converter/compare/v1.0.1...v1.0.2) (2022-05-09)

### Bug Fixes

* Preserve quotes in import source ([f904fbb](https://github.com/prantlf/requirejs-esm-converter/commit/f904fbb0ac4202ae78c1f4b839d20515ce3d1249))

## [1.0.1](https://github.com/prantlf/requirejs-esm-converter/compare/v1.0.0...v1.0.1) (2022-05-08)

### Bug Fixes

* Publish the command-line tool properly ([68a785e](https://github.com/prantlf/requirejs-esm-converter/commit/68a785e574816eed2025b7961c5e5bd4b8fa9824))

## [1.0.0](https://github.com/prantlf/requirejs-esm-converter/commits/v1.0.0) (2022-05-08)

Initial release.
