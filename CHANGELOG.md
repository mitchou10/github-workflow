# Changelog

## [0.6.0](https://github.com/mitchou10/github-workflow/compare/v0.5.0...v0.6.0) (2026-12-22)


### Features

* add reusable helm chart bump workflow ([8414aaa](https://github.com/mitchou10/github-workflow/commit/8414aaab382db4f366c9014bff765e441c74ddaf))

## [0.5.0](https://github.com/mitchou10/github-workflow/compare/v0.4.1...v0.5.0) (2026-11-14)


### Features

* reusable workflows to lint, render, release and sign a Helm chart ([08fc6c4](https://github.com/mitchou10/github-workflow/commit/08fc6c431e145107bb0f378ae7f62f021927fc4c))


### Bug Fixes

* let the commit lint ignore Dependabot's messages ([c3b7fed](https://github.com/mitchou10/github-workflow/commit/c3b7fed2de802c5be0cfa8c290c60becd5cf107f))

## [0.5.0-rc](https://github.com/mitchou10/github-workflow/compare/v0.4.1...v0.5.0-rc) (2026-11-14)


### Features

* reusable workflows to lint, render, release and sign a Helm chart ([920d830](https://github.com/mitchou10/github-workflow/commit/920d8303cd0ea94649535edca26bcbc593f7a3a8))


### Bug Fixes

* let the commit lint ignore Dependabot's messages ([432c260](https://github.com/mitchou10/github-workflow/commit/432c2607ae33ed3f3578e02f2bf4b84de0fb3ccb))

## [0.4.1](https://github.com/mitchou10/github-workflow/compare/v0.4.0...v0.4.1) (2026-11-04)


### Bug Fixes

* validate the type checker input before the working directory exists ([bce1277](https://github.com/mitchou10/github-workflow/commit/bce127711b2ff08aa719bd0b9e6ca3a1c043a6f0))

## [0.4.1-rc](https://github.com/mitchou10/github-workflow/compare/v0.4.0...v0.4.1-rc) (2026-11-04)


### Bug Fixes

* validate the type checker input before the working directory exists ([bb3456c](https://github.com/mitchou10/github-workflow/commit/bb3456c29c423ef76f047b4f5184d75f92d4abc3))

## [0.4.0](https://github.com/mitchou10/github-workflow/compare/v0.3.0...v0.4.0) (2026-10-12)


### Features

* add reusable python coverage workflow ([6ffa00f](https://github.com/mitchou10/github-workflow/commit/6ffa00f43848bc714e5dcb5edea6dfbdb98e344e))


### Bug Fixes

* **release-please:** name the expected value of the force-with-lease push ([237f135](https://github.com/mitchou10/github-workflow/commit/237f135f8479bf99f3541bfde476c38fc4731063))

## [0.1.0-rc.6](https://github.com/mitchou10/github-workflow/compare/v0.1.0-rc.5...v0.1.0-rc.6) (2026-10-12)


### Features

* add docker build, status gate and dependency update configuration ([d8aa18b](https://github.com/mitchou10/github-workflow/commit/d8aa18bcf1aae2e3e91361b6a2d2946ed43b1876))
* add path filter workflow ([a090f33](https://github.com/mitchou10/github-workflow/commit/a090f33ed9bdcba513d8ac41e06db6e9ad20b5ad))
* add reusable conventional commit lint workflow ([308b4a1](https://github.com/mitchou10/github-workflow/commit/308b4a1e25bdda14bc96cb01f8ecdc823e7d7fc9))
* add reusable gitleaks secret scan workflow ([fbf4e03](https://github.com/mitchou10/github-workflow/commit/fbf4e03a3947fba9ebc8b8e32ae4f8fcd258056c))
* add reusable helm chart lint workflow ([ee40cd7](https://github.com/mitchou10/github-workflow/commit/ee40cd70ba8895706bc166f4992261833189c971))
* add reusable python coverage workflow ([f921f40](https://github.com/mitchou10/github-workflow/commit/f921f404f9d2ab7dfcfe64e692b64c6c20a527d5))
* add reusable python dead code workflow (vulture) ([4caf2e6](https://github.com/mitchou10/github-workflow/commit/4caf2e6b29eb5b648046b1cd7aef65e6474a2c7f))
* add reusable python lint (ruff) and typecheck workflows ([19a51fd](https://github.com/mitchou10/github-workflow/commit/19a51fd68fba5e35060a1f177bd5a0dfd99e8314))
* add reusable release-please and sync-prerelease-branch workflows ([8b23fe0](https://github.com/mitchou10/github-workflow/commit/8b23fe0c515de80eb3132535625cbc31c9c3468e))
* add trivy scan workflow and security tab upload for gitleaks ([fcf636b](https://github.com/mitchou10/github-workflow/commit/fcf636b8f8ff87f954996b79516ad7b1ea113893))
* default ruff rules with project config and input overrides ([5f8592b](https://github.com/mitchou10/github-workflow/commit/5f8592b2941d6c710b4590fad72973a530ddfda7))
* use ty as the default type checker ([d3f005e](https://github.com/mitchou10/github-workflow/commit/d3f005e7634194e125c59203fe85a06ed060040c))


### Bug Fixes

* **release-please:** name the expected value of the force-with-lease push ([459f546](https://github.com/mitchou10/github-workflow/commit/459f54609aa36041061ae3d9698dea9e9dad9e70))
* set initial-version so the first release is 0.1.0 (rc: 0.1.0-rc.1) ([876153c](https://github.com/mitchou10/github-workflow/commit/876153c3cb7e0fa218365b10977a407c3d83ae34))

## [0.3.0](https://github.com/mitchou10/github-workflow/compare/v0.2.0...v0.3.0) (2026-09-30)


### Features

* add docker build, status gate and dependency update configuration ([d8aa18b](https://github.com/mitchou10/github-workflow/commit/d8aa18bcf1aae2e3e91361b6a2d2946ed43b1876))
* add path filter workflow ([a090f33](https://github.com/mitchou10/github-workflow/commit/a090f33ed9bdcba513d8ac41e06db6e9ad20b5ad))
* add reusable conventional commit lint workflow ([308b4a1](https://github.com/mitchou10/github-workflow/commit/308b4a1e25bdda14bc96cb01f8ecdc823e7d7fc9))
* add reusable gitleaks secret scan workflow ([fbf4e03](https://github.com/mitchou10/github-workflow/commit/fbf4e03a3947fba9ebc8b8e32ae4f8fcd258056c))
* add reusable helm chart lint workflow ([ee40cd7](https://github.com/mitchou10/github-workflow/commit/ee40cd70ba8895706bc166f4992261833189c971))
* add reusable python dead code workflow (vulture) ([4caf2e6](https://github.com/mitchou10/github-workflow/commit/4caf2e6b29eb5b648046b1cd7aef65e6474a2c7f))
* add trivy scan workflow and security tab upload for gitleaks ([fcf636b](https://github.com/mitchou10/github-workflow/commit/fcf636b8f8ff87f954996b79516ad7b1ea113893))

## [0.1.0-rc.5](https://github.com/mitchou10/github-workflow/compare/v0.1.0-rc.4...v0.1.0-rc.5) (2026-09-30)


### Features

* add path filter workflow ([bb2802f](https://github.com/mitchou10/github-workflow/commit/bb2802f0fc306bb10df48597d447ff64c9991f16))

## [0.1.0-rc.4](https://github.com/mitchou10/github-workflow/compare/v0.1.0-rc.3...v0.1.0-rc.4) (2026-09-30)


### Features

* add docker build, status gate and dependency update configuration ([0bf006f](https://github.com/mitchou10/github-workflow/commit/0bf006fb808ff3d8a7e1a9300251c0f308300cf5))
* add reusable conventional commit lint workflow ([4ff1375](https://github.com/mitchou10/github-workflow/commit/4ff137583b59e0e33ade33f2aa865ea50e20d2b4))
* add reusable gitleaks secret scan workflow ([9a7c76f](https://github.com/mitchou10/github-workflow/commit/9a7c76fc72dad3170b51e9482d00d2afc3715b97))
* add reusable helm chart lint workflow ([6b97f42](https://github.com/mitchou10/github-workflow/commit/6b97f42c3118ecbf6778503cce815bdbe917d1d9))
* add reusable python dead code workflow (vulture) ([f9055f1](https://github.com/mitchou10/github-workflow/commit/f9055f1882bc0bce92450d8dbb4426bb213a87c0))
* add reusable python lint (ruff) and typecheck workflows ([19a51fd](https://github.com/mitchou10/github-workflow/commit/19a51fd68fba5e35060a1f177bd5a0dfd99e8314))
* add reusable release-please and sync-prerelease-branch workflows ([8b23fe0](https://github.com/mitchou10/github-workflow/commit/8b23fe0c515de80eb3132535625cbc31c9c3468e))
* add trivy scan workflow and security tab upload for gitleaks ([e850fcf](https://github.com/mitchou10/github-workflow/commit/e850fcf94ac87278cd317920db495ff0564703d2))
* default ruff rules with project config and input overrides ([5f8592b](https://github.com/mitchou10/github-workflow/commit/5f8592b2941d6c710b4590fad72973a530ddfda7))
* use ty as the default type checker ([d3f005e](https://github.com/mitchou10/github-workflow/commit/d3f005e7634194e125c59203fe85a06ed060040c))


### Bug Fixes

* set initial-version so the first release is 0.1.0 (rc: 0.1.0-rc.1) ([876153c](https://github.com/mitchou10/github-workflow/commit/876153c3cb7e0fa218365b10977a407c3d83ae34))

## [0.2.0](https://github.com/mitchou10/github-workflow/compare/v0.1.0...v0.2.0) (2026-09-30)


### Features

* add reusable python lint (ruff) and typecheck workflows ([19a51fd](https://github.com/mitchou10/github-workflow/commit/19a51fd68fba5e35060a1f177bd5a0dfd99e8314))
* default ruff rules with project config and input overrides ([5f8592b](https://github.com/mitchou10/github-workflow/commit/5f8592b2941d6c710b4590fad72973a530ddfda7))
* use ty as the default type checker ([d3f005e](https://github.com/mitchou10/github-workflow/commit/d3f005e7634194e125c59203fe85a06ed060040c))

## [0.1.0-rc.3](https://github.com/mitchou10/github-workflow/compare/v0.1.0-rc.2...v0.1.0-rc.3) (2026-09-30)


### Features

* add reusable python lint (ruff) and typecheck workflows ([bc9f9ef](https://github.com/mitchou10/github-workflow/commit/bc9f9ef457e813a3c7da7ce7a5e6a9ef24f9386a))
* add reusable release-please and sync-prerelease-branch workflows ([8b23fe0](https://github.com/mitchou10/github-workflow/commit/8b23fe0c515de80eb3132535625cbc31c9c3468e))
* default ruff rules with project config and input overrides ([04b2b08](https://github.com/mitchou10/github-workflow/commit/04b2b08a8f876309d035a4a4615852a7dbfefff4))
* use ty as the default type checker ([2c1cc62](https://github.com/mitchou10/github-workflow/commit/2c1cc622be31174586a9d2fb741c173ecda4e55d))


### Bug Fixes

* set initial-version so the first release is 0.1.0 (rc: 0.1.0-rc.1) ([876153c](https://github.com/mitchou10/github-workflow/commit/876153c3cb7e0fa218365b10977a407c3d83ae34))

## 0.1.0 (2026-09-30)


### Features

* add reusable release-please and sync-prerelease-branch workflows ([8b23fe0](https://github.com/mitchou10/github-workflow/commit/8b23fe0c515de80eb3132535625cbc31c9c3468e))


### Bug Fixes

* set initial-version so the first release is 0.1.0 (rc: 0.1.0-rc.1) ([876153c](https://github.com/mitchou10/github-workflow/commit/876153c3cb7e0fa218365b10977a407c3d83ae34))

## [0.1.0-rc.2](https://github.com/mitchou10/github-workflow/compare/v0.1.0-rc.1...v0.1.0-rc.2) (2026-09-30)


### Features

* add reusable release-please and sync-prerelease-branch workflows ([1465517](https://github.com/mitchou10/github-workflow/commit/1465517e1038e7f673dddc639eafd08589069cf1))


### Bug Fixes

* set initial-version so the first release is 0.1.0 (rc: 0.1.0-rc.1) ([b90714b](https://github.com/mitchou10/github-workflow/commit/b90714b01daca09523e8c54215424fbf832336fa))

## 0.1.0-rc.1 (2026-09-30)


### Features

* add reusable release-please and sync-prerelease-branch workflows ([1465517](https://github.com/mitchou10/github-workflow/commit/1465517e1038e7f673dddc639eafd08589069cf1))


### Bug Fixes

* set initial-version so the first release is 0.1.0 (rc: 0.1.0-rc.1) ([b90714b](https://github.com/mitchou10/github-workflow/commit/b90714b01daca09523e8c54215424fbf832336fa))
