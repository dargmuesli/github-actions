## [6.0.0-beta.12](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.11...6.0.0-beta.12) (2026-12-15)

### ⚠ BREAKING CHANGES

* **docker:** lint dockerfiles by default (#143)

### Features

* **docker:** lint dockerfiles by default ([#143](https://github.com/dargmuesli/github-actions/issues/143)) ([d18efb4](https://github.com/dargmuesli/github-actions/commit/d18efb426a93c32cf150a53b97450e7720fa1646))

## [6.0.0-beta.11](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.10...6.0.0-beta.11) (2026-12-15)

### Features

* **docker:** add dockerfile linting input ([#142](https://github.com/dargmuesli/github-actions/issues/142)) ([89a9b5f](https://github.com/dargmuesli/github-actions/commit/89a9b5fb3d4f2d91da71f829ff0c727877e37700))

### Bug Fixes

* **image-scan:** fail on digest lookup error ([#140](https://github.com/dargmuesli/github-actions/issues/140)) ([1b55495](https://github.com/dargmuesli/github-actions/commit/1b554953fc3a5a4a5d00a57653e17e2be35c9f13))

## [6.0.0-beta.10](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.9...6.0.0-beta.10) (2026-12-07)

### Bug Fixes

* **deploy:** drop pull request preview comment ([#138](https://github.com/dargmuesli/github-actions/issues/138)) ([6161319](https://github.com/dargmuesli/github-actions/commit/616131989a567b4087df48b6cd74e10bd1c67826))

## [6.0.0-beta.9](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.8...6.0.0-beta.9) (2026-12-07)

### ⚠ BREAKING CHANGES

* **deploy:** comment preview url on pull requests (#137)

### Features

* **deploy:** comment preview url on pull requests ([#137](https://github.com/dargmuesli/github-actions/issues/137)) ([14e179c](https://github.com/dargmuesli/github-actions/commit/14e179c7ace79db08829cc155a1ff7c15228001b))

## [6.0.0-beta.8](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.7...6.0.0-beta.8) (2026-12-07)

### Bug Fixes

* **docker:** always publish the major tag ([#133](https://github.com/dargmuesli/github-actions/issues/133)) ([def9dd2](https://github.com/dargmuesli/github-actions/commit/def9dd236bba5d3c74c975eaaf5f2acf3035a8b5))
* **release:** skip app token without private key ([#135](https://github.com/dargmuesli/github-actions/issues/135)) ([c3f6336](https://github.com/dargmuesli/github-actions/commit/c3f633697944e374fb6e057f192ed466d8aaf2bf))

## [6.0.0-beta.7](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.6...6.0.0-beta.7) (2026-11-27)

### Features

* **image-scan:** release when a base image rebuild fixes a vulnerability ([#126](https://github.com/dargmuesli/github-actions/issues/126)) ([17d462a](https://github.com/dargmuesli/github-actions/commit/17d462afc158ffc24a130841ead06fddb0ce5dfa))

### Bug Fixes

* **release-semantic:** fall back to the github token ([#130](https://github.com/dargmuesli/github-actions/issues/130)) ([62c3eb3](https://github.com/dargmuesli/github-actions/commit/62c3eb3390166b9eb7496702d846e623c4d4735d))

## [6.0.0-beta.6](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.5...6.0.0-beta.6) (2026-11-22)

### ⚠ BREAKING CHANGES

* **release-semantic:** rename COREPACK_ENABLED to SETUP_PACKAGE_MANAGER (#129)

### Features

* **release-semantic:** rename COREPACK_ENABLED to SETUP_PACKAGE_MANAGER ([#129](https://github.com/dargmuesli/github-actions/issues/129)) ([cd49ee4](https://github.com/dargmuesli/github-actions/commit/cd49ee436a95a97cd43baec385ce1aad5d41f9ab))

## [6.0.0-beta.5](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.4...6.0.0-beta.5) (2026-11-22)

### Features

* set up pnpm without corepack ([#127](https://github.com/dargmuesli/github-actions/issues/127)) ([6c9fe8c](https://github.com/dargmuesli/github-actions/commit/6c9fe8c046fcaf7fbf2ec551adc6ebb99fed45c7))

### Bug Fixes

* fall back to latest pnpm without a version pin ([#128](https://github.com/dargmuesli/github-actions/issues/128)) ([1f41211](https://github.com/dargmuesli/github-actions/commit/1f41211716ffccc5eb7d9d2f73719e2ca44cd23e))

## [6.0.0-beta.4](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.3...6.0.0-beta.4) (2026-11-17)

### Performance Improvements

* **docker:** skip the builder teardown on github-hosted runners ([#124](https://github.com/dargmuesli/github-actions/issues/124)) ([908aa50](https://github.com/dargmuesli/github-actions/commit/908aa50879707112ceaf6856260b2414656a639a))

## [6.0.0-beta.3](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.2...6.0.0-beta.3) (2026-11-07)

### ⚠ BREAKING CHANGES

* **docker:** always sign build provenance (#121)

### Features

* **docker:** always sign build provenance ([#121](https://github.com/dargmuesli/github-actions/issues/121)) ([fc02469](https://github.com/dargmuesli/github-actions/commit/fc0246957acece86ff38a4b6ba473929e662fcf6))

## [6.0.0-beta.2](https://github.com/dargmuesli/github-actions/compare/6.0.0-beta.1...6.0.0-beta.2) (2026-11-07)

### Features

* **docker:** add opt-in signed build provenance ([#117](https://github.com/dargmuesli/github-actions/issues/117)) ([941f9b6](https://github.com/dargmuesli/github-actions/commit/941f9b66749bf964f9065eb6c2a909fff519b2c1))
* **ghcr:** add cleanup workflow ([#115](https://github.com/dargmuesli/github-actions/issues/115)) ([8ec1c65](https://github.com/dargmuesli/github-actions/commit/8ec1c655559e3b3d2de738e95b6c1af50c0d68ba))

### Bug Fixes

* **ci-optimization:** replace node20 pr lookup action ([#113](https://github.com/dargmuesli/github-actions/issues/113)) ([eedec9a](https://github.com/dargmuesli/github-actions/commit/eedec9a8494f14979a5d72b12f5466e0c18e933a))
* **docker:** fetch lfs objects during checkout ([5a1dddc](https://github.com/dargmuesli/github-actions/commit/5a1dddc690401d5b086090d17956767d8bcc47f2))
* **release-semantic:** move comment ([79d80a1](https://github.com/dargmuesli/github-actions/commit/79d80a1d158d6c2c1a3c89cf3f433307bb6533da))
* **release-semantic:** pin conventional-changelog-conventionalcommits to v9 ([#110](https://github.com/dargmuesli/github-actions/issues/110)) ([9b9f0b5](https://github.com/dargmuesli/github-actions/commit/9b9f0b52c671d77ae4d0c6660f0e24d5bed7fcc4))
* schedule release ([02dd9bc](https://github.com/dargmuesli/github-actions/commit/02dd9bc7efa3b893afee905980ede94d2b1a0148))
* schedule release ([5a38a58](https://github.com/dargmuesli/github-actions/commit/5a38a58d668be31e9435beeb6d4bb5dabab735b8))
* schedule release ([8da9646](https://github.com/dargmuesli/github-actions/commit/8da9646b022af26f1cf46cf5d1bcc2167aaca672))
* schedule release ([cdc7ab9](https://github.com/dargmuesli/github-actions/commit/cdc7ab9f7cf05f9d712a93b4344d8368d585e996))
* schedule release ([120838f](https://github.com/dargmuesli/github-actions/commit/120838f32126edcc417a5207030ecb3fb1291377))
* schedule release ([624f3f3](https://github.com/dargmuesli/github-actions/commit/624f3f3b9819194e0a20695397905ddebd51cf80))
* schedule release ([3e7b485](https://github.com/dargmuesli/github-actions/commit/3e7b485f40ed8141f169f714118c0f7515c903b3))
* schedule release ([bcab221](https://github.com/dargmuesli/github-actions/commit/bcab221e2625532e0ddaf5c1f37ab316d3c5d9c4))
* schedule release ([361d73e](https://github.com/dargmuesli/github-actions/commit/361d73ed70f659a41d20354440cf8c27c819454f))
* schedule release ([380347b](https://github.com/dargmuesli/github-actions/commit/380347be49e19ea2b2a806c88dca106399d86c0d))

## [5.12.0](https://github.com/dargmuesli/github-actions/compare/5.11.4...5.12.0) (2026-12-15)

### Features

* **docker:** add dockerfile linting input ([#142](https://github.com/dargmuesli/github-actions/issues/142)) ([89a9b5f](https://github.com/dargmuesli/github-actions/commit/89a9b5fb3d4f2d91da71f829ff0c727877e37700))

## [5.11.4](https://github.com/dargmuesli/github-actions/compare/5.11.3...5.11.4) (2026-12-13)

### Bug Fixes

* **image-scan:** fail on digest lookup error ([#140](https://github.com/dargmuesli/github-actions/issues/140)) ([1b55495](https://github.com/dargmuesli/github-actions/commit/1b554953fc3a5a4a5d00a57653e17e2be35c9f13))

## [5.11.3](https://github.com/dargmuesli/github-actions/compare/5.11.2...5.11.3) (2026-12-07)

### Bug Fixes

* **release:** skip app token without private key ([#135](https://github.com/dargmuesli/github-actions/issues/135)) ([c3f6336](https://github.com/dargmuesli/github-actions/commit/c3f633697944e374fb6e057f192ed466d8aaf2bf))

## [5.11.2](https://github.com/dargmuesli/github-actions/compare/5.11.1...5.11.2) (2026-12-04)

### Bug Fixes

* **docker:** always publish the major tag ([#133](https://github.com/dargmuesli/github-actions/issues/133)) ([def9dd2](https://github.com/dargmuesli/github-actions/commit/def9dd236bba5d3c74c975eaaf5f2acf3035a8b5))

## [5.11.1](https://github.com/dargmuesli/github-actions/compare/5.11.0...5.11.1) (2026-11-27)

### Bug Fixes

* **release-semantic:** fall back to the github token ([#130](https://github.com/dargmuesli/github-actions/issues/130)) ([62c3eb3](https://github.com/dargmuesli/github-actions/commit/62c3eb3390166b9eb7496702d846e623c4d4735d))

## [5.11.0](https://github.com/dargmuesli/github-actions/compare/5.10.0...5.11.0) (2026-11-17)

### Features

* **image-scan:** release when a base image rebuild fixes a vulnerability ([#126](https://github.com/dargmuesli/github-actions/issues/126)) ([17d462a](https://github.com/dargmuesli/github-actions/commit/17d462afc158ffc24a130841ead06fddb0ce5dfa))

## [5.10.0](https://github.com/dargmuesli/github-actions/compare/5.9.13...5.10.0) (2026-11-07)

### Features

* **docker:** add opt-in signed build provenance ([#117](https://github.com/dargmuesli/github-actions/issues/117)) ([941f9b6](https://github.com/dargmuesli/github-actions/commit/941f9b66749bf964f9065eb6c2a909fff519b2c1))
* **ghcr:** add cleanup workflow ([#115](https://github.com/dargmuesli/github-actions/issues/115)) ([8ec1c65](https://github.com/dargmuesli/github-actions/commit/8ec1c655559e3b3d2de738e95b6c1af50c0d68ba))

## [5.9.13](https://github.com/dargmuesli/github-actions/compare/5.9.12...5.9.13) (2026-11-06)

### Bug Fixes

* **ci-optimization:** replace node20 pr lookup action ([#113](https://github.com/dargmuesli/github-actions/issues/113)) ([eedec9a](https://github.com/dargmuesli/github-actions/commit/eedec9a8494f14979a5d72b12f5466e0c18e933a))

## [5.9.12](https://github.com/dargmuesli/github-actions/compare/5.9.11...5.9.12) (2026-11-04)

### Bug Fixes

* schedule release ([02dd9bc](https://github.com/dargmuesli/github-actions/commit/02dd9bc7efa3b893afee905980ede94d2b1a0148))

## [5.9.11](https://github.com/dargmuesli/github-actions/compare/5.9.10...5.9.11) (2026-10-28)

### Bug Fixes

* schedule release ([5a38a58](https://github.com/dargmuesli/github-actions/commit/5a38a58d668be31e9435beeb6d4bb5dabab735b8))

## [5.9.10](https://github.com/dargmuesli/github-actions/compare/5.9.9...5.9.10) (2026-10-21)

### Bug Fixes

* schedule release ([8da9646](https://github.com/dargmuesli/github-actions/commit/8da9646b022af26f1cf46cf5d1bcc2167aaca672))

## [5.9.9](https://github.com/dargmuesli/github-actions/compare/5.9.8...5.9.9) (2026-10-07)

### Bug Fixes

* schedule release ([cdc7ab9](https://github.com/dargmuesli/github-actions/commit/cdc7ab9f7cf05f9d712a93b4344d8368d585e996))

## [5.9.8](https://github.com/dargmuesli/github-actions/compare/5.9.7...5.9.8) (2026-09-30)

### Bug Fixes

* schedule release ([120838f](https://github.com/dargmuesli/github-actions/commit/120838f32126edcc417a5207030ecb3fb1291377))

## [5.9.7](https://github.com/dargmuesli/github-actions/compare/5.9.6...5.9.7) (2026-09-16)

### Bug Fixes

* schedule release ([624f3f3](https://github.com/dargmuesli/github-actions/commit/624f3f3b9819194e0a20695397905ddebd51cf80))

## [5.9.6](https://github.com/dargmuesli/github-actions/compare/5.9.5...5.9.6) (2026-09-09)

### Bug Fixes

* schedule release ([3e7b485](https://github.com/dargmuesli/github-actions/commit/3e7b485f40ed8141f169f714118c0f7515c903b3))

## [5.9.5](https://github.com/dargmuesli/github-actions/compare/5.9.4...5.9.5) (2026-09-02)

### Bug Fixes

* schedule release ([bcab221](https://github.com/dargmuesli/github-actions/commit/bcab221e2625532e0ddaf5c1f37ab316d3c5d9c4))

## [5.9.4](https://github.com/dargmuesli/github-actions/compare/5.9.3...5.9.4) (2026-08-22)

### Bug Fixes

* **release-semantic:** move comment ([79d80a1](https://github.com/dargmuesli/github-actions/commit/79d80a1d158d6c2c1a3c89cf3f433307bb6533da))

## [5.9.3](https://github.com/dargmuesli/github-actions/compare/5.9.2...5.9.3) (2026-08-19)

### Bug Fixes

* **release-semantic:** pin conventional-changelog-conventionalcommits to v9 ([#110](https://github.com/dargmuesli/github-actions/issues/110)) ([9b9f0b5](https://github.com/dargmuesli/github-actions/commit/9b9f0b52c671d77ae4d0c6660f0e24d5bed7fcc4))
* schedule release ([361d73e](https://github.com/dargmuesli/github-actions/commit/361d73ed70f659a41d20354440cf8c27c819454f))

## [5.9.2](https://github.com/dargmuesli/github-actions/compare/5.9.1...5.9.2) (2026-08-09)

## [5.9.1](https://github.com/dargmuesli/github-actions/compare/5.9.0...5.9.1) (2026-08-05)

## [6.0.0-beta.1](https://github.com/dargmuesli/github-actions/compare/5.9.0...6.0.0-beta.1) (2026-07-26)

## [5.9.0](https://github.com/dargmuesli/github-actions/compare/5.8.3...5.9.0) (2026-07-24)

## [5.8.3](https://github.com/dargmuesli/github-actions/compare/5.8.2...5.8.3) (2026-07-24)

## [5.8.2](https://github.com/dargmuesli/github-actions/compare/5.8.1...5.8.2) (2026-07-24)

## [5.8.1](https://github.com/dargmuesli/github-actions/compare/5.8.0...5.8.1) (2026-07-24)

## [5.8.0](https://github.com/dargmuesli/github-actions/compare/5.7.0...5.8.0) (2026-07-24)

## [5.7.0](https://github.com/dargmuesli/github-actions/compare/5.6.0...5.7.0) (2026-07-21)

## [5.6.0](https://github.com/dargmuesli/github-actions/compare/5.5.3...5.6.0) (2026-07-21)

## [5.5.3](https://github.com/dargmuesli/github-actions/compare/5.5.2...5.5.3) (2026-07-15)

## [5.5.2](https://github.com/dargmuesli/github-actions/compare/5.5.1...5.5.2) (2026-07-01)

## [5.5.1](https://github.com/dargmuesli/github-actions/compare/5.5.0...5.5.1) (2026-06-17)

### Bug Fixes

* **docker-caching:** do not cache docker target build ([afa4a12](https://github.com/dargmuesli/github-actions/commit/afa4a12da9a1978769eece18020e4ef1f6b44435))

## [5.5.0](https://github.com/dargmuesli/github-actions/compare/5.4.1...5.5.0) (2026-06-17)

### Features

* **docker:** enable caching ([43f1b25](https://github.com/dargmuesli/github-actions/commit/43f1b258f8ea9a566d793c9b045543e7f31f00ec))

### Bug Fixes

* **docker:** correct pull request check ([3375267](https://github.com/dargmuesli/github-actions/commit/33752671cef32c0a858ee88d5181b9c4eb1f8a6e))
* schedule release ([f4925eb](https://github.com/dargmuesli/github-actions/commit/f4925eb8efd3056c7de942084d4122bd0665d5da))

## [5.4.1](https://github.com/dargmuesli/github-actions/compare/5.4.0...5.4.1) (2026-06-10)

### Bug Fixes

* schedule release ([f7a78cf](https://github.com/dargmuesli/github-actions/commit/f7a78cf35dd5a80033e0807092b1d632ae627fe4))

## [5.4.0](https://github.com/dargmuesli/github-actions/compare/5.3.0...5.4.0) (2026-05-27)

### Features

* **release-semantic:** enable corepack by default ([9f49622](https://github.com/dargmuesli/github-actions/commit/9f49622b37abaef843e1d3ed3c31ef90de2b2d5c))
* **release-semantic:** enable exec plugin by default ([4f3edce](https://github.com/dargmuesli/github-actions/commit/4f3edcee027d4e6513b88881403d271b3d709592))

## [5.3.0](https://github.com/dargmuesli/github-actions/compare/5.2.6...5.3.0) (2026-05-24)

### Features

* **release-semantic:** allow to enable corepack without installing dependencies ([f2f7a56](https://github.com/dargmuesli/github-actions/commit/f2f7a56ebb58a383c7bd51552abeed73c54b7a4a))

## [5.2.6](https://github.com/dargmuesli/github-actions/compare/5.2.5...5.2.6) (2026-05-24)

### Bug Fixes

* **semantic-release:** use pnpm dlx over pnx ([4e12883](https://github.com/dargmuesli/github-actions/commit/4e12883d971c3f1bacba0a2edfd9ef9653e78d32))

## [5.2.5](https://github.com/dargmuesli/github-actions/compare/5.2.4...5.2.5) (2026-05-24)

### Bug Fixes

* **release-semantic:** adapt to package manager for release changelog ([103d60d](https://github.com/dargmuesli/github-actions/commit/103d60dd29078fa361b3c7fbc808329804910ada))

## [5.2.4](https://github.com/dargmuesli/github-actions/compare/5.2.3...5.2.4) (2026-05-20)

### Bug Fixes

* schedule release ([bc68292](https://github.com/dargmuesli/github-actions/commit/bc68292fddb6159389b52b095ce6928fdf671496))

## [5.2.3](https://github.com/dargmuesli/github-actions/compare/5.2.2...5.2.3) (2026-05-13)

### Bug Fixes

* schedule release ([3189174](https://github.com/dargmuesli/github-actions/commit/31891742d71b9c7aef5273a0f6868f9a8cd4fdea))

## [5.2.2](https://github.com/dargmuesli/github-actions/compare/5.2.1...5.2.2) (2026-05-06)

### Bug Fixes

* schedule release ([67847ba](https://github.com/dargmuesli/github-actions/commit/67847ba7f3a836585c2b52cc26bb509707c03378))

## [5.2.1](https://github.com/dargmuesli/github-actions/compare/5.2.0...5.2.1) (2026-04-27)

### Bug Fixes

* **docker:** correct app token condition ([a359647](https://github.com/dargmuesli/github-actions/commit/a359647405ce99de7b2dcd257714322205f096fe))

## [5.2.0](https://github.com/dargmuesli/github-actions/compare/5.1.3...5.2.0) (2026-04-27)

### Features

* **docker:** add app token ([70bf300](https://github.com/dargmuesli/github-actions/commit/70bf3007b0367391f20eadf6e1cdd9e8d2e1497d))

## [5.1.3](https://github.com/dargmuesli/github-actions/compare/5.1.2...5.1.3) (2026-04-22)

### Bug Fixes

* schedule release ([9d324ba](https://github.com/dargmuesli/github-actions/commit/9d324bab6cda9bf4d67155ee29ad3441987f95a7))

## [5.1.2](https://github.com/dargmuesli/github-actions/compare/5.1.1...5.1.2) (2026-04-15)

### Bug Fixes

* schedule release ([ff4bbb8](https://github.com/dargmuesli/github-actions/commit/ff4bbb8720d9929276391899ab1da1c954a68a8f))

## [5.1.1](https://github.com/dargmuesli/github-actions/compare/5.1.0...5.1.1) (2026-04-01)

### Bug Fixes

* schedule release ([ada75fa](https://github.com/dargmuesli/github-actions/commit/ada75faeb60838814060054b4264988e56723496))

## [5.1.0](https://github.com/dargmuesli/github-actions/compare/5.0.0...5.1.0) (2026-03-05)

### Features

* **deploy-cloudflare-pages:** install wrangler v4 ([5f8260e](https://github.com/dargmuesli/github-actions/commit/5f8260ec709ff6138a24e9d8b38eea68855308cb))

### Bug Fixes

* **deploy-cloudflare-pages:** set branch ([30d1f27](https://github.com/dargmuesli/github-actions/commit/30d1f2785f560697c42edbfdcbac0bad577da195))
* **deploy-cloudflare-pages:** set environment ([ae7b2a7](https://github.com/dargmuesli/github-actions/commit/ae7b2a775f9721bc26e5e4906186cf60fd1e0c81))

## [5.1.0-beta.3](https://github.com/dargmuesli/github-actions/compare/5.1.0-beta.2...5.1.0-beta.3) (2026-03-05)

### Bug Fixes

* **deploy-cloudflare-pages:** set branch ([30d1f27](https://github.com/dargmuesli/github-actions/commit/30d1f2785f560697c42edbfdcbac0bad577da195))

## [5.1.0-beta.2](https://github.com/dargmuesli/github-actions/compare/5.1.0-beta.1...5.1.0-beta.2) (2026-03-05)

### Bug Fixes

* **deploy-cloudflare-pages:** set environment ([ae7b2a7](https://github.com/dargmuesli/github-actions/commit/ae7b2a775f9721bc26e5e4906186cf60fd1e0c81))

## [5.1.0-beta.1](https://github.com/dargmuesli/github-actions/compare/5.0.0...5.1.0-beta.1) (2026-03-05)

### Features

* **deploy-cloudflare-pages:** install wrangler v4 ([5f8260e](https://github.com/dargmuesli/github-actions/commit/5f8260ec709ff6138a24e9d8b38eea68855308cb))

## [5.0.0](https://github.com/dargmuesli/github-actions/compare/4.3.1...5.0.0) (2026-02-26)

### ⚠ BREAKING CHANGES

* drop app duplicates

### Features

* drop app duplicates ([5c7d6e4](https://github.com/dargmuesli/github-actions/commit/5c7d6e4bbe788369f4655b0f53a3b5f485b80585))

## [5.0.0-beta.1](https://github.com/dargmuesli/github-actions/compare/4.3.1...5.0.0-beta.1) (2026-02-22)

### ⚠ BREAKING CHANGES

* drop app duplicates

### Features

* drop app duplicates ([5c7d6e4](https://github.com/dargmuesli/github-actions/commit/5c7d6e4bbe788369f4655b0f53a3b5f485b80585))

## [4.3.1](https://github.com/dargmuesli/github-actions/compare/4.3.0...4.3.1) (2026-02-22)

### Bug Fixes

* schedule release ([9ba62c5](https://github.com/dargmuesli/github-actions/commit/9ba62c536fb00bd3db3d8ea7c1bd9d2dbbec2a2b))

## [4.3.0](https://github.com/dargmuesli/github-actions/compare/4.2.3...4.3.0) (2026-02-22)

### Features

* **browserlist-regex-app:** add ([b676ca8](https://github.com/dargmuesli/github-actions/commit/b676ca8f562f7af474ff67bce9fb84909e78fd30))
* **release-schedule-app:** add ([4dc4e75](https://github.com/dargmuesli/github-actions/commit/4dc4e75d11367867dc5aa2c061775cf44dab878a))

## [4.2.3](https://github.com/dargmuesli/github-actions/compare/4.2.2...4.2.3) (2026-02-22)

### Bug Fixes

* **ci:** test app ([e919cfe](https://github.com/dargmuesli/github-actions/commit/e919cfe5cfcddcf30aefe88e530d4d2bc8dfb281))

## [4.2.2](https://github.com/dargmuesli/github-actions/compare/4.2.1...4.2.2) (2026-02-22)

### Bug Fixes

* **ci:** test app ([75b0316](https://github.com/dargmuesli/github-actions/commit/75b031611275928b5b0ea141fb02540a841287f9))

## [4.2.1](https://github.com/dargmuesli/github-actions/compare/4.2.0...4.2.1) (2026-02-22)

### Bug Fixes

* **ci:** test app ([aa7c880](https://github.com/dargmuesli/github-actions/commit/aa7c8802f4450bc6df41d7043268203d9f74b177))

## [4.2.0](https://github.com/dargmuesli/github-actions/compare/4.1.1...4.2.0) (2026-02-22)

### Features

* **release-semantic-app:** use access token for semantic release ([dc09002](https://github.com/dargmuesli/github-actions/commit/dc0900292334b53025934291d2d70cc11fe5c7e5))

## [4.1.1](https://github.com/dargmuesli/github-actions/compare/4.1.0...4.1.1) (2026-02-22)

### Bug Fixes

* **ci:** test app ([ffcc74f](https://github.com/dargmuesli/github-actions/commit/ffcc74fc1c4b83d8e42b063809ae612f46ee226e))

## [4.1.0](https://github.com/dargmuesli/github-actions/compare/4.0.8...4.1.0) (2026-02-22)

### Features

* **release-semantic-app:** add ([175f90a](https://github.com/dargmuesli/github-actions/commit/175f90a76ecd9603f86daa432bf6279997247160))

## [4.0.8](https://github.com/dargmuesli/github-actions/compare/4.0.7...4.0.8) (2026-02-22)

### Bug Fixes

* **release-semantic:** use token for checkout ([9b05fb6](https://github.com/dargmuesli/github-actions/commit/9b05fb61bd2df03510d2af123efd2e4e6c8399da))

## [4.0.7](https://github.com/dargmuesli/github-actions/compare/4.0.6...4.0.7) (2026-02-11)

### Bug Fixes

* schedule release ([6acdf25](https://github.com/dargmuesli/github-actions/commit/6acdf259cc8ae178063d4ff1092f78462d78894b))

## [4.0.6](https://github.com/dargmuesli/github-actions/compare/4.0.5...4.0.6) (2026-02-04)

### Bug Fixes

* schedule release ([85a65d2](https://github.com/dargmuesli/github-actions/commit/85a65d2a6b8670c00c1de0ef73a6919f62587923))

## [4.0.5](https://github.com/dargmuesli/github-actions/compare/4.0.4...4.0.5) (2026-01-28)

### Bug Fixes

* schedule release ([5d4ad10](https://github.com/dargmuesli/github-actions/commit/5d4ad1081dbf4613b3ca544915ccef409d181beb))

## [4.0.4](https://github.com/dargmuesli/github-actions/compare/4.0.3...4.0.4) (2026-01-14)

### Bug Fixes

* schedule release ([68a40eb](https://github.com/dargmuesli/github-actions/commit/68a40eb57feb55f81853de24f363fc3f21da104a))

## [4.0.3](https://github.com/dargmuesli/github-actions/compare/4.0.2...4.0.3) (2026-01-07)

### Bug Fixes

* schedule release ([f9a835e](https://github.com/dargmuesli/github-actions/commit/f9a835ed00502c08f49091040b2b74b92804f56c))

## [4.0.2](https://github.com/dargmuesli/github-actions/compare/4.0.1...4.0.2) (2025-12-31)

### Bug Fixes

* schedule release ([9f72d9a](https://github.com/dargmuesli/github-actions/commit/9f72d9a4b5a1abe99097f4a23e66a8d8b4780974))

## [4.0.1](https://github.com/dargmuesli/github-actions/compare/4.0.0...4.0.1) (2025-12-24)

### Bug Fixes

* schedule release ([5395994](https://github.com/dargmuesli/github-actions/commit/53959948bae18f29dcaeb8f442ae5dfded5555ef))

## [4.0.0](https://github.com/dargmuesli/github-actions/compare/3.2.3...4.0.0) (2025-12-12)

### ⚠ BREAKING CHANGES

* **docker:** properly set build secrets

### Bug Fixes

* **docker:** properly set build secrets ([6b7b210](https://github.com/dargmuesli/github-actions/commit/6b7b210e819a456abfe4c7929f884ca8ca305520))

## [4.0.0-beta.1](https://github.com/dargmuesli/github-actions/compare/3.2.3...4.0.0-beta.1) (2025-12-11)

### ⚠ BREAKING CHANGES

* **docker:** properly set build secrets

### Bug Fixes

* **docker:** properly set build secrets ([6b7b210](https://github.com/dargmuesli/github-actions/commit/6b7b210e819a456abfe4c7929f884ca8ca305520))

## [3.2.3](https://github.com/dargmuesli/github-actions/compare/3.2.2...3.2.3) (2025-12-10)

### Bug Fixes

* schedule release ([80f58a6](https://github.com/dargmuesli/github-actions/commit/80f58a6dacaec5a7a0d386598d587d61b8e7b488))

## [3.2.2](https://github.com/dargmuesli/github-actions/compare/3.2.1...3.2.2) (2025-12-03)

### Bug Fixes

* schedule release ([febf4aa](https://github.com/dargmuesli/github-actions/commit/febf4aa71b64aaecd1ae1aeab8b8952c26f05932))

## [3.2.1](https://github.com/dargmuesli/github-actions/compare/3.2.0...3.2.1) (2025-11-19)

### Bug Fixes

* schedule release ([7cb9f78](https://github.com/dargmuesli/github-actions/commit/7cb9f788639c6f0219d481859833ffd48f2f7851))

## [3.2.0](https://github.com/dargmuesli/github-actions/compare/3.1.0...3.2.0) (2025-11-07)

### Features

* **ci-optimization:** add personal access token secret ([20a4c0b](https://github.com/dargmuesli/github-actions/commit/20a4c0b98b028e568d1a89042857dbe1c3820178))

## [3.1.0](https://github.com/dargmuesli/github-actions/compare/3.0.0...3.1.0) (2025-11-07)

### Features

* **deploy-cloudflare-pages:** switch to wrangler action ([c5323a2](https://github.com/dargmuesli/github-actions/commit/c5323a29ab98a662a2addfeda73e3ca9338fab34))

## [3.1.0-beta.1](https://github.com/dargmuesli/github-actions/compare/3.0.0...3.1.0-beta.1) (2025-11-07)

### Features

* **deploy-cloudflare-pages:** switch to wrangler action ([c5323a2](https://github.com/dargmuesli/github-actions/commit/c5323a29ab98a662a2addfeda73e3ca9338fab34))

## [3.0.0](https://github.com/dargmuesli/github-actions/compare/2.8.0...3.0.0) (2025-11-07)

### ⚠ BREAKING CHANGES

* **release-semantic:** upgrade semantic release to v25.0.1
* rework node setup
* **docker:** drop cache variant
* tweak permissions
* **release-semantic:** drop npm token

### Features

* **docker:** drop cache variant ([462bbbe](https://github.com/dargmuesli/github-actions/commit/462bbbe08e9d801101d19612c03281c28adc4ad0))
* install latest corepack ([61ac9d2](https://github.com/dargmuesli/github-actions/commit/61ac9d2a94ba9fbf5a1022b797c8d851980688fa))
* **release-schedule:** drop content read permissions ([fddedb6](https://github.com/dargmuesli/github-actions/commit/fddedb6c72a4fea71d83b072261ca7b563bc540d))
* **release-semantic:** drop npm token ([41670e0](https://github.com/dargmuesli/github-actions/commit/41670e0bb0859e02541491c3b0b1c43ddd0256e1))
* **release-semantic:** upgrade semantic release to v25.0.1 ([305b1f5](https://github.com/dargmuesli/github-actions/commit/305b1f5397cea93dd47a856eccb9f883f8dca140))
* rework node setup ([99b2c46](https://github.com/dargmuesli/github-actions/commit/99b2c469331b56d5be5ca655d4609434d94018a1))
* tweak permissions ([0b70e8a](https://github.com/dargmuesli/github-actions/commit/0b70e8a7185627943143b663a06b92a4ca58d1ab))

### Bug Fixes

* **ci-optimization:** correct boolean output type ([8efba40](https://github.com/dargmuesli/github-actions/commit/8efba40a1e181d5055f0214da94ef25438881842))
* **release-semantic:** only setup node on dependency installation ([8548a82](https://github.com/dargmuesli/github-actions/commit/8548a82e2c01f7357f76815730e9ae792a0cc569))
* **release-semantic:** reenable content write permissions ([f1e3fb9](https://github.com/dargmuesli/github-actions/commit/f1e3fb9d01781a2407eb84883cb9f5057a8cb686))
* revert corepack order ([9365045](https://github.com/dargmuesli/github-actions/commit/93650456739406008f9e137cfad5d00532334886))

## [3.0.0-beta.7](https://github.com/dargmuesli/github-actions/compare/3.0.0-beta.6...3.0.0-beta.7) (2025-11-07)

### Features

* install latest corepack ([61ac9d2](https://github.com/dargmuesli/github-actions/commit/61ac9d2a94ba9fbf5a1022b797c8d851980688fa))

## [3.0.0-beta.6](https://github.com/dargmuesli/github-actions/compare/3.0.0-beta.5...3.0.0-beta.6) (2025-11-07)

### Bug Fixes

* **release-semantic:** only setup node on dependency installation ([8548a82](https://github.com/dargmuesli/github-actions/commit/8548a82e2c01f7357f76815730e9ae792a0cc569))

## [3.0.0-beta.5](https://github.com/dargmuesli/github-actions/compare/3.0.0-beta.4...3.0.0-beta.5) (2025-11-07)

### ⚠ BREAKING CHANGES

* **release-semantic:** upgrade semantic release to v25.0.1
* rework node setup

### Features

* **release-schedule:** drop content read permissions ([fddedb6](https://github.com/dargmuesli/github-actions/commit/fddedb6c72a4fea71d83b072261ca7b563bc540d))
* **release-semantic:** upgrade semantic release to v25.0.1 ([305b1f5](https://github.com/dargmuesli/github-actions/commit/305b1f5397cea93dd47a856eccb9f883f8dca140))
* rework node setup ([99b2c46](https://github.com/dargmuesli/github-actions/commit/99b2c469331b56d5be5ca655d4609434d94018a1))

### Bug Fixes

* **ci-optimization:** correct boolean output type ([8efba40](https://github.com/dargmuesli/github-actions/commit/8efba40a1e181d5055f0214da94ef25438881842))
* revert corepack order ([9365045](https://github.com/dargmuesli/github-actions/commit/93650456739406008f9e137cfad5d00532334886))

## [3.0.0-beta.4](https://github.com/dargmuesli/github-actions/compare/3.0.0-beta.3...3.0.0-beta.4) (2025-11-07)

### ⚠ BREAKING CHANGES

* **docker:** drop cache variant

### Features

* **docker:** drop cache variant ([462bbbe](https://github.com/dargmuesli/github-actions/commit/462bbbe08e9d801101d19612c03281c28adc4ad0))

## [3.0.0-beta.3](https://github.com/dargmuesli/github-actions/compare/3.0.0-beta.2...3.0.0-beta.3) (2025-11-06)

### Bug Fixes

* **release-semantic:** reenable content write permissions ([f1e3fb9](https://github.com/dargmuesli/github-actions/commit/f1e3fb9d01781a2407eb84883cb9f5057a8cb686))

## [3.0.0-beta.2](https://github.com/dargmuesli/github-actions/compare/3.0.0-beta.1...3.0.0-beta.2) (2025-11-06)

### ⚠ BREAKING CHANGES

* tweak permissions

### Features

* **ci:** extract optimization ([d4230e2](https://github.com/dargmuesli/github-actions/commit/d4230e25e1925027b086c2bb6e72ab6fd70acc01))
* tweak permissions ([0b70e8a](https://github.com/dargmuesli/github-actions/commit/0b70e8a7185627943143b663a06b92a4ca58d1ab))

## [3.0.0-beta.1](https://github.com/dargmuesli/github-actions/compare/2.7.0...3.0.0-beta.1) (2025-11-06)

### ⚠ BREAKING CHANGES

* **release-semantic:** drop npm token

### Features

* **release-semantic:** drop npm token ([41670e0](https://github.com/dargmuesli/github-actions/commit/41670e0bb0859e02541491c3b0b1c43ddd0256e1))

## [2.8.0](https://github.com/dargmuesli/github-actions/compare/2.7.0...2.8.0) (2025-11-06)

### Features

* **ci:** extract optimization ([d4230e2](https://github.com/dargmuesli/github-actions/commit/d4230e25e1925027b086c2bb6e72ab6fd70acc01))

## [2.7.0](https://github.com/dargmuesli/github-actions/compare/2.6.9...2.7.0) (2025-11-05)

### Features

* **deps:** update node.js to v24 ([f8f10a0](https://github.com/dargmuesli/github-actions/commit/f8f10a036b74bd0ca781ec2ca33aea5520e5e36d))

## [2.6.9](https://github.com/dargmuesli/github-actions/compare/2.6.8...2.6.9) (2025-10-29)

### Bug Fixes

* schedule release ([e1b2868](https://github.com/dargmuesli/github-actions/commit/e1b286827bc14a9acb32bdbe1175d756127b82ab))

## [2.6.8](https://github.com/dargmuesli/github-actions/compare/2.6.7...2.6.8) (2025-10-22)

### Bug Fixes

* schedule release ([4d87361](https://github.com/dargmuesli/github-actions/commit/4d87361369f6baf151cf2c4cbbcea69998da3c82))

## [2.6.7](https://github.com/dargmuesli/github-actions/compare/2.6.6...2.6.7) (2025-10-15)

### Bug Fixes

* schedule release ([4107dd3](https://github.com/dargmuesli/github-actions/commit/4107dd32fe1cd51fe159ce327681715ff8051756))

## [2.6.6](https://github.com/dargmuesli/github-actions/compare/2.6.5...2.6.6) (2025-10-01)

### Bug Fixes

* schedule release ([3c1b042](https://github.com/dargmuesli/github-actions/commit/3c1b042a6d1084947d3c502f200042e07a39519a))

## [2.6.5](https://github.com/dargmuesli/github-actions/compare/2.6.4...2.6.5) (2025-09-24)

### Bug Fixes

* schedule release ([b385c4f](https://github.com/dargmuesli/github-actions/commit/b385c4f5333c6d421c8614e55103ef2789f66d28))

## [2.6.4](https://github.com/dargmuesli/github-actions/compare/2.6.3...2.6.4) (2025-09-17)

### Bug Fixes

* schedule release ([d2adcc5](https://github.com/dargmuesli/github-actions/commit/d2adcc5799abe154627dc23e2a393a30c6738f9c))

## [2.6.3](https://github.com/dargmuesli/github-actions/compare/2.6.2...2.6.3) (2025-09-03)

### Bug Fixes

* schedule release ([16fb961](https://github.com/dargmuesli/github-actions/commit/16fb9611b75aa28fdd3fe6b56f91ce651c043b83))

## [2.6.2](https://github.com/dargmuesli/github-actions/compare/2.6.1...2.6.2) (2025-08-20)

### Bug Fixes

* schedule release ([3da07b4](https://github.com/dargmuesli/github-actions/commit/3da07b4174c375a6130b0bf62a711accd185814a))

## [2.6.1](https://github.com/dargmuesli/github-actions/compare/2.6.0...2.6.1) (2025-08-06)

### Bug Fixes

* schedule release ([f48b762](https://github.com/dargmuesli/github-actions/commit/f48b76250c0acd7ea568ae2c14ff447740709f07))

## [2.6.0](https://github.com/dargmuesli/github-actions/compare/2.5.20...2.6.0) (2025-07-24)

### Features

* **dargstack-rgen:** allow to install apt packages ([5f95b26](https://github.com/dargmuesli/github-actions/commit/5f95b26638d8adcba46f943d5e8f7351544409c0))

## [2.5.20](https://github.com/dargmuesli/github-actions/compare/2.5.19...2.5.20) (2025-07-23)

### Bug Fixes

* **release-semantic:** set contents write permission ([28d78ee](https://github.com/dargmuesli/github-actions/commit/28d78eeffbee3dd0e225df4a937a91a087c1f29f))

## [2.5.19](https://github.com/dargmuesli/github-actions/compare/2.5.18...2.5.19) (2025-07-23)

### Bug Fixes

* **release-schedule:** set permissions ([74fd503](https://github.com/dargmuesli/github-actions/commit/74fd5030c53895e6372f5e6bf4b165a7d13ddec5))
* **release-semantic:** set permissions ([8a1af67](https://github.com/dargmuesli/github-actions/commit/8a1af6733c351eb256cc4f326e7837d13d5174dc))

## [2.5.18](https://github.com/dargmuesli/github-actions/compare/2.5.17...2.5.18) (2025-07-23)

### Bug Fixes

* **ci:** set permissions ([a906f66](https://github.com/dargmuesli/github-actions/commit/a906f66585789748708a94b8265887bc11a0ad36))
* **ci:** set permissions ([4ca3a06](https://github.com/dargmuesli/github-actions/commit/4ca3a064082839941c982af40d40d704b7557c13))

## [2.5.17](https://github.com/dargmuesli/github-actions/compare/2.5.16...2.5.17) (2025-07-23)

### Bug Fixes

* **release-schedule:** set permissions ([64bccbd](https://github.com/dargmuesli/github-actions/commit/64bccbd5f00c50149a38635ef123da777b3f53ec))

## [2.5.16](https://github.com/dargmuesli/github-actions/compare/2.5.15...2.5.16) (2025-07-23)

### Bug Fixes

* schedule release ([044fd85](https://github.com/dargmuesli/github-actions/commit/044fd856e8da7033c75b1d381fd7740022a72402))

## [2.5.15](https://github.com/dargmuesli/github-actions/compare/2.5.14...2.5.15) (2025-07-16)

### Bug Fixes

* schedule release ([7726532](https://github.com/dargmuesli/github-actions/commit/7726532f750839b821e8b85936c85ef9ca649022))

## [2.5.14](https://github.com/dargmuesli/github-actions/compare/2.5.13...2.5.14) (2025-07-09)

### Bug Fixes

* schedule release ([a992297](https://github.com/dargmuesli/github-actions/commit/a992297e6cd6eadd0f0d0dab151da7a62b95735c))

## [2.5.13](https://github.com/dargmuesli/github-actions/compare/2.5.12...2.5.13) (2025-06-25)

### Bug Fixes

* schedule release ([33e31ed](https://github.com/dargmuesli/github-actions/commit/33e31ed9f3855dc284a7c05449019a2f21f5c7ac))

## [2.5.12](https://github.com/dargmuesli/github-actions/compare/2.5.11...2.5.12) (2025-06-18)

### Bug Fixes

* schedule release ([a962c83](https://github.com/dargmuesli/github-actions/commit/a962c83563d4908b7270c8a6da2b9f4dca59fb64))

## [2.5.11](https://github.com/dargmuesli/github-actions/compare/2.5.10...2.5.11) (2025-06-04)

### Bug Fixes

* schedule release ([0cecb19](https://github.com/dargmuesli/github-actions/commit/0cecb197151b56d1819bd2ea573f83746bbc132e))

## [2.5.10](https://github.com/dargmuesli/github-actions/compare/2.5.9...2.5.10) (2025-05-21)

### Bug Fixes

* schedule release ([593adab](https://github.com/dargmuesli/github-actions/commit/593adab6cba28c89ac1ba9152a6a98eb9a94d4cc))

## [2.5.9](https://github.com/dargmuesli/github-actions/compare/2.5.8...2.5.9) (2025-05-07)

### Bug Fixes

* schedule release ([3b12a03](https://github.com/dargmuesli/github-actions/commit/3b12a0332f2322af2bf2ab645415296f9cfea3fa))

## [2.5.8](https://github.com/dargmuesli/github-actions/compare/2.5.7...2.5.8) (2025-04-30)

### Bug Fixes

* schedule release ([97bc26f](https://github.com/dargmuesli/github-actions/commit/97bc26fa84df830b60784c3696c9fcb994ff2091))

## [2.5.7](https://github.com/dargmuesli/github-actions/compare/2.5.6...2.5.7) (2025-04-16)

### Bug Fixes

* schedule release ([7870d2d](https://github.com/dargmuesli/github-actions/commit/7870d2d4ef1a2a707f081410fe32014e56fbb123))

## [2.5.6](https://github.com/dargmuesli/github-actions/compare/2.5.5...2.5.6) (2025-04-02)

### Bug Fixes

* schedule release ([bb83942](https://github.com/dargmuesli/github-actions/commit/bb83942eced9730256891a316087a3064c9eb18f))

## [2.5.5](https://github.com/dargmuesli/github-actions/compare/2.5.4...2.5.5) (2025-03-19)

### Bug Fixes

* schedule release ([4208cb3](https://github.com/dargmuesli/github-actions/commit/4208cb3d70e6cf6b7a3efd9dbdf9f1fbabffda68))

## [2.5.4](https://github.com/dargmuesli/github-actions/compare/2.5.3...2.5.4) (2025-03-05)

### Bug Fixes

* schedule release ([c7788e2](https://github.com/dargmuesli/github-actions/commit/c7788e236d50fc2f04260c469058415f350927d6))

## [2.5.3](https://github.com/dargmuesli/github-actions/compare/2.5.2...2.5.3) (2025-02-26)

### Bug Fixes

* schedule release ([cc7344f](https://github.com/dargmuesli/github-actions/commit/cc7344fc56ae3a987e9716b4ca682cb227e96c27))

## [2.5.2](https://github.com/dargmuesli/github-actions/compare/2.5.1...2.5.2) (2025-02-19)

### Bug Fixes

* schedule release ([1fe0ca0](https://github.com/dargmuesli/github-actions/commit/1fe0ca0b38d6025c892959348ebc4d48687b2dc2))

## [2.5.1](https://github.com/dargmuesli/github-actions/compare/2.5.0...2.5.1) (2025-02-11)

### Bug Fixes

* **browserslist-regex:** add sudo ([dbd588c](https://github.com/dargmuesli/github-actions/commit/dbd588c8ef89509e8b0f4e18f9e1ea17a641f608))

## [2.5.0](https://github.com/dargmuesli/github-actions/compare/2.4.0...2.5.0) (2025-02-11)

### Features

* **dargstack-rgen:** add skip input ([f0a33fd](https://github.com/dargmuesli/github-actions/commit/f0a33fd612fd66d4db0be702a92c613b3ff7545d))
* **dargstack-rgen:** revert `skip` input addition ([c2f5b18](https://github.com/dargmuesli/github-actions/commit/c2f5b184879b1c85bd3cce5b65b02bf82679fd8f))

### Bug Fixes

* **dargstack-rgen:** correct boolean usage ([101f812](https://github.com/dargmuesli/github-actions/commit/101f812a24a14532ba42a2d442fa099f89c6404c))
* **dargstack-rgen:** correct input name ([d355172](https://github.com/dargmuesli/github-actions/commit/d3551724407b0ee8659a38e134b9c47d62e3041b))
* **dargstack-rgen:** move skip decision to steps ([7b35493](https://github.com/dargmuesli/github-actions/commit/7b35493aa5f80be3defaff6a808b3d19f4aee67d))
* **release-semantic:** use head reference for pull requests ([675d1ed](https://github.com/dargmuesli/github-actions/commit/675d1ed6bce3765e79d33c43ff5a98710b90b078))
* revert "fix(release-semantic): use head reference for pull requests" ([acefc27](https://github.com/dargmuesli/github-actions/commit/acefc27a70e0e9503c6bc9208450f35a64256de8))

## [2.2.0-beta.6](https://github.com/dargmuesli/github-actions/compare/2.2.0-beta.5...2.2.0-beta.6) (2025-02-11)


### Features

* **dargstack-rgen:** revert `skip` input addition ([c2f5b18](https://github.com/dargmuesli/github-actions/commit/c2f5b184879b1c85bd3cce5b65b02bf82679fd8f))

## [2.2.0-beta.5](https://github.com/dargmuesli/github-actions/compare/2.2.0-beta.4...2.2.0-beta.5) (2024-05-27)


### Bug Fixes

* **dargstack-rgen:** move skip decision to steps ([7b35493](https://github.com/dargmuesli/github-actions/commit/7b35493aa5f80be3defaff6a808b3d19f4aee67d))

## [2.2.0-beta.4](https://github.com/dargmuesli/github-actions/compare/2.2.0-beta.3...2.2.0-beta.4) (2024-05-27)


### Bug Fixes

* **dargstack-rgen:** correct boolean usage ([101f812](https://github.com/dargmuesli/github-actions/commit/101f812a24a14532ba42a2d442fa099f89c6404c))

## [2.2.0-beta.3](https://github.com/dargmuesli/github-actions/compare/2.2.0-beta.2...2.2.0-beta.3) (2024-05-26)


### Bug Fixes

* **dargstack-rgen:** correct input name ([d355172](https://github.com/dargmuesli/github-actions/commit/d3551724407b0ee8659a38e134b9c47d62e3041b))

## [2.2.0-beta.2](https://github.com/dargmuesli/github-actions/compare/2.2.0-beta.1...2.2.0-beta.2) (2024-05-23)


### Bug Fixes

* revert "fix(release-semantic): use head reference for pull requests" ([acefc27](https://github.com/dargmuesli/github-actions/commit/acefc27a70e0e9503c6bc9208450f35a64256de8))

## [2.2.0-beta.1](https://github.com/dargmuesli/github-actions/compare/2.1.1-beta.1...2.2.0-beta.1) (2024-05-23)


### Features

* **dargstack-rgen:** add skip input ([f0a33fd](https://github.com/dargmuesli/github-actions/commit/f0a33fd612fd66d4db0be702a92c613b3ff7545d))

## [2.1.1-beta.1](https://github.com/dargmuesli/github-actions/compare/2.1.0...2.1.1-beta.1) (2024-05-23)


### Bug Fixes

* **release-semantic:** use head reference for pull requests ([675d1ed](https://github.com/dargmuesli/github-actions/commit/675d1ed6bce3765e79d33c43ff5a98710b90b078))

## [2.4.0](https://github.com/dargmuesli/github-actions/compare/2.3.16...2.4.0) (2025-02-11)

### Features

* **browserslist-regex:** allow for ubuntu dependencies ([99c2b44](https://github.com/dargmuesli/github-actions/commit/99c2b4425df177272374b1824d9b33b5ffe92556))
* **browserslist-regex:** step renaming ([8b0caa2](https://github.com/dargmuesli/github-actions/commit/8b0caa2efcbdb601550326567735501ef9cca304))

### Bug Fixes

* **browserslist-regex:** remove incompatible `which` command ([4976fc4](https://github.com/dargmuesli/github-actions/commit/4976fc4e7a48073e2ddbd43c11f1c02bae43a0e7))

### Performance Improvements

* **dargstack-rgen:** remove duplicate caching ([8583649](https://github.com/dargmuesli/github-actions/commit/8583649c24ceab51a8c3a46d434c772cb08c0379))

## [2.3.16](https://github.com/dargmuesli/github-actions/compare/2.3.15...2.3.16) (2025-02-05)

### Bug Fixes

* **release-semantic:** add workaround for corepack key issue ([2fe7897](https://github.com/dargmuesli/github-actions/commit/2fe789719ccd0eac2d1ff89523dc5414a356a95c))

## [2.3.15](https://github.com/dargmuesli/github-actions/compare/2.3.14...2.3.15) (2025-02-04)

### Bug Fixes

* **browserslist-regex:** add workaround for corepack key issue ([1038e1e](https://github.com/dargmuesli/github-actions/commit/1038e1ea30e09f9f0de35c696f07b1f2d9bf990d))

## [2.3.14](https://github.com/dargmuesli/github-actions/compare/2.3.13...2.3.14) (2025-02-03)

### Bug Fixes

* **dargstack-rgen:** add workaround for corepack key issue ([fc2fb7a](https://github.com/dargmuesli/github-actions/commit/fc2fb7ac92b19ff9497a51bb01186c44b1ee8a7e))

## [2.3.13](https://github.com/dargmuesli/github-actions/compare/2.3.12...2.3.13) (2025-01-29)

### Bug Fixes

* schedule release ([40baa51](https://github.com/dargmuesli/github-actions/commit/40baa51969ac4613d08e01f01632232cebf9edc9))

## [2.3.12](https://github.com/dargmuesli/github-actions/compare/2.3.11...2.3.12) (2025-01-16)

### Bug Fixes

* **semantic-release:** set awalsh128/cache-apt-pkgs-action version ([4974dfd](https://github.com/dargmuesli/github-actions/commit/4974dfd32bafe7dcf49046f5f365c3767f5533b5))

## [2.3.11](https://github.com/dargmuesli/github-actions/compare/2.3.10...2.3.11) (2025-01-15)

### Bug Fixes

* schedule release ([9b32407](https://github.com/dargmuesli/github-actions/commit/9b3240765c97d7c693a3a63f9f4addf416ab4450))

## [2.3.10](https://github.com/dargmuesli/github-actions/compare/2.3.9...2.3.10) (2025-01-01)

### Bug Fixes

* schedule release ([04dfa46](https://github.com/dargmuesli/github-actions/commit/04dfa46fd604181e69884a2eca2118942ed25f89))

## [2.3.9](https://github.com/dargmuesli/github-actions/compare/2.3.8...2.3.9) (2024-12-18)

### Bug Fixes

* schedule release ([dd47fed](https://github.com/dargmuesli/github-actions/commit/dd47fed36f6ef04286e8689b1d63b70cf554e15a))

## [2.3.8](https://github.com/dargmuesli/github-actions/compare/2.3.7...2.3.8) (2024-12-04)

### Bug Fixes

* schedule release ([1d472e6](https://github.com/dargmuesli/github-actions/commit/1d472e67d0c56061bfc8b3d5d05b04bb799042a6))

## [2.3.7](https://github.com/dargmuesli/github-actions/compare/2.3.6...2.3.7) (2024-11-27)

### Bug Fixes

* schedule release ([cb74dee](https://github.com/dargmuesli/github-actions/commit/cb74dee231b33bcd1104366f8e7c06518b376898))

## [2.3.6](https://github.com/dargmuesli/github-actions/compare/2.3.5...2.3.6) (2024-11-20)

### Bug Fixes

* schedule release ([58b56b2](https://github.com/dargmuesli/github-actions/commit/58b56b2484e1ba77d9f87e6b2ff3000a1dd62b7b))

## [2.3.5](https://github.com/dargmuesli/github-actions/compare/2.3.4...2.3.5) (2024-11-13)

### Bug Fixes

* schedule release ([6dc42c9](https://github.com/dargmuesli/github-actions/commit/6dc42c91e2217aaea916981eda242b59d14a104f))

## [2.3.4](https://github.com/dargmuesli/github-actions/compare/2.3.3...2.3.4) (2024-10-30)

### Bug Fixes

* schedule release ([d314ca0](https://github.com/dargmuesli/github-actions/commit/d314ca03a498f449cff10e398aa2d4f833033907))

## [2.3.3](https://github.com/dargmuesli/github-actions/compare/2.3.2...2.3.3) (2024-10-16)

### Bug Fixes

* schedule release ([c19046e](https://github.com/dargmuesli/github-actions/commit/c19046e9131a12f09c97fe06eb618d3cf9afd4e3))

## [2.3.2](https://github.com/dargmuesli/github-actions/compare/2.3.1...2.3.2) (2024-10-09)

### Bug Fixes

* schedule release ([233a645](https://github.com/dargmuesli/github-actions/commit/233a6454fabf8e0f0caa573504e22595797439e9))

## [2.3.1](https://github.com/dargmuesli/github-actions/compare/2.3.0...2.3.1) (2024-09-25)

### Bug Fixes

* schedule release ([71500b7](https://github.com/dargmuesli/github-actions/commit/71500b79aebb11b12a123606133bf779458d92f2))

## [2.3.0](https://github.com/dargmuesli/github-actions/compare/2.2.7...2.3.0) (2024-09-17)

### Features

* **node:** update to v22 ([b59759a](https://github.com/dargmuesli/github-actions/commit/b59759a5cb63379ca18b9595a3ae52feab03da1e))

## [2.2.7](https://github.com/dargmuesli/github-actions/compare/2.2.6...2.2.7) (2024-09-04)

### Bug Fixes

* schedule release ([03ea724](https://github.com/dargmuesli/github-actions/commit/03ea724b29ced282c79cfff483d39ef7fef6916c))

## [2.2.6](https://github.com/dargmuesli/github-actions/compare/2.2.5...2.2.6) (2024-08-28)

### Bug Fixes

* schedule release ([9c24c57](https://github.com/dargmuesli/github-actions/commit/9c24c579880f4c1218365fde4feee8763918e5ef))

## [2.2.5](https://github.com/dargmuesli/github-actions/compare/2.2.4...2.2.5) (2024-08-21)

### Bug Fixes

* schedule release ([6cca4c8](https://github.com/dargmuesli/github-actions/commit/6cca4c89d813349622473d9d0c497d76d05adb5c))

## [2.2.4](https://github.com/dargmuesli/github-actions/compare/2.2.3...2.2.4) (2024-08-07)

### Bug Fixes

* schedule release ([9b625c0](https://github.com/dargmuesli/github-actions/commit/9b625c0e843e4b221cb433808dd1d03e1d74183e))

## [2.2.3](https://github.com/dargmuesli/github-actions/compare/2.2.2...2.2.3) (2024-07-24)

### Bug Fixes

* schedule release ([86f7581](https://github.com/dargmuesli/github-actions/commit/86f7581cfbe9457f5b0935dc279b8ac613db0bf2))

## [2.2.2](https://github.com/dargmuesli/github-actions/compare/2.2.1...2.2.2) (2024-07-10)

### Bug Fixes

* schedule release ([829833e](https://github.com/dargmuesli/github-actions/commit/829833ef68ba093ba7fb4b16b9580cb24a67f4ff))

## [2.2.1](https://github.com/dargmuesli/github-actions/compare/2.2.0...2.2.1) (2024-06-26)

### Bug Fixes

* schedule release ([db751c7](https://github.com/dargmuesli/github-actions/commit/db751c7659bd13b16e2636db1b09303cc2190eb5))

## [2.2.0](https://github.com/dargmuesli/github-actions/compare/2.1.2...2.2.0) (2024-06-16)

### Features

* **release-semantic:** install apt packages ([a6e8369](https://github.com/dargmuesli/github-actions/commit/a6e8369858cf958ae9eaaabcb9dd66fbd0e06f42))

## [2.1.2](https://github.com/dargmuesli/github-actions/compare/2.1.1...2.1.2) (2024-06-12)

### Bug Fixes

* schedule release ([90a7cae](https://github.com/dargmuesli/github-actions/commit/90a7caea01306f1234dc076e9af3831631baa29a))

## [2.1.1](https://github.com/dargmuesli/github-actions/compare/2.1.0...2.1.1) (2024-06-03)

### Bug Fixes

* **release-semantic:** unpin versions ([1a03d55](https://github.com/dargmuesli/github-actions/commit/1a03d5596c7a17d33423bab4de02063c3b04fe7f))

## [2.1.0](https://github.com/dargmuesli/github-actions/compare/2.0.0...2.1.0) (2024-05-17)


### Features

* **docker:** add build hosts ([338ae57](https://github.com/dargmuesli/github-actions/commit/338ae57a03fd8de68ff3897cbab35f445d56ee62))

## [2.0.0](https://github.com/dargmuesli/github-actions/compare/1.7.12...2.0.0) (2024-05-15)


### ⚠ BREAKING CHANGES

* **docker:** extract without subdirectories
* **docker:** duplicate build arguments
* **release-semantic:** do not install project's dependencies
* **docker:** drop ci ~ in favor of release build arguments

### Features

* **docker:** drop ci ~ in favor of release build arguments ([92eb386](https://github.com/dargmuesli/github-actions/commit/92eb3867c6ea26fc24289a035914902c313faeba))
* **docker:** duplicate build arguments ([e1e2fa7](https://github.com/dargmuesli/github-actions/commit/e1e2fa7c3f3f166ef6591a67bbefbc57a5dc44fc))
* **docker:** extract without subdirectories ([2dc3e2f](https://github.com/dargmuesli/github-actions/commit/2dc3e2f039ac2fc755a298021b592fb443d39612))
* **release-semantic:** add npm configuration secret ([1abd2f9](https://github.com/dargmuesli/github-actions/commit/1abd2f959be8cde8c4e90e86ac8aa8d4578c7ed7))
* **release-semantic:** add npm token secret ([7806457](https://github.com/dargmuesli/github-actions/commit/7806457a8301181dbf3661d55456b40e5cf8b12e))
* **release-semantic:** do not install project's dependencies ([9421fa5](https://github.com/dargmuesli/github-actions/commit/9421fa519d875e16b74facccad492a7807a37d36))


### Bug Fixes

* **release-semantic:** correct conditional ([1e5a890](https://github.com/dargmuesli/github-actions/commit/1e5a89010e64d6f807418e32eb41560d46ce1708))
* **release-semantic:** drop secondary caching ([ec2d64a](https://github.com/dargmuesli/github-actions/commit/ec2d64aab45831a399b23fdb8a7b2e51eb30818a))
* **release-semantic:** install dependencies ([ad9008c](https://github.com/dargmuesli/github-actions/commit/ad9008cb05ed4981a39a4872b826f67410562496))
* **release-semantic:** install dependencies for releases ([38dd3e7](https://github.com/dargmuesli/github-actions/commit/38dd3e7d96a507c1c8395f1dd2fad6c1083d078d))
* **release-semantic:** revert action removal ([20e2a64](https://github.com/dargmuesli/github-actions/commit/20e2a64814656b91ad0f019b817ed543dfae4a16))
* **release-semantic:** specify semantic version ([2be5ef0](https://github.com/dargmuesli/github-actions/commit/2be5ef03c44aa381fa0f033d6541a83ea533869e))

## [2.0.0-beta.15](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.14...2.0.0-beta.15) (2024-05-15)


### Bug Fixes

* schedule release ([5480b64](https://github.com/dargmuesli/github-actions/commit/5480b64e65d16072b8f1ae5e9ba3232e53c468e2))
* schedule release ([81f077b](https://github.com/dargmuesli/github-actions/commit/81f077bebc2322281b715a1c8cc3122dfe30e372))

## [2.0.0-beta.14](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.13...2.0.0-beta.14) (2024-05-15)


### Bug Fixes

* **release-semantic:** install dependencies for releases ([38dd3e7](https://github.com/dargmuesli/github-actions/commit/38dd3e7d96a507c1c8395f1dd2fad6c1083d078d))

## [2.0.0-beta.13](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.12...2.0.0-beta.13) (2024-05-06)


### Bug Fixes

* **release-semantic:** specify semantic version ([2be5ef0](https://github.com/dargmuesli/github-actions/commit/2be5ef03c44aa381fa0f033d6541a83ea533869e))

## [2.0.0-beta.12](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.11...2.0.0-beta.12) (2024-05-02)


### Bug Fixes

* **release-semantic:** revert action removal ([20e2a64](https://github.com/dargmuesli/github-actions/commit/20e2a64814656b91ad0f019b817ed543dfae4a16))

## [2.0.0-beta.11](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.10...2.0.0-beta.11) (2024-04-27)


### Bug Fixes

* **browserslist-regex:** correct eslint check ([bab7169](https://github.com/dargmuesli/github-actions/commit/bab71698ee9cc994413efca2c3166c343084c525))
* schedule release ([d2c3e41](https://github.com/dargmuesli/github-actions/commit/d2c3e417f490bff041d193d23c666daf3987a33a))
* schedule release ([1f24f02](https://github.com/dargmuesli/github-actions/commit/1f24f0273f5766f02cc8bb8d86579843d9778776))
* schedule release ([ed1bbdd](https://github.com/dargmuesli/github-actions/commit/ed1bbdd08088e1143896c93cf1f3e37e858772cf))
* schedule release ([3e9c285](https://github.com/dargmuesli/github-actions/commit/3e9c2855bef25b0a001eb8b136bc9775c43988b8))

## [2.0.0-beta.10](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.9...2.0.0-beta.10) (2024-03-12)


### Bug Fixes

* **release-semantic:** drop secondary caching ([ec2d64a](https://github.com/dargmuesli/github-actions/commit/ec2d64aab45831a399b23fdb8a7b2e51eb30818a))

## [2.0.0-beta.9](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.8...2.0.0-beta.9) (2024-03-12)


### Bug Fixes

* **release-semantic:** correct conditional ([1e5a890](https://github.com/dargmuesli/github-actions/commit/1e5a89010e64d6f807418e32eb41560d46ce1708))

## [2.0.0-beta.8](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.7...2.0.0-beta.8) (2024-03-12)


### Features

* **release-semantic:** add npm configuration secret ([1abd2f9](https://github.com/dargmuesli/github-actions/commit/1abd2f959be8cde8c4e90e86ac8aa8d4578c7ed7))

## [2.0.0-beta.7](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.6...2.0.0-beta.7) (2024-03-12)


### Bug Fixes

* **release-semantic:** install dependencies ([ad9008c](https://github.com/dargmuesli/github-actions/commit/ad9008cb05ed4981a39a4872b826f67410562496))

## [2.0.0-beta.6](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.5...2.0.0-beta.6) (2024-03-12)


### Features

* **release-semantic:** add npm token secret ([7806457](https://github.com/dargmuesli/github-actions/commit/7806457a8301181dbf3661d55456b40e5cf8b12e))


### Bug Fixes

* **docker:** add fallback token ([4f2c5bb](https://github.com/dargmuesli/github-actions/commit/4f2c5bb9ab1d76ce2c035f8c4b8dd114304b22c8))
* schedule release ([396140d](https://github.com/dargmuesli/github-actions/commit/396140da788fc8667d01be503551e12427dc8ffd))
* schedule release ([a1bfe80](https://github.com/dargmuesli/github-actions/commit/a1bfe809a7ee041e321554327785a44c7ca84800))
* schedule release ([f4f4cf4](https://github.com/dargmuesli/github-actions/commit/f4f4cf45236870c1d8373f0ebbd5a2b39ed67c69))
* schedule release ([c41114d](https://github.com/dargmuesli/github-actions/commit/c41114d112b36c946a5e5cd32ebf0562d22d32b1))

## [2.0.0-beta.5](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.4...2.0.0-beta.5) (2024-01-24)


### ⚠ BREAKING CHANGES

* **docker:** extract without subdirectories

### Features

* **docker:** extract without subdirectories ([2dc3e2f](https://github.com/dargmuesli/github-actions/commit/2dc3e2f039ac2fc755a298021b592fb443d39612))

## [2.0.0-beta.4](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.3...2.0.0-beta.4) (2024-01-08)


### Features

* **release-semantic:** add `main` to branch list ([7ae5d94](https://github.com/dargmuesli/github-actions/commit/7ae5d94acd8a663088ab8682d898cc8a21ef50a0))

## [2.0.0-beta.3](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.2...2.0.0-beta.3) (2024-01-08)


### Features

* **docker:** add personal access token secret ([40e35a2](https://github.com/dargmuesli/github-actions/commit/40e35a2d087ab6d044f32dc3a84f8e1aa96af530))


### Bug Fixes

* schedule release ([7fc04cc](https://github.com/dargmuesli/github-actions/commit/7fc04ccd0f890afaeed6cb4fe83ca8c48cd8ae3e))
* schedule release ([df069c1](https://github.com/dargmuesli/github-actions/commit/df069c121defac485552e81aa8d9be2af1f48622))
* schedule release ([bd06570](https://github.com/dargmuesli/github-actions/commit/bd065707e717234ae7258cb43f8b69a387e9bc7c))
* schedule release ([028c160](https://github.com/dargmuesli/github-actions/commit/028c160dc5ca970243c5ea40b614139919414d17))

## [2.0.0-beta.2](https://github.com/dargmuesli/github-actions/compare/2.0.0-beta.1...2.0.0-beta.2) (2023-11-16)


### ⚠ BREAKING CHANGES

* **docker:** duplicate build arguments

### Features

* **docker:** duplicate build arguments ([e1e2fa7](https://github.com/dargmuesli/github-actions/commit/e1e2fa7c3f3f166ef6591a67bbefbc57a5dc44fc))

## [2.0.0-beta.1](https://github.com/dargmuesli/github-actions/compare/1.5.0...2.0.0-beta.1) (2023-11-16)


### ⚠ BREAKING CHANGES

* **release-semantic:** do not install project's dependencies
* **docker:** drop ci ~ in favor of release build arguments

### Features

* **docker:** drop ci ~ in favor of release build arguments ([92eb386](https://github.com/dargmuesli/github-actions/commit/92eb3867c6ea26fc24289a035914902c313faeba))
* **release-semantic:** do not install project's dependencies ([9421fa5](https://github.com/dargmuesli/github-actions/commit/9421fa519d875e16b74facccad492a7807a37d36))

## [1.7.12](https://github.com/dargmuesli/github-actions/compare/1.7.11...1.7.12) (2024-05-15)


### Bug Fixes

* schedule release ([5480b64](https://github.com/dargmuesli/github-actions/commit/5480b64e65d16072b8f1ae5e9ba3232e53c468e2))

## [1.7.11](https://github.com/dargmuesli/github-actions/compare/1.7.10...1.7.11) (2024-05-15)


### Bug Fixes

* schedule release ([81f077b](https://github.com/dargmuesli/github-actions/commit/81f077bebc2322281b715a1c8cc3122dfe30e372))

## [1.7.10](https://github.com/dargmuesli/github-actions/compare/1.7.9...1.7.10) (2024-04-27)


### Bug Fixes

* **browserslist-regex:** correct eslint check ([bab7169](https://github.com/dargmuesli/github-actions/commit/bab71698ee9cc994413efca2c3166c343084c525))

## [1.7.9](https://github.com/dargmuesli/github-actions/compare/1.7.8...1.7.9) (2024-04-24)


### Bug Fixes

* schedule release ([d2c3e41](https://github.com/dargmuesli/github-actions/commit/d2c3e417f490bff041d193d23c666daf3987a33a))

## [1.7.8](https://github.com/dargmuesli/github-actions/compare/1.7.7...1.7.8) (2024-04-17)


### Bug Fixes

* schedule release ([1f24f02](https://github.com/dargmuesli/github-actions/commit/1f24f0273f5766f02cc8bb8d86579843d9778776))

## [1.7.7](https://github.com/dargmuesli/github-actions/compare/1.7.6...1.7.7) (2024-04-03)


### Bug Fixes

* schedule release ([ed1bbdd](https://github.com/dargmuesli/github-actions/commit/ed1bbdd08088e1143896c93cf1f3e37e858772cf))

## [1.7.6](https://github.com/dargmuesli/github-actions/compare/1.7.5...1.7.6) (2024-03-20)


### Bug Fixes

* schedule release ([3e9c285](https://github.com/dargmuesli/github-actions/commit/3e9c2855bef25b0a001eb8b136bc9775c43988b8))

## [1.7.5](https://github.com/dargmuesli/github-actions/compare/1.7.4...1.7.5) (2024-02-28)


### Bug Fixes

* schedule release ([396140d](https://github.com/dargmuesli/github-actions/commit/396140da788fc8667d01be503551e12427dc8ffd))

## [1.7.4](https://github.com/dargmuesli/github-actions/compare/1.7.3...1.7.4) (2024-02-14)


### Bug Fixes

* schedule release ([a1bfe80](https://github.com/dargmuesli/github-actions/commit/a1bfe809a7ee041e321554327785a44c7ca84800))

## [1.7.3](https://github.com/dargmuesli/github-actions/compare/1.7.2...1.7.3) (2024-02-07)


### Bug Fixes

* schedule release ([f4f4cf4](https://github.com/dargmuesli/github-actions/commit/f4f4cf45236870c1d8373f0ebbd5a2b39ed67c69))

## [1.7.2](https://github.com/dargmuesli/github-actions/compare/1.7.1...1.7.2) (2024-01-17)


### Bug Fixes

* schedule release ([c41114d](https://github.com/dargmuesli/github-actions/commit/c41114d112b36c946a5e5cd32ebf0562d22d32b1))

## [1.7.1](https://github.com/dargmuesli/github-actions/compare/1.7.0...1.7.1) (2024-01-08)


### Bug Fixes

* **docker:** add fallback token ([4f2c5bb](https://github.com/dargmuesli/github-actions/commit/4f2c5bb9ab1d76ce2c035f8c4b8dd114304b22c8))

## [1.7.0](https://github.com/dargmuesli/github-actions/compare/1.6.0...1.7.0) (2024-01-08)


### Features

* **release-semantic:** add `main` to branch list ([7ae5d94](https://github.com/dargmuesli/github-actions/commit/7ae5d94acd8a663088ab8682d898cc8a21ef50a0))

## [1.6.0](https://github.com/dargmuesli/github-actions/compare/1.5.4...1.6.0) (2024-01-08)


### Features

* **docker:** add personal access token secret ([40e35a2](https://github.com/dargmuesli/github-actions/commit/40e35a2d087ab6d044f32dc3a84f8e1aa96af530))

## [1.5.4](https://github.com/dargmuesli/github-actions/compare/1.5.3...1.5.4) (2024-01-03)


### Bug Fixes

* schedule release ([7fc04cc](https://github.com/dargmuesli/github-actions/commit/7fc04ccd0f890afaeed6cb4fe83ca8c48cd8ae3e))

## [1.5.3](https://github.com/dargmuesli/github-actions/compare/1.5.2...1.5.3) (2023-12-27)


### Bug Fixes

* schedule release ([df069c1](https://github.com/dargmuesli/github-actions/commit/df069c121defac485552e81aa8d9be2af1f48622))

## [1.5.2](https://github.com/dargmuesli/github-actions/compare/1.5.1...1.5.2) (2023-12-13)


### Bug Fixes

* schedule release ([bd06570](https://github.com/dargmuesli/github-actions/commit/bd065707e717234ae7258cb43f8b69a387e9bc7c))

## [1.5.1](https://github.com/dargmuesli/github-actions/compare/1.5.0...1.5.1) (2023-11-29)


### Bug Fixes

* schedule release ([028c160](https://github.com/dargmuesli/github-actions/commit/028c160dc5ca970243c5ea40b614139919414d17))

## [1.5.0](https://github.com/dargmuesli/github-actions/compare/1.4.1...1.5.0) (2023-11-14)


### Features

* add clean version of semantic release ([194eb17](https://github.com/dargmuesli/github-actions/commit/194eb17d630ce088acc53009233a5ca67c499996))

## [1.4.1](https://github.com/dargmuesli/github-actions/compare/1.4.0...1.4.1) (2023-11-08)


### Bug Fixes

* schedule release ([d19502e](https://github.com/dargmuesli/github-actions/commit/d19502e9490d312df7bb72f99a23bdb81a67dc78))

## [1.4.0](https://github.com/dargmuesli/github-actions/compare/1.3.9...1.4.0) (2023-10-31)


### Features

* **browserslist-regex:** fetch all history ([34b8250](https://github.com/dargmuesli/github-actions/commit/34b8250f1563050cc55423a81364187383a660df))

## [1.3.9](https://github.com/dargmuesli/github-actions/compare/1.3.8...1.3.9) (2023-10-26)


### Bug Fixes

* **docker:** revert testing changes ([138d716](https://github.com/dargmuesli/github-actions/commit/138d716aaf046917e2efab46805b56b069ff0115))

## [1.3.8](https://github.com/dargmuesli/github-actions/compare/1.3.7...1.3.8) (2023-10-26)


### Bug Fixes

* **docker:** add test ([94702ad](https://github.com/dargmuesli/github-actions/commit/94702ad7c4bc5d7fcc3548d3bffd5e841a6cfd8d))

## [1.3.7](https://github.com/dargmuesli/github-actions/compare/1.3.6...1.3.7) (2023-10-25)


### Bug Fixes

* **docker:** simplify build arguments ([e348c7c](https://github.com/dargmuesli/github-actions/commit/e348c7c3f05d5bf3cd2859deaf018c72bc366384))


### Reverts

* Revert "fix(docker): downgrade docker" ([a686dce](https://github.com/dargmuesli/github-actions/commit/a686dcea6fae31b0f4fcfc4d5672b0e61bd40f19))

## [1.3.6](https://github.com/dargmuesli/github-actions/compare/1.3.5...1.3.6) (2023-10-25)


### Bug Fixes

* **docker:** downgrade docker ([cb2e5ab](https://github.com/dargmuesli/github-actions/commit/cb2e5ab98c9f40eb1687dcda978782a2962e32b0))

## [1.3.5](https://github.com/dargmuesli/github-actions/compare/1.3.4...1.3.5) (2023-10-25)


### Bug Fixes

* **docker:** trim build argument trailing newline ([6bc6781](https://github.com/dargmuesli/github-actions/commit/6bc6781fbab74506eeeea7b51fac4c06f3f33732))

## [1.3.4](https://github.com/dargmuesli/github-actions/compare/1.3.3...1.3.4) (2023-10-25)


### Bug Fixes

* **docker:** use quotes ([251f7d2](https://github.com/dargmuesli/github-actions/commit/251f7d2a061cc9ecba8563b80c6be29ba696460e))

## [1.3.3](https://github.com/dargmuesli/github-actions/compare/1.3.2...1.3.3) (2023-10-25)


### Bug Fixes

* **docker:** pass build arguments as list ([393f4eb](https://github.com/dargmuesli/github-actions/commit/393f4eb63da3470f8b5595aa7b61758affc86ec1))

## [1.3.2](https://github.com/dargmuesli/github-actions/compare/1.3.1...1.3.2) (2023-10-25)


### Bug Fixes

* **docker:** set fetch depth to 0 ([281582d](https://github.com/dargmuesli/github-actions/commit/281582dd99d903602b9e03fae4381e79d982965b))

## [1.3.1](https://github.com/dargmuesli/github-actions/compare/1.3.0...1.3.1) (2023-10-25)


### Bug Fixes

* **release-semantic:** set fetch depth to 0 ([afdc3c4](https://github.com/dargmuesli/github-actions/commit/afdc3c41478ef39aa503acebead22204660de501))

## [1.3.0](https://github.com/dargmuesli/github-actions/compare/1.2.0...1.3.0) (2023-10-25)


### Features

* **docker:** add ci build arguments as secret ([35b3543](https://github.com/dargmuesli/github-actions/commit/35b354380c72724a0858f766e1482c82afeaf7c7))

## [1.2.0](https://github.com/dargmuesli/github-actions/compare/1.1.7...1.2.0) (2023-10-22)


### Features

* **release-semantic:** add package manager input ([39e27e7](https://github.com/dargmuesli/github-actions/commit/39e27e709288f9e4ddd5964cba6134a9e2437a37))

## [1.1.7](https://github.com/dargmuesli/github-actions/compare/1.1.6...1.1.7) (2023-10-21)


### Bug Fixes

* **release-semantic:** run install at all times ([f13bf57](https://github.com/dargmuesli/github-actions/commit/f13bf579b1bbb1e5f832f9b28bdc0f6f28bb7e43))

## [1.1.6](https://github.com/dargmuesli/github-actions/compare/1.1.5...1.1.6) (2023-10-21)


### Bug Fixes

* **release-semantic:** install dependencies ([0709332](https://github.com/dargmuesli/github-actions/commit/07093329586a99c5ae644a54cadbc2ae9eb106c2))

## [1.1.5](https://github.com/dargmuesli/github-actions/compare/1.1.4...1.1.5) (2023-10-21)


### Bug Fixes

* **release-semantic:** enable corepack ([e9c23a9](https://github.com/dargmuesli/github-actions/commit/e9c23a9ca2978208264053451d686ab905c69c17))

## [1.1.4](https://github.com/dargmuesli/github-actions/compare/1.1.3...1.1.4) (2023-10-21)


### Bug Fixes

* schedule release ([6187ff4](https://github.com/dargmuesli/github-actions/commit/6187ff4f83f2e5d3065a51a4823cec454aed1b6c))

## [1.1.3](https://github.com/dargmuesli/github-actions/compare/1.1.2...1.1.3) (2023-10-21)


### Bug Fixes

* **release-schedule:** debounce on schedule ([b9c01f2](https://github.com/dargmuesli/github-actions/commit/b9c01f2ddef03d0758904d3b816ebc0d85486569))

## [1.1.2](https://github.com/dargmuesli/github-actions/compare/1.1.1...1.1.2) (2023-10-21)


### Bug Fixes

* **release-schedule:** debounce on schedule ([873233a](https://github.com/dargmuesli/github-actions/commit/873233a0dd7d79fbfba6a8c9608c1c4992e6771f))

## [1.1.1](https://github.com/dargmuesli/github-actions/compare/1.1.0...1.1.1) (2023-10-21)


### Bug Fixes

* **dargstack-rgen:** set cache step id ([8dabe7e](https://github.com/dargmuesli/github-actions/commit/8dabe7ee2a1903172480137085f458200fcd0f11))
* **release-schedule:** correct output source ([5f74f6c](https://github.com/dargmuesli/github-actions/commit/5f74f6c28f7089f51b9a0e3f63f2cd152224f69d))

## [1.1.0](https://github.com/dargmuesli/github-actions/compare/1.0.0...1.1.0) (2023-10-21)


### Features

* **release-semantic:** add input `EXTRA_PLUGINS` ([d947d03](https://github.com/dargmuesli/github-actions/commit/d947d033e3a8a1b7dc6eab1c256e8586734c40f9))

## [1.0.0](https://github.com/dargmuesli/github-actions/compare/0.43.6...1.0.0) (2023-10-21)


### ⚠ BREAKING CHANGES

* **release-semantic:** drop node setup
* **docker:** differentiate ci and release build

### Features

* **deploy-cloudflare-pages:** add directory parameter ([21fc8cf](https://github.com/dargmuesli/github-actions/commit/21fc8cff110ad1f3a2a213761f690e9054555b78))
* **deploy-cloudflare-pages:** deploy pull requests ([70a2a57](https://github.com/dargmuesli/github-actions/commit/70a2a57e437c6f94cf780a11d8e195f969896a14))
* **docker:** differentiate ci and release build ([f6cff3f](https://github.com/dargmuesli/github-actions/commit/f6cff3f9f76187c4707129daa1fb80a7d2e971ea))
* **release-semantic:** drop node setup ([678b6f4](https://github.com/dargmuesli/github-actions/commit/678b6f460a0e7e437ee0499ed9c40158946f0ff1))
* zip build artifact ([e255c02](https://github.com/dargmuesli/github-actions/commit/e255c02b698652e2df2f2adb249839d313d4319a))


### Bug Fixes

* **docker:** tar using directory ([d44d6ad](https://github.com/dargmuesli/github-actions/commit/d44d6adbb631b8b7aeafd6f6fc5a2dcf20bcf0d6))
* **release-schedule:** simplify run condition ([71ad0bd](https://github.com/dargmuesli/github-actions/commit/71ad0bdef489e0fd9e12f365ae96c67d3b9f83fe))
* **release-semantic:** add plugin `conventional-changelog-conventionalcommits` ([ce6b4c8](https://github.com/dargmuesli/github-actions/commit/ce6b4c874987b95fe44cfc768e4397e08fe4126c))
* **release-semantic:** fall back to head reference for pull requests ([5bb10e8](https://github.com/dargmuesli/github-actions/commit/5bb10e8efee6c4e31cb70e99c89073e2c974b9e9))
* **release-semantic:** revert changes ([9618cac](https://github.com/dargmuesli/github-actions/commit/9618caccf162411add737ee58703ae4db3d0d6ce))
* **release-semantic:** run for any event name ([3cac1ec](https://github.com/dargmuesli/github-actions/commit/3cac1ec9a054df4a02673ac24acb7de25c3717c2))
* schedule release ([216963f](https://github.com/dargmuesli/github-actions/commit/216963f16dbb0c294bbc7ce66c177b2908eabab2))

## [1.0.0-beta.9](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.8...1.0.0-beta.9) (2023-10-21)


### Bug Fixes

* schedule release ([f3dfd13](https://github.com/dargmuesli/github-actions/commit/f3dfd13a721d5447624da10c16bf191598ed5977))
* schedule release ([a0a3a2e](https://github.com/dargmuesli/github-actions/commit/a0a3a2efd5b9e0319a30a9153749b9274b2aee6c))
* schedule release ([e277178](https://github.com/dargmuesli/github-actions/commit/e277178def775a4ec2dc41f2599f8c7550dc8f12))
* schedule release ([2201e3c](https://github.com/dargmuesli/github-actions/commit/2201e3c2d99137c1aafe7f45a11f132ee5b31957))
* schedule release ([79b3dca](https://github.com/dargmuesli/github-actions/commit/79b3dca08b087edb2223d51d76cccba7d4df0e19))

## [1.0.0-beta.8](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.7...1.0.0-beta.8) (2023-10-17)


### Bug Fixes

* **release-semantic:** add plugin `conventional-changelog-conventionalcommits` ([ce6b4c8](https://github.com/dargmuesli/github-actions/commit/ce6b4c874987b95fe44cfc768e4397e08fe4126c))

## [1.0.0-beta.7](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.6...1.0.0-beta.7) (2023-10-17)


### ⚠ BREAKING CHANGES

* **release-semantic:** drop node setup

### Features

* **release-semantic:** drop node setup ([678b6f4](https://github.com/dargmuesli/github-actions/commit/678b6f460a0e7e437ee0499ed9c40158946f0ff1))

## [1.0.0-beta.6](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.5...1.0.0-beta.6) (2023-09-14)


### Reverts

* Revert "fix(deploy-cloudflare-pages): correct directory usage" ([4e15c9a](https://github.com/dargmuesli/github-actions/commit/4e15c9a37f45ace0c0d73487778a84830a26b9f2))

## [1.0.0-beta.5](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.4...1.0.0-beta.5) (2023-09-14)


### Bug Fixes

* **deploy-cloudflare-pages:** correct directory usage ([20e9c76](https://github.com/dargmuesli/github-actions/commit/20e9c76510e9cc5a5d554ff00a36f1d29e8829db))

## [1.0.0-beta.4](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.3...1.0.0-beta.4) (2023-09-13)


### Bug Fixes

* **docker:** tar using directory ([d44d6ad](https://github.com/dargmuesli/github-actions/commit/d44d6adbb631b8b7aeafd6f6fc5a2dcf20bcf0d6))

## [1.0.0-beta.3](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.2...1.0.0-beta.3) (2023-09-13)


### Features

* zip build artifact ([e255c02](https://github.com/dargmuesli/github-actions/commit/e255c02b698652e2df2f2adb249839d313d4319a))

## [1.0.0-beta.2](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.1...1.0.0-beta.2) (2023-09-13)


### Features

* **deploy-cloudflare-pages:** add directory parameter ([21fc8cf](https://github.com/dargmuesli/github-actions/commit/21fc8cff110ad1f3a2a213761f690e9054555b78))
* **deploy-cloudflare-pages:** deploy pull requests ([70a2a57](https://github.com/dargmuesli/github-actions/commit/70a2a57e437c6f94cf780a11d8e195f969896a14))


### Bug Fixes

* **release-schedule:** simplify run condition ([71ad0bd](https://github.com/dargmuesli/github-actions/commit/71ad0bdef489e0fd9e12f365ae96c67d3b9f83fe))
* **release-semantic:** fall back to head reference for pull requests ([5bb10e8](https://github.com/dargmuesli/github-actions/commit/5bb10e8efee6c4e31cb70e99c89073e2c974b9e9))
* **release-semantic:** revert changes ([9618cac](https://github.com/dargmuesli/github-actions/commit/9618caccf162411add737ee58703ae4db3d0d6ce))
* **release-semantic:** run for any event name ([3cac1ec](https://github.com/dargmuesli/github-actions/commit/3cac1ec9a054df4a02673ac24acb7de25c3717c2))
* schedule release ([216963f](https://github.com/dargmuesli/github-actions/commit/216963f16dbb0c294bbc7ce66c177b2908eabab2))
* schedule release ([34dcaf9](https://github.com/dargmuesli/github-actions/commit/34dcaf9cf5e763c7033e1bd81b87e99a03892adc))

## [1.0.0-beta.2](https://github.com/dargmuesli/github-actions/compare/1.0.0-beta.1...1.0.0-beta.2) (2023-09-13)


### Features

* **deploy-cloudflare-pages:** deploy pull requests ([70a2a57](https://github.com/dargmuesli/github-actions/commit/70a2a57e437c6f94cf780a11d8e195f969896a14))


### Bug Fixes

* **release-schedule:** simplify run condition ([71ad0bd](https://github.com/dargmuesli/github-actions/commit/71ad0bdef489e0fd9e12f365ae96c67d3b9f83fe))
* **release-semantic:** fall back to head reference for pull requests ([5bb10e8](https://github.com/dargmuesli/github-actions/commit/5bb10e8efee6c4e31cb70e99c89073e2c974b9e9))
* **release-semantic:** revert changes ([9618cac](https://github.com/dargmuesli/github-actions/commit/9618caccf162411add737ee58703ae4db3d0d6ce))
* **release-semantic:** run for any event name ([3cac1ec](https://github.com/dargmuesli/github-actions/commit/3cac1ec9a054df4a02673ac24acb7de25c3717c2))
* schedule release ([216963f](https://github.com/dargmuesli/github-actions/commit/216963f16dbb0c294bbc7ce66c177b2908eabab2))
* schedule release ([34dcaf9](https://github.com/dargmuesli/github-actions/commit/34dcaf9cf5e763c7033e1bd81b87e99a03892adc))

## [1.0.0-beta.1](https://github.com/dargmuesli/github-actions/compare/0.43.0...1.0.0-beta.1) (2023-09-12)


### ⚠ BREAKING CHANGES

* **docker:** differentiate ci and release build

### Features

* **docker:** differentiate ci and release build ([f6cff3f](https://github.com/dargmuesli/github-actions/commit/f6cff3f9f76187c4707129daa1fb80a7d2e971ea))

## [0.43.6](https://github.com/dargmuesli/github-actions/compare/0.43.5...0.43.6) (2023-10-18)


### Bug Fixes

* schedule release ([f3dfd13](https://github.com/dargmuesli/github-actions/commit/f3dfd13a721d5447624da10c16bf191598ed5977))

## [0.43.5](https://github.com/dargmuesli/github-actions/compare/0.43.4...0.43.5) (2023-10-11)


### Bug Fixes

* schedule release ([a0a3a2e](https://github.com/dargmuesli/github-actions/commit/a0a3a2efd5b9e0319a30a9153749b9274b2aee6c))

## [0.43.4](https://github.com/dargmuesli/github-actions/compare/0.43.3...0.43.4) (2023-10-04)


### Bug Fixes

* schedule release ([e277178](https://github.com/dargmuesli/github-actions/commit/e277178def775a4ec2dc41f2599f8c7550dc8f12))

## [0.43.3](https://github.com/dargmuesli/github-actions/compare/0.43.2...0.43.3) (2023-09-27)


### Bug Fixes

* schedule release ([2201e3c](https://github.com/dargmuesli/github-actions/commit/2201e3c2d99137c1aafe7f45a11f132ee5b31957))

## [0.43.2](https://github.com/dargmuesli/github-actions/compare/0.43.1...0.43.2) (2023-09-20)


### Bug Fixes

* schedule release ([79b3dca](https://github.com/dargmuesli/github-actions/commit/79b3dca08b087edb2223d51d76cccba7d4df0e19))

## [0.43.1](https://github.com/dargmuesli/github-actions/compare/0.43.0...0.43.1) (2023-09-13)


### Bug Fixes

* schedule release ([34dcaf9](https://github.com/dargmuesli/github-actions/commit/34dcaf9cf5e763c7033e1bd81b87e99a03892adc))

# [0.43.0](https://github.com/dargmuesli/github-actions/compare/0.42.5...0.43.0) (2023-09-12)


### Features

* **docker:** allow to specify build arguments ([183573a](https://github.com/dargmuesli/github-actions/commit/183573acecf08c0236d7279a1712020829d6c4c8))

## [0.42.5](https://github.com/dargmuesli/github-actions/compare/0.42.4...0.42.5) (2023-09-06)


### Bug Fixes

* **release-semantic:** pin node version to 20.5.1 ([562195a](https://github.com/dargmuesli/github-actions/commit/562195a42f954b5ead5586fd4cc895f61bf454eb))

## [0.42.4](https://github.com/dargmuesli/github-actions/compare/0.42.3...0.42.4) (2023-09-06)


### Bug Fixes

* schedule release ([ff8742c](https://github.com/dargmuesli/github-actions/commit/ff8742c16335a883aa0468c085d93269763a1a1f))

## [0.42.3](https://github.com/dargmuesli/github-actions/compare/0.42.2...0.42.3) (2023-08-30)


### Bug Fixes

* schedule release ([74eb8a0](https://github.com/dargmuesli/github-actions/commit/74eb8a070aabb8a67303dbc43900c5d7835331ed))

## [0.42.2](https://github.com/dargmuesli/github-actions/compare/0.42.1...0.42.2) (2023-08-30)


### Bug Fixes

* schedule release ([51ead41](https://github.com/dargmuesli/github-actions/commit/51ead4115359c1566af19e26fc3b6558d4dbe6fa))

## [0.42.1](https://github.com/dargmuesli/github-actions/compare/0.42.0...0.42.1) (2023-08-30)


### Bug Fixes

* schedule release ([d934a6c](https://github.com/dargmuesli/github-actions/commit/d934a6c1b5bf3c482fb5bfc78156204d4055d71a))

# [0.42.0](https://github.com/dargmuesli/github-actions/compare/0.41.5...0.42.0) (2023-08-29)


### Features

* **release-semantic:** beautify changelog ([355b9f6](https://github.com/dargmuesli/github-actions/commit/355b9f6e6b82ee549421238c04b0b6f0b6d7ce6e))

## [0.41.5](https://github.com/dargmuesli/github-actions/compare/0.41.4...0.41.5) (2023-08-23)


### Bug Fixes

* schedule release ([b6e4ec6](https://github.com/dargmuesli/github-actions/commit/b6e4ec6086de047422a59e648c377af26b796da6))

## [0.41.4](https://github.com/dargmuesli/github-actions/compare/0.41.3...0.41.4) (2023-08-16)


### Bug Fixes

* schedule release ([f7cde78](https://github.com/dargmuesli/github-actions/commit/f7cde789904e82dcc78c0aa2b86db29b23d22cd5))

## [0.41.3](https://github.com/dargmuesli/github-actions/compare/0.41.2...0.41.3) (2023-08-10)


### Bug Fixes

* **docker:** revert permission logic ([91ef65c](https://github.com/dargmuesli/github-actions/commit/91ef65c5360f6d9180ffbab8a35a68d0bc95bef6))

## [0.41.2](https://github.com/dargmuesli/github-actions/compare/0.41.1...0.41.2) (2023-08-10)


### Bug Fixes

* **docker:** use github context ([06bbaab](https://github.com/dargmuesli/github-actions/commit/06bbaab66236787ca9ec8c6300738857852bc7df))

## [0.41.1](https://github.com/dargmuesli/github-actions/compare/0.41.0...0.41.1) (2023-08-10)


### Bug Fixes

* **docker:** conditional permissions ([dbc24f9](https://github.com/dargmuesli/github-actions/commit/dbc24f9dfeae540b9080362c12bfc6568a241a8c))

# [0.41.0](https://github.com/dargmuesli/github-actions/compare/0.40.17...0.41.0) (2023-08-10)


### Features

* **browserslist-regex:** change default package manager to pnpm ([5f4a996](https://github.com/dargmuesli/github-actions/commit/5f4a99682d48adb8c689514ab112c4bad8be85b4))
* **release-semantic:** use next ([f0bb6cb](https://github.com/dargmuesli/github-actions/commit/f0bb6cb2391587b9f979c8f06d9ede3f1c5cb86e))
* use `PERSONAL_ACCESS_TOKEN` ([603f093](https://github.com/dargmuesli/github-actions/commit/603f093a0c84ea8ce75e1b35f3c3e628a3bebff9))

## [0.40.17](https://github.com/dargmuesli/github-actions/compare/0.40.16...0.40.17) (2023-08-09)


### Bug Fixes

* schedule release ([865a2b8](https://github.com/dargmuesli/github-actions/commit/865a2b88ec72ac3fcbcb534ca8293a608de39260))

## [0.40.16](https://github.com/dargmuesli/github-actions/compare/0.40.15...0.40.16) (2023-08-02)


### Bug Fixes

* schedule release ([5995b98](https://github.com/dargmuesli/github-actions/commit/5995b98855f9caa2a796aee992ce968a0164763d))

## [0.40.15](https://github.com/dargmuesli/github-actions/compare/0.40.14...0.40.15) (2023-07-26)


### Bug Fixes

* schedule release ([8853121](https://github.com/dargmuesli/github-actions/commit/8853121c59589a33e00ea19ed8a14322c9112a4a))

## [0.40.14](https://github.com/dargmuesli/github-actions/compare/0.40.13...0.40.14) (2023-07-19)


### Bug Fixes

* schedule release ([a7dfa22](https://github.com/dargmuesli/github-actions/commit/a7dfa2202e646236ba7b3dddf19514bf5b89488e))

## [0.40.13](https://github.com/dargmuesli/github-actions/compare/0.40.12...0.40.13) (2023-07-12)


### Bug Fixes

* schedule release ([f23c0d7](https://github.com/dargmuesli/github-actions/commit/f23c0d78530ca9de72373f24c0d0cf771050a01c))

## [0.40.12](https://github.com/dargmuesli/github-actions/compare/0.40.11...0.40.12) (2023-07-05)


### Bug Fixes

* schedule release ([b650b97](https://github.com/dargmuesli/github-actions/commit/b650b97b0186c3c8655f03c7e83164fe3bd7589a))

## [0.40.11](https://github.com/dargmuesli/github-actions/compare/0.40.10...0.40.11) (2023-06-28)


### Bug Fixes

* schedule release ([49d0230](https://github.com/dargmuesli/github-actions/commit/49d0230338974e086b9ed1e2becd951bbecda0a1))

## [0.40.10](https://github.com/dargmuesli/github-actions/compare/0.40.9...0.40.10) (2023-06-21)


### Bug Fixes

* schedule release ([fb056d3](https://github.com/dargmuesli/github-actions/commit/fb056d32eacc3c251c16186a11037df72d990caf))

## [0.40.9](https://github.com/dargmuesli/github-actions/compare/0.40.8...0.40.9) (2023-06-14)


### Bug Fixes

* schedule release ([a995d26](https://github.com/dargmuesli/github-actions/commit/a995d26a1b4ed5ca86a909c3335df3a48edaae28))

## [0.40.8](https://github.com/dargmuesli/github-actions/compare/0.40.7...0.40.8) (2023-06-07)


### Bug Fixes

* schedule release ([94037eb](https://github.com/dargmuesli/github-actions/commit/94037eb5e52df3cb8b01470155b4651b33efbbfb))

## [0.40.7](https://github.com/dargmuesli/github-actions/compare/0.40.6...0.40.7) (2023-05-31)


### Bug Fixes

* schedule release ([a746ba7](https://github.com/dargmuesli/github-actions/commit/a746ba78ac8525d51416e3139f671c6f7fb5d193))

## [0.40.6](https://github.com/dargmuesli/github-actions/compare/0.40.5...0.40.6) (2023-05-24)


### Bug Fixes

* schedule release ([3e76bea](https://github.com/dargmuesli/github-actions/commit/3e76bea473616143123bbbfb235c4d58d40e41ca))

## [0.40.5](https://github.com/dargmuesli/github-actions/compare/0.40.4...0.40.5) (2023-05-17)


### Bug Fixes

* schedule release ([6221302](https://github.com/dargmuesli/github-actions/commit/622130279f1e96953b0acc8d9c4707fc05ee0eae))

## [0.40.4](https://github.com/dargmuesli/github-actions/compare/0.40.3...0.40.4) (2023-05-15)


### Bug Fixes

* **release-semantic-next:** reenable credential removal ([05b88e2](https://github.com/dargmuesli/github-actions/commit/05b88e24a08355af058cbbbd5e574684d74360d4))

## [0.40.3](https://github.com/dargmuesli/github-actions/compare/0.40.2...0.40.3) (2023-05-14)


### Bug Fixes

* **release-semantic-next:** add output ([d05a4d5](https://github.com/dargmuesli/github-actions/commit/d05a4d5fea7f12f69375cbda7481eedaa6cb5db1))
* **release-semantic-next:** add personal access token secret ([a680c67](https://github.com/dargmuesli/github-actions/commit/a680c67021f6aa183e24d674feb8822282f78a50))

## [0.40.2](https://github.com/dargmuesli/github-actions/compare/0.40.1...0.40.2) (2023-05-14)


### Performance Improvements

* **release-semantic-next:** readd node_modules caching ([f28d048](https://github.com/dargmuesli/github-actions/commit/f28d048ac1136c7bd39639fe75ef62f14eaf5ff3))

## [0.40.1](https://github.com/dargmuesli/github-actions/compare/0.40.0...0.40.1) (2023-05-14)


### Performance Improvements

* **release-semantic-next:** remove node_modules caching ([fc9c17c](https://github.com/dargmuesli/github-actions/commit/fc9c17c2778479b0cff806d630a89a347650ac4d))

# [0.40.0](https://github.com/dargmuesli/github-actions/compare/0.39.2...0.40.0) (2023-05-14)


### Features

* **docker:** add push parameter ([e5c384b](https://github.com/dargmuesli/github-actions/commit/e5c384b47935768bfaab9a092622f984c02f709c))

## [0.39.2](https://github.com/dargmuesli/github-actions/compare/0.39.1...0.39.2) (2023-05-14)


### Bug Fixes

* **release-semantic-next:** add corepack ([c09ca27](https://github.com/dargmuesli/github-actions/commit/c09ca275f48be0d22b9cc8c34a800fe31f537625))

## [0.39.1](https://github.com/dargmuesli/github-actions/compare/0.39.0...0.39.1) (2023-05-14)


### Bug Fixes

* **semantic-release-next:** do not skip on dry run ([4272177](https://github.com/dargmuesli/github-actions/commit/427217771dce84af726fe10925d44768de541442))

# [0.39.0](https://github.com/dargmuesli/github-actions/compare/0.38.2...0.39.0) (2023-05-14)


### Features

* rework docker & semantic release ([0ca7fe7](https://github.com/dargmuesli/github-actions/commit/0ca7fe7af3448e9445773691dd764c422fa796fe))

## [0.38.2](https://github.com/dargmuesli/github-actions/compare/0.38.1...0.38.2) (2023-05-12)


### Bug Fixes

* **docker-ghcr:** exclude context from image if suffix generation ([753f5f7](https://github.com/dargmuesli/github-actions/commit/753f5f792d4ef91c11278da01356117fbc9be7ca))

## [0.38.1](https://github.com/dargmuesli/github-actions/compare/0.38.0...0.38.1) (2023-05-10)


### Bug Fixes

* **docker-ghcr:** add quotation marks ([f70601b](https://github.com/dargmuesli/github-actions/commit/f70601b6b7d9483ec0c7b833a8c09bd64eedc39a))

# [0.38.0](https://github.com/dargmuesli/github-actions/compare/0.37.5...0.38.0) (2023-05-10)


### Features

* **docker-ghcr:** add context and image id suffix ([65ea4f3](https://github.com/dargmuesli/github-actions/commit/65ea4f3d1db3f49f550b40e97d949a9211d9f83d))
* **docker-ghcr:** move registry to inputs ([ac4bfc0](https://github.com/dargmuesli/github-actions/commit/ac4bfc09e59ce078e5835a7833d4bc3c6ed4b45e))
* **docker:** remove ([1d49ab8](https://github.com/dargmuesli/github-actions/commit/1d49ab886012eadcdabbe42868c32bddbdc9bb4d))

## [0.37.5](https://github.com/dargmuesli/github-actions/compare/0.37.4...0.37.5) (2023-05-10)


### Bug Fixes

* schedule release ([7a21c92](https://github.com/dargmuesli/github-actions/commit/7a21c92f9ff309b7a67d31dc5d64c7be5712ddac))

## [0.37.4](https://github.com/dargmuesli/github-actions/compare/0.37.3...0.37.4) (2023-05-03)


### Bug Fixes

* schedule release ([06886a2](https://github.com/dargmuesli/github-actions/commit/06886a24a698dd7a0dce8d2b50f3ccd6ae6f67b0))

## [0.37.3](https://github.com/dargmuesli/github-actions/compare/0.37.2...0.37.3) (2023-04-26)


### Bug Fixes

* schedule release ([36ed923](https://github.com/dargmuesli/github-actions/commit/36ed923a8a2178542f527264099ac5bc6b0e12dc))

## [0.37.2](https://github.com/dargmuesli/github-actions/compare/0.37.1...0.37.2) (2023-04-24)


### Bug Fixes

* **release-semantic:** parse input from json ([18bb0f1](https://github.com/dargmuesli/github-actions/commit/18bb0f1067625bbaa37cb1baf30af90f1463bb79))

## [0.37.1](https://github.com/dargmuesli/github-actions/compare/0.37.0...0.37.1) (2023-04-24)


### Bug Fixes

* **release-semantic:** change input type to string ([eef7692](https://github.com/dargmuesli/github-actions/commit/eef769291d103d528e71fd64a9b0275b7ce10ff6))

# [0.37.0](https://github.com/dargmuesli/github-actions/compare/0.36.0...0.37.0) (2023-04-24)


### Features

* **release-semantic:** add node versions input ([039c978](https://github.com/dargmuesli/github-actions/commit/039c97885b46be4b03e02e7adccfc8d9bb41fd2d))

# [0.36.0](https://github.com/dargmuesli/github-actions/compare/0.35.8...0.36.0) (2023-04-24)


### Features

* **node:** update to v20 ([d2fa5cc](https://github.com/dargmuesli/github-actions/commit/d2fa5cc029c2e5bdf162c893bdfec89d7d85347b))

## [0.35.8](https://github.com/dargmuesli/github-actions/compare/0.35.7...0.35.8) (2023-04-19)


### Bug Fixes

* schedule release ([afbe6c0](https://github.com/dargmuesli/github-actions/commit/afbe6c08e10bf47672b1e2d3bd622922ff1c504a))

## [0.35.7](https://github.com/dargmuesli/github-actions/compare/0.35.6...0.35.7) (2023-04-12)


### Bug Fixes

* schedule release ([977aec5](https://github.com/dargmuesli/github-actions/commit/977aec5638d21cd5ba9526b777cb4cddcd3d0c72))

## [0.35.6](https://github.com/dargmuesli/github-actions/compare/0.35.5...0.35.6) (2023-04-05)


### Bug Fixes

* schedule release ([9bfa529](https://github.com/dargmuesli/github-actions/commit/9bfa529f17993527377faa3207981ee9f92ef945))

## [0.35.5](https://github.com/dargmuesli/github-actions/compare/0.35.4...0.35.5) (2023-03-29)


### Bug Fixes

* schedule release ([3883fa8](https://github.com/dargmuesli/github-actions/commit/3883fa86266e9754f6e04dc8e7efcdd57ccf3e44))

## [0.35.4](https://github.com/dargmuesli/github-actions/compare/0.35.3...0.35.4) (2023-03-27)


### Bug Fixes

* **release-schedule:** skip dirty check ([a4675f0](https://github.com/dargmuesli/github-actions/commit/a4675f0cb9b81a54ae45968c22dffcd04fe39dfe))

## [0.35.3](https://github.com/dargmuesli/github-actions/compare/0.35.2...0.35.3) (2023-03-27)


### Performance Improvements

* **docker-ghcr:** build artifact only if necessary ([423214f](https://github.com/dargmuesli/github-actions/commit/423214f0b30dd72dae7e2c9f0a052520fc147291))

## [0.35.2](https://github.com/dargmuesli/github-actions/compare/0.35.1...0.35.2) (2023-03-27)


### Bug Fixes

* **docker-ghcr:** add missing permissions ([f01c99c](https://github.com/dargmuesli/github-actions/commit/f01c99c3ae35a24846f470c03d4a4436775ffd09))

## [0.35.1](https://github.com/dargmuesli/github-actions/compare/0.35.0...0.35.1) (2023-03-27)


### Bug Fixes

* **docker-ghcr:** correct login action ([b7039ed](https://github.com/dargmuesli/github-actions/commit/b7039ed2bfd9ff31ca4ea21b8f92e39e2b8a42f2))

# [0.35.0](https://github.com/dargmuesli/github-actions/compare/0.34.1...0.35.0) (2023-03-27)


### Features

* **docker:** add ghcr fork ([caa7483](https://github.com/dargmuesli/github-actions/commit/caa74830e82b39b023c93337de991b6eeb605929))


### Reverts

* Revert "fix(deploy-cloudflare-pages): remove permission statement" ([5a0d650](https://github.com/dargmuesli/github-actions/commit/5a0d6503dab98cf778b39f23ea5fd1c6431b1b02))
* Revert "feat(deploy-cloudflare-pages): use custom GitHub token secret" ([71d60e3](https://github.com/dargmuesli/github-actions/commit/71d60e3b7c9caf82ac8a3adbdcbb6f7ff61be489))

## [0.34.1](https://github.com/dargmuesli/github-actions/compare/0.34.0...0.34.1) (2023-03-27)


### Bug Fixes

* **deploy-cloudflare-pages:** remove permission statement ([9906196](https://github.com/dargmuesli/github-actions/commit/9906196c31c841b2ac948e593d0d0b120da1307d))

# [0.34.0](https://github.com/dargmuesli/github-actions/compare/0.33.0...0.34.0) (2023-03-27)


### Features

* **deploy-cloudflare-pages:** use custom GitHub token secret ([4b7ca41](https://github.com/dargmuesli/github-actions/commit/4b7ca412762448115b9c7a7f82aafb5892408cf1))

# [0.33.0](https://github.com/dargmuesli/github-actions/compare/0.32.0...0.33.0) (2023-03-27)


### Features

* **release-schedule:** do empty commit ([2decf14](https://github.com/dargmuesli/github-actions/commit/2decf14bb6fcae1740497739e2dd7d13f819a08c))

# [0.32.0](https://github.com/dargmuesli/github-actions/compare/0.31.3...0.32.0) (2023-03-22)


### Features

* **node:** use lts version ([67062a7](https://github.com/dargmuesli/github-actions/commit/67062a7382fed6bf22245d773cedc35b3baa128b))

## [0.31.3](https://github.com/dargmuesli/github-actions/compare/0.31.2...0.31.3) (2023-03-22)


### Bug Fixes

* **release:** schedule release ([7a032f8](https://github.com/dargmuesli/github-actions/commit/7a032f8a8ec48de6efe090400c616aab47348b31))

## [0.31.2](https://github.com/dargmuesli/github-actions/compare/0.31.1...0.31.2) (2023-03-15)


### Bug Fixes

* **release:** schedule release ([23791c2](https://github.com/dargmuesli/github-actions/commit/23791c27800471c2419621b6ad6e335484ffbc5a))

## [0.31.1](https://github.com/dargmuesli/github-actions/compare/0.31.0...0.31.1) (2023-03-08)


### Bug Fixes

* **release:** schedule release ([839bde4](https://github.com/dargmuesli/github-actions/commit/839bde4d36f31242e65ad571f762d75065b969b8))

# [0.31.0](https://github.com/dargmuesli/github-actions/compare/0.30.0...0.31.0) (2023-03-02)


### Features

* add dargstack rgen ([b901e2c](https://github.com/dargmuesli/github-actions/commit/b901e2c0c1ee7b7078abf90ba04431e0cfd340e2))

# [0.30.0](https://github.com/dargmuesli/github-actions/compare/0.29.1...0.30.0) (2023-03-01)


### Features

* **docker:** make v3 the default ([e364631](https://github.com/dargmuesli/github-actions/commit/e36463121255c2717a3ac129482bd0ac102d6174))

## [0.29.1](https://github.com/dargmuesli/github-actions/compare/0.29.0...0.29.1) (2023-03-01)


### Bug Fixes

* **release:** schedule release ([50e1ad6](https://github.com/dargmuesli/github-actions/commit/50e1ad60d42cd49f0f1144a3ef2acfa821dad88e))

# [0.29.0](https://github.com/dargmuesli/github-actions/compare/0.28.8...0.29.0) (2023-02-28)


### Features

* **docker:** upload artifacts only for given path ([236aab1](https://github.com/dargmuesli/github-actions/commit/236aab1c2f6ec093a5282bacab02a18e8826de16))

## [0.28.8](https://github.com/dargmuesli/github-actions/compare/0.28.7...0.28.8) (2023-02-22)


### Bug Fixes

* **release:** schedule release ([90d8c31](https://github.com/dargmuesli/github-actions/commit/90d8c31477e09c11df927fe499d3840b5c25fb58))

## [0.28.7](https://github.com/dargmuesli/github-actions/compare/0.28.6...0.28.7) (2023-02-15)


### Bug Fixes

* **release:** schedule release ([f40a351](https://github.com/dargmuesli/github-actions/commit/f40a351edc89ac0ffc10c1031346f0f3614ffecf))

## [0.28.6](https://github.com/dargmuesli/github-actions/compare/0.28.5...0.28.6) (2023-02-13)


### Bug Fixes

* **release-semantic:** do not persist credentials on checkout ([75c4eee](https://github.com/dargmuesli/github-actions/commit/75c4eee58797e3f0062850ce30f1c81634d26f9b))

## [0.28.5](https://github.com/dargmuesli/github-actions/compare/0.28.4...0.28.5) (2023-02-08)


### Bug Fixes

* **release:** schedule release ([e48539b](https://github.com/dargmuesli/github-actions/commit/e48539b0448d1c420e5b9e671552125d654b1ba5))

## [0.28.4](https://github.com/dargmuesli/github-actions/compare/0.28.3...0.28.4) (2023-02-01)


### Bug Fixes

* **release:** schedule release ([1ac9cdc](https://github.com/dargmuesli/github-actions/commit/1ac9cdc0e61b999e2d2c5b82aacc95026658a304))

## [0.28.3](https://github.com/dargmuesli/github-actions/compare/0.28.2...0.28.3) (2023-01-25)


### Bug Fixes

* **release:** schedule release ([2a9deeb](https://github.com/dargmuesli/github-actions/commit/2a9deebd14b121feacac8dd32d55430815f7f24d))

## [0.28.2](https://github.com/dargmuesli/github-actions/compare/0.28.1...0.28.2) (2023-01-20)


### Bug Fixes

* **release-schedule:** fetch complete history ([a049e48](https://github.com/dargmuesli/github-actions/commit/a049e48fa73a7f61313ce01a18d6b3bdb6d63c36))

## [0.28.1](https://github.com/dargmuesli/github-actions/compare/0.28.0...0.28.1) (2023-01-20)


### Bug Fixes

* **docker:** disable caching ([b89864d](https://github.com/dargmuesli/github-actions/commit/b89864dbddf5af5f1060009c7fdcd5804f13063e))

# [0.28.0](https://github.com/dargmuesli/github-actions/compare/0.27.1...0.28.0) (2023-01-20)


### Features

* **deploy-cloudflare-pages:** add branch parameter ([fb06f22](https://github.com/dargmuesli/github-actions/commit/fb06f229e376f2eab2a28adf3a998818f9150fbd))

## [0.27.1](https://github.com/dargmuesli/github-actions/compare/0.27.0...0.27.1) (2023-01-19)


### Bug Fixes

* **docker:** correct cache target ([a261200](https://github.com/dargmuesli/github-actions/commit/a2612001b8dff7941d50c430642c2fd2333cc69c))

# [0.27.0](https://github.com/dargmuesli/github-actions/compare/0.26.0...0.27.0) (2023-01-19)


### Bug Fixes

* correct errors ([79029e4](https://github.com/dargmuesli/github-actions/commit/79029e477d1b4c3f6bbdb97759753cc0f5bb3777))


### Features

* **ci:** use actionlint ([0d02621](https://github.com/dargmuesli/github-actions/commit/0d02621f950b4f154c08bc75886f146b323782d9))

# [0.26.0](https://github.com/dargmuesli/github-actions/compare/0.25.8...0.26.0) (2023-01-19)


### Bug Fixes

* **browserslist-regex:** disable fetch depth 0 ([29db7f0](https://github.com/dargmuesli/github-actions/commit/29db7f04dd9fdf5c25b8f4f7c49d12f80dbc99dd))
* correct parameters ([6859799](https://github.com/dargmuesli/github-actions/commit/68597993dc00c2706b0d0d024e6d850d9f5a46ed))
* **deploy-cloudflare-pages:** correct indentation ([921516a](https://github.com/dargmuesli/github-actions/commit/921516a0e6033d4d97f6e18c09daf546bdb37dc5))


### Features

* add deploy cloudflare pages workflow ([ae41cb5](https://github.com/dargmuesli/github-actions/commit/ae41cb5266b8081ac3516b2db6806c5d6f18ee0d))

## [0.25.8](https://github.com/dargmuesli/github-actions/compare/0.25.7...0.25.8) (2023-01-19)


### Bug Fixes

* **docker:** add load option ([2b89e30](https://github.com/dargmuesli/github-actions/commit/2b89e303ad7906cd7b2ce3c3ce26c3b04e50a41d))

## [0.25.7](https://github.com/dargmuesli/github-actions/compare/0.25.6...0.25.7) (2023-01-19)


### Bug Fixes

* **docker:** correct cache-to ([3554c0c](https://github.com/dargmuesli/github-actions/commit/3554c0c2238659585c7e072afd7fb19aed19a80e))

## [0.25.6](https://github.com/dargmuesli/github-actions/compare/0.25.5...0.25.6) (2023-01-19)


### Bug Fixes

* **docker:** correct build target ([085af71](https://github.com/dargmuesli/github-actions/commit/085af71094ce27377e15dbfcbffc26d7ad056fa1))

## [0.25.5](https://github.com/dargmuesli/github-actions/compare/0.25.4...0.25.5) (2023-01-19)


### Bug Fixes

* **docker:** correct conditional ([336d9ed](https://github.com/dargmuesli/github-actions/commit/336d9ed47f1467ad67746519ab000ecbd383a857))

## [0.25.4](https://github.com/dargmuesli/github-actions/compare/0.25.3...0.25.4) (2023-01-19)


### Bug Fixes

* **docker:** use path context ([d7f6981](https://github.com/dargmuesli/github-actions/commit/d7f69810c6f95b6b5d42913072d8a0438fd20e53))

## [0.25.3](https://github.com/dargmuesli/github-actions/compare/0.25.2...0.25.3) (2023-01-19)


### Bug Fixes

* **docker:** correct environment ([7d298b6](https://github.com/dargmuesli/github-actions/commit/7d298b65c162df957f323fc2fb13535bc85f8ad8))

## [0.25.2](https://github.com/dargmuesli/github-actions/compare/0.25.1...0.25.2) (2023-01-19)


### Bug Fixes

* **docker:** correct names ([f317894](https://github.com/dargmuesli/github-actions/commit/f317894f0964380ff9c81d5665e291714db06379))

## [0.25.1](https://github.com/dargmuesli/github-actions/compare/0.25.0...0.25.1) (2023-01-19)


### Bug Fixes

* **docker:** remove unnecessary ids ([8375992](https://github.com/dargmuesli/github-actions/commit/837599205c2c3a78aae5ffe592bc5aa40d4233d4))

# [0.25.0](https://github.com/dargmuesli/github-actions/compare/0.24.2...0.25.0) (2023-01-19)


### Features

* add docker 3 ([13c7341](https://github.com/dargmuesli/github-actions/commit/13c7341fe8ff6c5ab1813d2be1a0bbebe5fff0b9))

## [0.24.2](https://github.com/dargmuesli/github-actions/compare/0.24.1...0.24.2) (2023-01-19)


### Bug Fixes

* **release-schedule:** randomize cron day ([0d86a98](https://github.com/dargmuesli/github-actions/commit/0d86a9845ba950b554594fcd0890d3428c478f6c))
* **release-schedule:** set debounce default as variable ([9a844b0](https://github.com/dargmuesli/github-actions/commit/9a844b04a752f976693318bfa4d2696833c9b8ea))

## [0.24.1](https://github.com/dargmuesli/github-actions/compare/0.24.0...0.24.1) (2023-01-19)


### Reverts

* Revert "feat: add release-github" ([5c56202](https://github.com/dargmuesli/github-actions/commit/5c56202bd9b56bc01d4f0817cd4eda86eca9aad7))

# [0.24.0](https://github.com/dargmuesli/github-actions/compare/0.23.3...0.24.0) (2023-01-19)


### Features

* add release-github ([a59c361](https://github.com/dargmuesli/github-actions/commit/a59c3613c0f15022d23dfcbfcb016c14a9c82c16))

## [0.23.3](https://github.com/dargmuesli/github-actions/compare/0.23.2...0.23.3) (2023-01-17)


### Bug Fixes

* **browserslist-regex:** update to v2.3.0 ([8b0b6dc](https://github.com/dargmuesli/github-actions/commit/8b0b6dcef2e6d21352bebbaee15d8ffccda79a5c))

## [0.23.2](https://github.com/dargmuesli/github-actions/compare/0.23.1...0.23.2) (2023-01-16)


### Bug Fixes

* **release:** schedule release ([72f581e](https://github.com/dargmuesli/github-actions/commit/72f581ed731caa0554f0d5f9b5db3392b1aa48bd))

## [0.23.1](https://github.com/dargmuesli/github-actions/compare/0.23.0...0.23.1) (2023-01-13)


### Bug Fixes

* **release-schedule:** add missing job names ([07f0aeb](https://github.com/dargmuesli/github-actions/commit/07f0aebff0392dec7fbc0d2893e1334ebc588831))

# [0.23.0](https://github.com/dargmuesli/github-actions/compare/0.22.3...0.23.0) (2023-01-12)


### Features

* **docker:** add image id as optional input ([dff3a7e](https://github.com/dargmuesli/github-actions/commit/dff3a7e17f4be505869a9f3ffe934875c804fc0a))

## [0.22.3](https://github.com/dargmuesli/github-actions/compare/0.22.2...0.22.3) (2023-01-09)


### Bug Fixes

* **release:** schedule release ([5fa533d](https://github.com/dargmuesli/github-actions/commit/5fa533de1b4c0a7d7292cc93bd5ced3ae6d33cda))

## [0.22.2](https://github.com/dargmuesli/github-actions/compare/0.22.1...0.22.2) (2023-01-02)


### Bug Fixes

* **release:** schedule release ([a25f892](https://github.com/dargmuesli/github-actions/commit/a25f892b7cdead39e5b7f42c2f0059df1ae9c5a2))

## [0.22.1](https://github.com/dargmuesli/github-actions/compare/0.22.0...0.22.1) (2022-12-27)


### Bug Fixes

* **release-assets:** zip with symlinks ([3048a33](https://github.com/dargmuesli/github-actions/commit/3048a33bcd53cb6239341e62581de10caebae5e9))

# [0.22.0](https://github.com/dargmuesli/github-actions/compare/0.21.2...0.22.0) (2022-12-27)


### Bug Fixes

* **release:** schedule release ([432e2cc](https://github.com/dargmuesli/github-actions/commit/432e2cc27d0a5bfbd53e92c5b379a163b6f051f4))


### Features

* **package:** switch to pnpm ([fdef4b8](https://github.com/dargmuesli/github-actions/commit/fdef4b82efe045f4ca9a52de9f9ff5282ecd7e1a))

## [0.21.2](https://github.com/dargmuesli/github-actions/compare/0.21.1...0.21.2) (2022-12-22)


### Bug Fixes

* **release-semantic:** checkout git first ([65259db](https://github.com/dargmuesli/github-actions/commit/65259db0d1f735b8f010422d2ba140c103437f73))

## [0.21.1](https://github.com/dargmuesli/github-actions/compare/0.21.0...0.21.1) (2022-12-22)


### Bug Fixes

* enable corepack before node setup ([a5623b7](https://github.com/dargmuesli/github-actions/commit/a5623b7a801c3d4609a8a56b267c89c4a3306321))

# [0.21.0](https://github.com/dargmuesli/github-actions/compare/0.20.8...0.21.0) (2022-12-22)


### Features

* **browserslist-regex:** rename cache to package manager ([0548499](https://github.com/dargmuesli/github-actions/commit/0548499fac46f3054f5590fc2653c0eb97f3dc72))
* **browserslist-regex:** update node to v19 ([f2503d4](https://github.com/dargmuesli/github-actions/commit/f2503d4a792689cbbe377f37ae4bb8d010463c79))

## [0.20.8](https://github.com/dargmuesli/github-actions/compare/0.20.7...0.20.8) (2022-12-19)


### Bug Fixes

* **release:** schedule release ([386beaa](https://github.com/dargmuesli/github-actions/commit/386beaa13c022706c00c100441b73f99affb7cb4))

## [0.20.7](https://github.com/dargmuesli/github-actions/compare/0.20.6...0.20.7) (2022-12-13)


### Bug Fixes

* **commitlint:** allow long body lines on ci ([81e0831](https://github.com/dargmuesli/github-actions/commit/81e0831184db0df9d2332dbfb4850ac4672ea193))

## [0.20.6](https://github.com/dargmuesli/github-actions/compare/0.20.5...0.20.6) (2022-12-12)


### Bug Fixes

* **release-semantic:** align names ([b528f63](https://github.com/dargmuesli/github-actions/commit/b528f63368c594aa5010539491dbcba35e4a7470))

## [0.20.5](https://github.com/dargmuesli/github-actions/compare/0.20.4...0.20.5) (2022-12-12)


### Bug Fixes

* **release:** schedule release ([d2ffc4c](https://github.com/dargmuesli/github-actions/commit/d2ffc4c96129eff2beb1a425b860572214cd63fc))

## [0.20.4](https://github.com/dargmuesli/github-actions/compare/0.20.3...0.20.4) (2022-12-08)


### Bug Fixes

* **release-semantic:** extract validation to separate job ([5705d17](https://github.com/dargmuesli/github-actions/commit/5705d172db0a36f3b9ab72716e8cd3da3286d2c4))

## [0.20.3](https://github.com/dargmuesli/github-actions/compare/0.20.2...0.20.3) (2022-12-08)


### Bug Fixes

* **release-semantic:** install dependencies ([2d53050](https://github.com/dargmuesli/github-actions/commit/2d530505fd7bc35707c025274941fc605e8813a5))

## [0.20.2](https://github.com/dargmuesli/github-actions/compare/0.20.1...0.20.2) (2022-12-08)


### Bug Fixes

* **release-semantic:** add quotation marks ([d3b04d1](https://github.com/dargmuesli/github-actions/commit/d3b04d1cc5ccb6435316b035465cd1911cb9a639))

## [0.20.1](https://github.com/dargmuesli/github-actions/compare/0.20.0...0.20.1) (2022-12-07)


### Bug Fixes

* **release-schedule:** revert removal of job outputs ([0ffeb23](https://github.com/dargmuesli/github-actions/commit/0ffeb230918ebbd874e42516c645ec1267a665e8))

# [0.20.0](https://github.com/dargmuesli/github-actions/compare/0.19.12...0.20.0) (2022-12-05)


### Features

* **docker:** add architectures input ([9bc9ade](https://github.com/dargmuesli/github-actions/commit/9bc9ade2e868adfc1a78180c84a35e06a1dfe98d))

## [0.19.12](https://github.com/dargmuesli/github-actions/compare/0.19.11...0.19.12) (2022-12-04)


### Bug Fixes

* use environment files ([62e2fa5](https://github.com/dargmuesli/github-actions/commit/62e2fa51906de1b2b5556a5869933e1444150108))

## [0.19.11](https://github.com/dargmuesli/github-actions/compare/0.19.10...0.19.11) (2022-11-28)


### Bug Fixes

* **release:** schedule release ([bf2ed89](https://github.com/dargmuesli/github-actions/commit/bf2ed89590c649f08f31498f95716f06dd0addea))

## [0.19.10](https://github.com/dargmuesli/github-actions/compare/0.19.9...0.19.10) (2022-11-22)


### Reverts

* Revert "fix(docker): login to docker hub only on master" ([9598990](https://github.com/dargmuesli/github-actions/commit/95989905d3c3270d3cb059829f8736af8dfe0ad9))

## [0.19.9](https://github.com/dargmuesli/github-actions/compare/0.19.8...0.19.9) (2022-11-21)


### Bug Fixes

* **release:** schedule release ([04f484c](https://github.com/dargmuesli/github-actions/commit/04f484c97516176a0a71ca40663f48d2c32b688c))

## [0.19.8](https://github.com/dargmuesli/github-actions/compare/0.19.7...0.19.8) (2022-11-14)


### Bug Fixes

* **release:** schedule release ([9541de1](https://github.com/dargmuesli/github-actions/commit/9541de1949274468ad3fe77f496676574cf1c04d))

## [0.19.7](https://github.com/dargmuesli/github-actions/compare/0.19.6...0.19.7) (2022-11-08)


### Bug Fixes

* **docker:** login to docker hub only on master ([00496e4](https://github.com/dargmuesli/github-actions/commit/00496e4e85019b02d159fcc3d23fd8c5b9a4d9a6))

## [0.19.6](https://github.com/dargmuesli/github-actions/compare/0.19.5...0.19.6) (2022-11-07)


### Bug Fixes

* **release:** schedule release ([3ca6473](https://github.com/dargmuesli/github-actions/commit/3ca6473cbde73cc85b79be768982175a97dcae11))

## [0.19.5](https://github.com/dargmuesli/github-actions/compare/0.19.4...0.19.5) (2022-10-31)


### Bug Fixes

* **release:** schedule release ([8ff33aa](https://github.com/dargmuesli/github-actions/commit/8ff33aa5e0e83d4050a01bcc27d4faf66836435d))

## [0.19.4](https://github.com/dargmuesli/github-actions/compare/0.19.3...0.19.4) (2022-10-26)


### Bug Fixes

* **browserlist-regex:** remove pnpm silent argument ([908f2d8](https://github.com/dargmuesli/github-actions/commit/908f2d8212d6daaad3c0d198bf6a881d0e9404e4))

## [0.19.3](https://github.com/dargmuesli/github-actions/compare/0.19.2...0.19.3) (2022-10-26)


### Bug Fixes

* **browserlist-regex:** correct step id ([3012f72](https://github.com/dargmuesli/github-actions/commit/3012f72c749638d0132403ff07843b04e681bc49))

## [0.19.2](https://github.com/dargmuesli/github-actions/compare/0.19.1...0.19.2) (2022-10-26)


### Bug Fixes

* **browserlist-regex:** support different directories for module type ([bb04058](https://github.com/dargmuesli/github-actions/commit/bb040580cc6cf81ca0227bcba2ea796905601fea))

## [0.19.1](https://github.com/dargmuesli/github-actions/compare/0.19.0...0.19.1) (2022-10-24)


### Bug Fixes

* **release:** schedule release ([baccfc3](https://github.com/dargmuesli/github-actions/commit/baccfc37eadc816d0795bbf031f1165ebc2db651))

# [0.19.0](https://github.com/dargmuesli/github-actions/compare/0.18.0...0.19.0) (2022-10-18)


### Features

* **browserlist-regex:** support module type ([8718b3f](https://github.com/dargmuesli/github-actions/commit/8718b3fc98390bbafb42aa5ca1fe5ae754a17edf))

# [0.18.0](https://github.com/dargmuesli/github-actions/compare/0.17.14...0.18.0) (2022-10-17)


### Features

* **release-semantic:** allow more branch names ([edd64b0](https://github.com/dargmuesli/github-actions/commit/edd64b0e2c89e27670465407146424b6ae0a8edf))

## [0.17.14](https://github.com/dargmuesli/github-actions/compare/0.17.13...0.17.14) (2022-10-17)


### Bug Fixes

* **release:** schedule release ([581b14b](https://github.com/dargmuesli/github-actions/commit/581b14bc22cd31a49027751e1b7c49ce0fe7d012))

## [0.17.13](https://github.com/dargmuesli/github-actions/compare/0.17.12...0.17.13) (2022-10-10)


### Bug Fixes

* **release:** schedule release ([97bdc00](https://github.com/dargmuesli/github-actions/commit/97bdc00bb2098e33b37226c26c3bc9a42832beb6))

## [0.17.12](https://github.com/dargmuesli/github-actions/compare/0.17.11...0.17.12) (2022-10-05)


### Bug Fixes

* **docker:** remove ref from checkout ([79642bc](https://github.com/dargmuesli/github-actions/commit/79642bcdd7851ce6f7057a2dfa7164d0bf0a1e11))

## [0.17.11](https://github.com/dargmuesli/github-actions/compare/0.17.10...0.17.11) (2022-10-03)


### Bug Fixes

* **release:** schedule release ([125fb49](https://github.com/dargmuesli/github-actions/commit/125fb49a50ac22b71cbc96da11e6a7277d305c99))

## [0.17.10](https://github.com/dargmuesli/github-actions/compare/0.17.9...0.17.10) (2022-09-26)


### Bug Fixes

* **release:** schedule release ([cf10c99](https://github.com/dargmuesli/github-actions/commit/cf10c9961bafa7dc31491266f85a033fea375343))

## [0.17.9](https://github.com/dargmuesli/github-actions/compare/0.17.8...0.17.9) (2022-09-19)


### Bug Fixes

* **release:** schedule release ([12f5188](https://github.com/dargmuesli/github-actions/commit/12f51885c02cc4446955076b7cda1d2194a13f28))

## [0.17.8](https://github.com/dargmuesli/github-actions/compare/0.17.7...0.17.8) (2022-09-12)


### Bug Fixes

* **release:** schedule release ([262f6b0](https://github.com/dargmuesli/github-actions/commit/262f6b0c74df94c6c465b0644b831347a63e803c))

## [0.17.7](https://github.com/dargmuesli/github-actions/compare/0.17.6...0.17.7) (2022-09-05)


### Bug Fixes

* **release:** schedule release ([dc3b92b](https://github.com/dargmuesli/github-actions/commit/dc3b92b26e367a6d1a7170645c2ce4762e868a83))

## [0.17.6](https://github.com/dargmuesli/github-actions/compare/0.17.5...0.17.6) (2022-08-29)


### Bug Fixes

* **release:** schedule release ([4651216](https://github.com/dargmuesli/github-actions/commit/46512169014bdc7b1bed5863d99d2e4a42e498f6))

## [0.17.5](https://github.com/dargmuesli/github-actions/compare/0.17.4...0.17.5) (2022-08-22)


### Bug Fixes

* **release:** schedule release ([688a079](https://github.com/dargmuesli/github-actions/commit/688a07927cd981972336eff79449646910c83173))

## [0.17.4](https://github.com/dargmuesli/github-actions/compare/0.17.3...0.17.4) (2022-08-15)


### Bug Fixes

* **release:** schedule release ([c97b351](https://github.com/dargmuesli/github-actions/commit/c97b35128c441ceebeb720089a2e6ba8b1bc6569))

## [0.17.3](https://github.com/dargmuesli/github-actions/compare/0.17.2...0.17.3) (2022-08-08)


### Bug Fixes

* **release:** schedule release ([afd907d](https://github.com/dargmuesli/github-actions/commit/afd907da195c24789737b8936a4cb1d4d1cff5c0))

## [0.17.2](https://github.com/dargmuesli/github-actions/compare/0.17.1...0.17.2) (2022-08-01)


### Bug Fixes

* **release:** schedule release ([d2f6a3b](https://github.com/dargmuesli/github-actions/commit/d2f6a3b8b991c931079645427b66490c023fb63a))

## [0.17.1](https://github.com/dargmuesli/github-actions/compare/0.17.0...0.17.1) (2022-07-26)


### Bug Fixes

* **browserslist:** add setup action ([4ff00b0](https://github.com/dargmuesli/github-actions/commit/4ff00b02b5240a40b8804fb0d57c3a119d5f8012))

# [0.17.0](https://github.com/dargmuesli/github-actions/compare/0.16.20...0.17.0) (2022-07-26)


### Features

* **browserslist-regex:** support (p)npm ([94446e4](https://github.com/dargmuesli/github-actions/commit/94446e4dda21ac1f460a296efb7b445836b9b768))

## [0.16.20](https://github.com/dargmuesli/github-actions/compare/0.16.19...0.16.20) (2022-07-25)


### Bug Fixes

* **release:** schedule release ([014990d](https://github.com/dargmuesli/github-actions/commit/014990df51a87efa00de5fd6365395ef2ba73f6c))

## [0.16.19](https://github.com/dargmuesli/github-actions/compare/0.16.18...0.16.19) (2022-07-18)


### Bug Fixes

* **release:** schedule release ([eaca65a](https://github.com/dargmuesli/github-actions/commit/eaca65a8fd4b92b3ed424dc66f156f46b93c7873))

## [0.16.18](https://github.com/dargmuesli/github-actions/compare/0.16.17...0.16.18) (2022-07-11)


### Bug Fixes

* **release:** schedule release ([054a966](https://github.com/dargmuesli/github-actions/commit/054a9665030b28cbd28df00ea854c925608e4a48))

## [0.16.17](https://github.com/dargmuesli/github-actions/compare/0.16.16...0.16.17) (2022-07-04)


### Bug Fixes

* **release:** schedule release ([98297fc](https://github.com/dargmuesli/github-actions/commit/98297fc8c35385690311490921e8532367e0176c))

## [0.16.16](https://github.com/dargmuesli/github-actions/compare/0.16.15...0.16.16) (2022-06-27)


### Bug Fixes

* **release:** schedule release ([76b41c0](https://github.com/dargmuesli/github-actions/commit/76b41c0ef7fe629c6e5ecd7819dec2eed4caf3d0))

## [0.16.15](https://github.com/dargmuesli/github-actions/compare/0.16.14...0.16.15) (2022-06-20)


### Bug Fixes

* **release:** schedule release ([83764bf](https://github.com/dargmuesli/github-actions/commit/83764bf960992207fd416277bc48555a716f8221))

## [0.16.14](https://github.com/dargmuesli/github-actions/compare/0.16.13...0.16.14) (2022-06-13)


### Bug Fixes

* **release:** schedule release ([2293ebb](https://github.com/dargmuesli/github-actions/commit/2293ebb8ddfbc9fc4a3a8206fe0922fd06bc2d6a))

## [0.16.13](https://github.com/dargmuesli/github-actions/compare/0.16.12...0.16.13) (2022-06-07)


### Bug Fixes

* **docker2:** add push enabling flag ([07133fe](https://github.com/dargmuesli/github-actions/commit/07133feaa3e7d041fc2c90a5fb58a460c8879b0c))

## [0.16.12](https://github.com/dargmuesli/github-actions/compare/0.16.11...0.16.12) (2022-06-07)


### Bug Fixes

* **docker2:** update dargmuesli/docker-build-cache... to v1.14.0 ([1f4a5b8](https://github.com/dargmuesli/github-actions/commit/1f4a5b8f5a0bce2a3de3578fe5c01b05e988e359))

## [0.16.11](https://github.com/dargmuesli/github-actions/compare/0.16.10...0.16.11) (2022-06-06)


### Bug Fixes

* **docker2:** update dargmuesli/docker-build-cache... to v1.13.0 ([b99faa6](https://github.com/dargmuesli/github-actions/commit/b99faa62dca6629ef4802da59239cd54ffd18f4e))

## [0.16.10](https://github.com/dargmuesli/github-actions/compare/0.16.9...0.16.10) (2022-06-06)


### Bug Fixes

* **docker2:** update dargmuesli/docker-build-cache... to v1.12.0 ([ed26331](https://github.com/dargmuesli/github-actions/commit/ed26331d1eb65477bc679bed0239d55f539a42cb))

## [0.16.9](https://github.com/dargmuesli/github-actions/compare/0.16.8...0.16.9) (2022-06-06)


### Bug Fixes

* **docker2:** use multiple tag prefixes ([f0ced6f](https://github.com/dargmuesli/github-actions/commit/f0ced6fcfc8f5bacd039af5ff8fa3f6cc5b54760))

## [0.16.8](https://github.com/dargmuesli/github-actions/compare/0.16.7...0.16.8) (2022-06-06)


### Bug Fixes

* **docker2:** update dargmuesli/docker-build-cache... to v1.11.0 ([949314a](https://github.com/dargmuesli/github-actions/commit/949314aaf269f24a183dfaf179bb103ad13bac60))

## [0.16.7](https://github.com/dargmuesli/github-actions/compare/0.16.6...0.16.7) (2022-06-06)


### Bug Fixes

* **release:** schedule release ([61c1805](https://github.com/dargmuesli/github-actions/commit/61c1805955b76fcbb36a14e70fb5b481e6fd2652))

## [0.16.6](https://github.com/dargmuesli/github-actions/compare/0.16.5...0.16.6) (2022-06-06)


### Bug Fixes

* **docker2:** update dargmuesli/docker-build-cache... to v1.10.0 ([1819286](https://github.com/dargmuesli/github-actions/commit/18192862953b2da0d57072b5101c12e339038068))

## [0.16.5](https://github.com/dargmuesli/github-actions/compare/0.16.4...0.16.5) (2022-06-06)


### Bug Fixes

* **docker2:** switch to dargmuesli/docker-build-cache-config-action ([1b9a48b](https://github.com/dargmuesli/github-actions/commit/1b9a48bf79d4c4264bb68ec9127846f26d31702b))

## [0.16.4](https://github.com/dargmuesli/github-actions/compare/0.16.3...0.16.4) (2022-06-05)


### Bug Fixes

* **docker2:** use tag prefix ([740be75](https://github.com/dargmuesli/github-actions/commit/740be75901458eb629787b8b8aef3f9054cfbe6f))

## [0.16.3](https://github.com/dargmuesli/github-actions/compare/0.16.2...0.16.3) (2022-06-04)


### Bug Fixes

* **docker2:** use slash instead of colon ([140da19](https://github.com/dargmuesli/github-actions/commit/140da19e9c53213272c752bb5f69df038a60730a))

## [0.16.2](https://github.com/dargmuesli/github-actions/compare/0.16.1...0.16.2) (2022-06-04)


### Bug Fixes

* **docker2:** push when tags available ([98a3e16](https://github.com/dargmuesli/github-actions/commit/98a3e1601e6c186b292b86a96f6572f75919c591))

## [0.16.1](https://github.com/dargmuesli/github-actions/compare/0.16.0...0.16.1) (2022-06-04)


### Bug Fixes

* **docker2:** use int128/docker-build-cache-config-action ([7f0c2e3](https://github.com/dargmuesli/github-actions/commit/7f0c2e3513b9cfeade25e2f4e02381e2ca9e1213))

# [0.16.0](https://github.com/dargmuesli/github-actions/compare/0.15.4...0.16.0) (2022-06-04)


### Features

* **docker:** add version 2 ([694e31d](https://github.com/dargmuesli/github-actions/commit/694e31d4b47dc41e800982b56007a64669155b1a))

## [0.15.4](https://github.com/dargmuesli/github-actions/compare/0.15.3...0.15.4) (2022-05-30)


### Bug Fixes

* **release-schedule:** correct boolean input ([fe94d34](https://github.com/dargmuesli/github-actions/commit/fe94d348d081e54e7c1c6ba5030b43b2fdc2d7bb))

## [0.15.3](https://github.com/dargmuesli/github-actions/compare/0.15.2...0.15.3) (2022-05-30)


### Bug Fixes

* **release:** schedule release ([c6b8045](https://github.com/dargmuesli/github-actions/commit/c6b804590c27573e210f67ddeba234323125f118))

## [0.15.2](https://github.com/dargmuesli/github-actions/compare/0.15.1...0.15.2) (2022-05-29)


### Bug Fixes

* **browserslist-regex:** add yarn's silent flag ([9e1fc22](https://github.com/dargmuesli/github-actions/commit/9e1fc22b5395692d8fffb3c8836823dfc47d0b19))

## [0.15.1](https://github.com/dargmuesli/github-actions/compare/0.15.0...0.15.1) (2022-05-29)


### Bug Fixes

* **browserslist-regex:** add missing yarn command ([fc083ad](https://github.com/dargmuesli/github-actions/commit/fc083ad3576b663f2bed83ceb00b0221a178d67e))

# [0.15.0](https://github.com/dargmuesli/github-actions/compare/0.14.0...0.15.0) (2022-05-29)


### Features

* **browserslist-regex:** use directory ([6a791b9](https://github.com/dargmuesli/github-actions/commit/6a791b9576fbbeeafa4d5fa5e22177ae3355f6d2))

# [0.14.0](https://github.com/dargmuesli/github-actions/compare/0.13.0...0.14.0) (2022-05-29)


### Features

* **browserslist-regex:** make eslint configurable ([e7a18da](https://github.com/dargmuesli/github-actions/commit/e7a18da243dc9b8c44e8983eb7ae26fdc35aec35))

# [0.13.0](https://github.com/dargmuesli/github-actions/compare/0.12.2...0.13.0) (2022-05-29)


### Features

* **browserslist-regex:** add eslint ([1e65b0f](https://github.com/dargmuesli/github-actions/commit/1e65b0fc2d5076a9c3d655b8bd365b323c975824))

## [0.12.2](https://github.com/dargmuesli/github-actions/compare/0.12.1...0.12.2) (2022-05-29)


### Bug Fixes

* **browserslist-regex:** add browserslist-useragent-regexp ([d37c04b](https://github.com/dargmuesli/github-actions/commit/d37c04b9a82c4a8c128369e9efdc89c18a89967c))

## [0.12.1](https://github.com/dargmuesli/github-actions/compare/0.12.0...0.12.1) (2022-05-29)


### Bug Fixes

* **browserslist-regex:** use environment variable ([24a3f49](https://github.com/dargmuesli/github-actions/commit/24a3f493ab06911d6010e5bae78c107db2555a4f))

# [0.12.0](https://github.com/dargmuesli/github-actions/compare/0.11.7...0.12.0) (2022-05-29)


### Features

* **workflows:** add browserslist-regex ([a1fd4b5](https://github.com/dargmuesli/github-actions/commit/a1fd4b51e34b421e53a83d46f614855f9bc8c3f0))

## [0.11.7](https://github.com/dargmuesli/github-actions/compare/0.11.6...0.11.7) (2022-05-23)


### Bug Fixes

* **release:** schedule release ([ebd0433](https://github.com/dargmuesli/github-actions/commit/ebd04337d86cf8689ad6627a221b624ccc2e97a2))

## [0.11.6](https://github.com/dargmuesli/github-actions/compare/0.11.5...0.11.6) (2022-05-16)


### Bug Fixes

* **release:** schedule release ([7770ad0](https://github.com/dargmuesli/github-actions/commit/7770ad0b8d9a6a342f14da938977a74f1ef1115f))

## [0.11.5](https://github.com/dargmuesli/github-actions/compare/0.11.4...0.11.5) (2022-05-09)


### Bug Fixes

* **release:** schedule release ([6ebd0fe](https://github.com/dargmuesli/github-actions/commit/6ebd0fe36c0963eb537c71cfcf420fc207b5eaef))

## [0.11.4](https://github.com/dargmuesli/github-actions/compare/0.11.3...0.11.4) (2022-05-02)


### Bug Fixes

* **release:** schedule release ([bd65b62](https://github.com/dargmuesli/github-actions/commit/bd65b62984e869301170635539299cac7cdb3e9d))

## [0.11.3](https://github.com/dargmuesli/github-actions/compare/0.11.2...0.11.3) (2022-04-25)


### Bug Fixes

* **release:** schedule release ([afafde0](https://github.com/dargmuesli/github-actions/commit/afafde09c0c48ac15aa97b63f7a48a302e0ff325))

## [0.11.2](https://github.com/dargmuesli/github-actions/compare/0.11.1...0.11.2) (2022-04-18)


### Bug Fixes

* **docker:** add fetch depth 0 ([c2d9007](https://github.com/dargmuesli/github-actions/commit/c2d900794010f9709cdad5e1e0d7a7de999a0528))

## [0.11.1](https://github.com/dargmuesli/github-actions/compare/0.11.0...0.11.1) (2022-04-18)


### Bug Fixes

* **docker:** add missing line connector ([ac3f430](https://github.com/dargmuesli/github-actions/commit/ac3f43035e6e044987c3d177d006fcd0bdc3f736))

# [0.11.0](https://github.com/dargmuesli/github-actions/compare/0.10.3...0.11.0) (2022-04-18)


### Features

* **docker:** add ci build argument ([b48bfc2](https://github.com/dargmuesli/github-actions/commit/b48bfc2a8c4237c528568d8bbacd90575ceb7980))

## [0.10.3](https://github.com/dargmuesli/github-actions/compare/0.10.2...0.10.3) (2022-04-18)


### Bug Fixes

* **release:** schedule release ([b1daac7](https://github.com/dargmuesli/github-actions/commit/b1daac767d9c02691cd11e086ed1610067675b66))

## [0.10.2](https://github.com/dargmuesli/github-actions/compare/0.10.1...0.10.2) (2022-04-18)


### Bug Fixes

* **revert): "fix(docker:** add fetch depth 0" ([14aaaa7](https://github.com/dargmuesli/github-actions/commit/14aaaa7a1b67207dee2d027185c82cbc10048193))

## [0.10.1](https://github.com/dargmuesli/github-actions/compare/0.10.0...0.10.1) (2022-04-17)


### Bug Fixes

* **docker:** add fetch depth 0 ([8a670cc](https://github.com/dargmuesli/github-actions/commit/8a670cc9c5d1c9a4c62994ea6826b9503fea91b0))

# [0.10.0](https://github.com/dargmuesli/github-actions/compare/0.9.3...0.10.0) (2022-04-17)


### Features

* **docker:** remove head attachment ([7da4a9c](https://github.com/dargmuesli/github-actions/commit/7da4a9c2d612df607136017c44746d2d7bee2860))

## [0.9.3](https://github.com/dargmuesli/github-actions/compare/0.9.2...0.9.3) (2022-04-17)


### Bug Fixes

* **docker:** replace ref with sha ([b5755df](https://github.com/dargmuesli/github-actions/commit/b5755df6b95d46616b66a672cabe082d421be879))

## [0.9.2](https://github.com/dargmuesli/github-actions/compare/0.9.1...0.9.2) (2022-04-17)


### Bug Fixes

* **docker:** set head ref on PR ([5604790](https://github.com/dargmuesli/github-actions/commit/5604790dfce48f3d675a3f31a032cad13eaae1d9))

## [0.9.1](https://github.com/dargmuesli/github-actions/compare/0.9.0...0.9.1) (2022-04-17)


### Bug Fixes

* **docker:** remove fetch depth 0 ([03368a7](https://github.com/dargmuesli/github-actions/commit/03368a7fcdc94115ebdd164e96fd55a376576c45))

# [0.9.0](https://github.com/dargmuesli/github-actions/compare/0.8.0...0.9.0) (2022-04-17)


### Bug Fixes

* **docker:** correct input notation ([3a1a6b9](https://github.com/dargmuesli/github-actions/commit/3a1a6b9795c9a9ece404894fa3be8fcbf83d8492))


### Features

* **docker:** checkout with fetch depth 0 ([81e9160](https://github.com/dargmuesli/github-actions/commit/81e916075c38aa76183169d59cd98a2d45b14335))

# [0.8.0](https://github.com/dargmuesli/github-actions/compare/0.7.0...0.8.0) (2022-04-17)


### Features

* **docker:** add attach head input ([58d964b](https://github.com/dargmuesli/github-actions/commit/58d964bccc1274f7e6d5da6f384f158183152a0f))

# [0.7.0](https://github.com/dargmuesli/github-actions/compare/0.6.9...0.7.0) (2022-04-14)


### Features

* **release-schedule:** add debounce input ([3f00c86](https://github.com/dargmuesli/github-actions/commit/3f00c86ea4489d03f4e72f24ddbe158e7e6f5cb7))

## [0.6.9](https://github.com/dargmuesli/github-actions/compare/0.6.8...0.6.9) (2022-04-11)


### Bug Fixes

* **release:** schedule release ([b662943](https://github.com/dargmuesli/github-actions/commit/b66294319c32fa74e0af8ce835a81cd2c19d3dc0))

## [0.6.8](https://github.com/dargmuesli/github-actions/compare/0.6.7...0.6.8) (2022-03-28)


### Bug Fixes

* **release:** schedule release ([dadbda2](https://github.com/dargmuesli/github-actions/commit/dadbda294bda01a9be4bdcb0717ecd9c18f098d2))

## [0.6.7](https://github.com/dargmuesli/github-actions/compare/0.6.6...0.6.7) (2022-03-14)


### Bug Fixes

* **release:** schedule release ([04185ad](https://github.com/dargmuesli/github-actions/commit/04185ad707206fe8f1b731a4daf24a65e632020e))

## [0.6.6](https://github.com/dargmuesli/github-actions/compare/0.6.5...0.6.6) (2022-02-28)


### Bug Fixes

* **release:** schedule release ([6ef6077](https://github.com/dargmuesli/github-actions/commit/6ef6077c8c90a804ab2717c7e3b2d30c7a33060f))

## [0.6.5](https://github.com/dargmuesli/github-actions/compare/0.6.4...0.6.5) (2022-02-21)


### Bug Fixes

* **release:** schedule release ([173ded0](https://github.com/dargmuesli/github-actions/commit/173ded047e664b768e6b38806c6587dde42c4732))

## [0.6.4](https://github.com/dargmuesli/github-actions/compare/0.6.3...0.6.4) (2022-02-07)


### Bug Fixes

* **release:** schedule release ([5818ef7](https://github.com/dargmuesli/github-actions/commit/5818ef752484326de7f3f53c3e5faebe5d641005))

## [0.6.3](https://github.com/dargmuesli/github-actions/compare/0.6.2...0.6.3) (2022-01-24)


### Bug Fixes

* **release-schedule:** add fallback for input ([980b1b1](https://github.com/dargmuesli/github-actions/commit/980b1b12edf787939cf4e1ba1a415768d27461a3))

## [0.6.2](https://github.com/dargmuesli/github-actions/compare/0.6.1...0.6.2) (2022-01-11)


### Bug Fixes

* **ci:** use yaml linter ([9243fb6](https://github.com/dargmuesli/github-actions/commit/9243fb6834a05303be3c8caef0fcf56a73951889))

## [0.6.1](https://github.com/dargmuesli/github-actions/compare/0.6.0...0.6.1) (2022-01-11)


### Bug Fixes

* **lint-workflow-yaml:** lint yml too ([404fba8](https://github.com/dargmuesli/github-actions/commit/404fba8cb1f50412058de3f6fce41670f68642fc))

# [0.6.0](https://github.com/dargmuesli/github-actions/compare/0.5.0...0.6.0) (2022-01-11)


### Features

* add ci ([0bd364f](https://github.com/dargmuesli/github-actions/commit/0bd364f55d2488c0d2a6fe2e838efc046fe6d28d))

# [0.5.0](https://github.com/dargmuesli/github-actions/compare/0.4.0...0.5.0) (2022-01-11)


### Features

* add workflow linter ([137d82c](https://github.com/dargmuesli/github-actions/commit/137d82caed0130f01e90b5884c2d70749800c5f0))

# [0.4.0](https://github.com/dargmuesli/github-actions/compare/0.3.0...0.4.0) (2022-01-10)


### Features

* **release-assets:** add input target ([8dac6c2](https://github.com/dargmuesli/github-actions/commit/8dac6c26b0370eb1931652d684fee0f4f406104b))

# [0.3.0](https://github.com/dargmuesli/github-actions/compare/0.2.1...0.3.0) (2022-01-07)


### Features

* **release-semantic:** add npm token secret ([c03a13c](https://github.com/dargmuesli/github-actions/commit/c03a13ccc2c7a7e73fa55f24ca9563d03b1f28de))

## [0.2.1](https://github.com/dargmuesli/github-actions/compare/0.2.0...0.2.1) (2022-01-07)


### Bug Fixes

* **release-assets:** remove needs ([b3bc725](https://github.com/dargmuesli/github-actions/commit/b3bc7259b3520b9a4230655aceba583a18b7bd19))

# [0.2.0](https://github.com/dargmuesli/github-actions/compare/0.1.2...0.2.0) (2022-01-07)


### Features

* split asset release ([70cc28a](https://github.com/dargmuesli/github-actions/commit/70cc28a8e8351a30372f24d9c6615347478de1db))

## [0.1.2](https://github.com/dargmuesli/github-actions/compare/0.1.1...0.1.2) (2022-01-07)


### Bug Fixes

* correct workflow tag name ([f0109e4](https://github.com/dargmuesli/github-actions/commit/f0109e47d6ebb8c42834e6c3a3b4ab81f473c5be))

## [0.1.1](https://github.com/dargmuesli/github-actions/compare/0.1.0...0.1.1) (2022-01-07)


### Bug Fixes

* improve naming ([5a4dabd](https://github.com/dargmuesli/github-actions/commit/5a4dabd209bbc66b8fec082791a5bd13f86a3bed))

# [0.1.0](https://github.com/dargmuesli/github-actions/compare/0.0.0...0.1.0) (2022-01-07)


### Features

* add release config ([5b331a3](https://github.com/dargmuesli/github-actions/commit/5b331a38330d153ca923c31d66423a20dbabaca9))
