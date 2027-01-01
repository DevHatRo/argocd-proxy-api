# Changelog

## [1.2.7](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.2.6...v1.2.7) (2026-12-31)


### Bug Fixes

* **deps:** upgrade Go stdlib to 1.27.5 ([3646ee0](https://github.com/DevHatRo/argocd-proxy-api/commit/3646ee01f1c1a0c871b8ffc2075a7cf4101bf5d7))

## [1.2.6](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.2.5...v1.2.6) (2026-12-31)


### Miscellaneous

* remove dependabot ([2b198ee](https://github.com/DevHatRo/argocd-proxy-api/commit/2b198ee989059386b2972be0c279d70824ab5a83))

## [1.2.5](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.2.4...v1.2.5) (2026-12-31)


### Bug Fixes

* **deps:** upgrade golang.org/x/net to v0.64.0 ([3f249e2](https://github.com/DevHatRo/argocd-proxy-api/commit/3f249e265b861431e11cfe3b6e8b1490012eb01b))

## [1.2.4](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.2.3...v1.2.4) (2026-12-23)


### CI/CD

* **deps:** bump googleapis/release-please-action ([#53](https://github.com/DevHatRo/argocd-proxy-api/issues/53)) ([7b90e28](https://github.com/DevHatRo/argocd-proxy-api/commit/7b90e28a2785525d00dcd5cc6584dc2d1b441d2b))

## [1.2.3](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.2.2...v1.2.3) (2026-11-25)


### CI/CD

* bump actions to latest major, group Dependabot majors, distroless debian13 ([#51](https://github.com/DevHatRo/argocd-proxy-api/issues/51)) ([1474f20](https://github.com/DevHatRo/argocd-proxy-api/commit/1474f2020b722f9bab6f556ea467cc6abf14d9d0))

## [1.2.2](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.2.1...v1.2.2) (2026-11-25)


### CI/CD

* group Dependabot updates, auto-merge minor and patch, bump actions ([#49](https://github.com/DevHatRo/argocd-proxy-api/issues/49)) ([f5df3dc](https://github.com/DevHatRo/argocd-proxy-api/commit/f5df3dc7b58b32b965d04c0bc7007291b9ae62ee))

## [1.2.1](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.2.0...v1.2.1) (2026-11-25)


### Bug Fixes

* recover from revoked ArgoCD tokens, hide filtered apps as 404, move to release-please ([#42](https://github.com/DevHatRo/argocd-proxy-api/issues/42)) ([41832e7](https://github.com/DevHatRo/argocd-proxy-api/commit/41832e7b7cd45999e612a91211ee896a8d238521))

## [1.2.0](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.1.0...v1.2.0) (2026-02-17)


### Features

* add in-memory TTL cache for ArgoCD API responses ([#33](https://github.com/DevHatRo/argocd-proxy-api/issues/33)) ([daac2df](https://github.com/DevHatRo/argocd-proxy-api/commit/daac2dfdbb207cf443fce91c3acde03488ac2594))

## [1.1.0](https://github.com/DevHatRo/argocd-proxy-api/compare/v1.0.0...v1.1.0) (2026-02-17)


### Features

* add Prometheus metrics for HTTP requests, ArgoCD API calls, and token refreshes ([#31](https://github.com/DevHatRo/argocd-proxy-api/issues/31)) ([45cb7d7](https://github.com/DevHatRo/argocd-proxy-api/commit/45cb7d78fb4610d34bbb48f238fdbbed98f46080))

## [1.0.0](https://github.com/DevHatRo/argocd-proxy-api/compare/v0.11.0...v1.0.0) (2026-02-17)


### ⚠ BREAKING CHANGES

* fixed CI bump ([#29](https://github.com/DevHatRo/argocd-proxy-api/issues/29))

### Features

* fixed CI bump ([#29](https://github.com/DevHatRo/argocd-proxy-api/issues/29)) ([731712f](https://github.com/DevHatRo/argocd-proxy-api/commit/731712feb351aee439191edf2ee820581a0984ff))

## [0.11.0](https://github.com/DevHatRo/argocd-proxy-api/compare/v0.10.0...v0.11.0) (2026-02-17)


### Features

* fixed release flow ([#27](https://github.com/DevHatRo/argocd-proxy-api/issues/27)) ([427d7aa](https://github.com/DevHatRo/argocd-proxy-api/commit/427d7aa2c7fba4ecc08942d055f61e7fa7d7b74e))

## [0.10.0](https://github.com/DevHatRo/argocd-proxy-api/compare/v0.9.2...v0.10.0) (2026-02-17)


### Features

* trigger release ([ea1e6bc](https://github.com/DevHatRo/argocd-proxy-api/commit/ea1e6bcfd4b9f0ca7586ec8e608018d903aa05aa))

## [0.9.2](https://github.com/DevHatRo/argocd-proxy-api/compare/v0.9.1...v0.9.2) (2026-02-17)


### Features

* bump version ([#22](https://github.com/DevHatRo/argocd-proxy-api/issues/22)) ([48901f4](https://github.com/DevHatRo/argocd-proxy-api/commit/48901f4f3fef348c266d2f8c5acfee26001ec785))

## [0.9.1](https://github.com/DevHatRo/argocd-proxy-api/compare/v0.9.0...v0.9.1) (2026-02-17)


### Features

* Chore/upgrade go126 release please ([#20](https://github.com/DevHatRo/argocd-proxy-api/issues/20)) ([284d02a](https://github.com/DevHatRo/argocd-proxy-api/commit/284d02aefbdbc38ec4d5bc3c7e0218136ee79085))


### Miscellaneous

* upgrade to Go 1.26, update deps, add build flags, and implement release-please ([#18](https://github.com/DevHatRo/argocd-proxy-api/issues/18)) ([4af7a53](https://github.com/DevHatRo/argocd-proxy-api/commit/4af7a53f5108c12769b82b54cf1d8a4ee42eb86e))
* upgrade to Go 1.26, update deps, add build flags, and implement release-please ([#19](https://github.com/DevHatRo/argocd-proxy-api/issues/19)) ([52ff995](https://github.com/DevHatRo/argocd-proxy-api/commit/52ff99573dd6030228a37d77cdc541047c5ae728))


### CI/CD

* **deps:** bump actions/setup-go from 5 to 6 ([#11](https://github.com/DevHatRo/argocd-proxy-api/issues/11)) ([9d37623](https://github.com/DevHatRo/argocd-proxy-api/commit/9d376236779382cc4e6f982c0f8fe19cbbf13ea6))
