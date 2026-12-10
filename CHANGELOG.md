## [3.0.2](https://github.com/CoCreateJS/yugabytedb/compare/v3.0.1...v3.0.2) (2026-12-10)


### Bug Fixes

* update CoCreate dependency ranges ([a2f98ba](https://github.com/CoCreateJS/yugabytedb/commit/a2f98ba874576379731f5bdd818e93979996c56c))

## [3.0.1](https://github.com/CoCreateJS/yugabytedb/compare/v3.0.0...v3.0.1) (2026-12-10)


### Bug Fixes

* update dependencies and release automation ([093a49a](https://github.com/CoCreateJS/yugabytedb/commit/093a49a4ce75f96d1da4f758f52ef6ac9351c0d7))

# [3.0.0](https://github.com/CoCreateJS/yugabytedb/compare/v2.0.2...v3.0.0) (2026-12-04)


* feat!: use camelCase identity fields ([f8d93bd](https://github.com/CoCreateJS/yugabytedb/commit/f8d93bdb99f76de1cb1e1a3f3f1e2de71d747a9c))


### Bug Fixes

* standardize execute database payloads ([a8f1124](https://github.com/CoCreateJS/yugabytedb/commit/a8f11246bfb9388d59797897560cba4b03331f3c))
* update server dependencies and database behavior ([a6190da](https://github.com/CoCreateJS/yugabytedb/commit/a6190da90466778dce9bbfbeb5aefc2b9c5e02b7))


### BREAKING CHANGES

* Replace organization_id and user_id contracts with organizationId and userId.

## [2.0.2](https://github.com/CoCreateJS/yugabytedb/compare/v2.0.1...v2.0.2) (2026-11-07)


### Bug Fixes

* bump CoCreate dependency versions ([dc0bc53](https://github.com/CoCreateJS/yugabytedb/commit/dc0bc5356a88cac1904ec423dbd64400605ee572))

## [2.0.1](https://github.com/CoCreateJS/yugabytedb/compare/v2.0.0...v2.0.1) (2026-11-05)


### Bug Fixes

* upgrade CoCreate dependencies to v2 ([dfc6e60](https://github.com/CoCreateJS/yugabytedb/commit/dfc6e60b5c97ea0c092cb5753ff359fc31084c20))

# [2.0.0](https://github.com/CoCreateJS/yugabytedb/compare/v1.1.1...v2.0.0) (2026-11-02)


### Bug Fixes

* add Deno specific entries to .gitignore ([0b39db4](https://github.com/CoCreateJS/yugabytedb/commit/0b39db4d9a202fdf293ee987441745510c901a72))
* bump [@cocreate](https://github.com/cocreate) dependencies ([f7e7255](https://github.com/CoCreateJS/yugabytedb/commit/f7e725582b2ca8578d4bd16bdebd229309f26b65))
* bump versions ([336819f](https://github.com/CoCreateJS/yugabytedb/commit/336819f16bfd23b10f5fc86bb526ac470b14104a))
* bump versions ([24dacec](https://github.com/CoCreateJS/yugabytedb/commit/24dacec9d93f96c61dc3d0b5641735b0d747ae56))
* bumped dependencies ([1bbb929](https://github.com/CoCreateJS/yugabytedb/commit/1bbb929de2664762a950df1106a505f9a0ed91a2))
* remove trailing slash from node_modules entry in .gitignore ([a3f5d07](https://github.com/CoCreateJS/yugabytedb/commit/a3f5d070117aece48b58620f85eb76fffcc903fc))
* update documentation in index.js and add @cocreate/webpack to devDependencies ([37c771a](https://github.com/CoCreateJS/yugabytedb/commit/37c771a4bb24c4db52a9dc427a51c663fcaeda1e))
* update exports path for dist in package.json ([184e8ee](https://github.com/CoCreateJS/yugabytedb/commit/184e8ee07e6d88e682243b2d33d25ab83d20bfe2))
* update git url ([0e69bd3](https://github.com/CoCreateJS/yugabytedb/commit/0e69bd3ce18914790f69955c7002d8480b49b49b))
* update GitHub Actions to use latest versions and sync package.json description ([b17fc44](https://github.com/CoCreateJS/yugabytedb/commit/b17fc440788a867d8f1cb91ed0e6fe8ccd92190d))


### chore

* record package identity migration as breaking ([66f509b](https://github.com/CoCreateJS/yugabytedb/commit/66f509b915b1ba8be04b6c8c90e486602587b48e))


### Features

* add webpack configuration and self-cleaning bundle plugin ([01f6da4](https://github.com/CoCreateJS/yugabytedb/commit/01f6da40bb3a794e17cc9558afb7d35b2563a09a))
* aded dist ([b2d71b9](https://github.com/CoCreateJS/yugabytedb/commit/b2d71b9a97eda57f87a86f99dc70db60d4a07c11))
* bump all dependencies ([9c1ff8a](https://github.com/CoCreateJS/yugabytedb/commit/9c1ff8a20a42a7d662ee471f2c0cd704970454f8))
* bumped all dependency versions ([be1b6cc](https://github.com/CoCreateJS/yugabytedb/commit/be1b6ccbf7bf686f7f7e9457667f54e77d598b1a))
* dist build ([3282d24](https://github.com/CoCreateJS/yugabytedb/commit/3282d241acf2ea81c7c816d13d4f94c2288c57c2))
* integrate SelfCleaningBundlePlugin into webpack configuration and remove installer config ([d01a8e2](https://github.com/CoCreateJS/yugabytedb/commit/d01a8e290f8bb2399fcbf06a05ec7b28744f8ea9))


### BREAKING CHANGES

* Consumers must install packages from the @cocreate scope and use CoCreateJS repository identities; previous package and repository identities are no longer supported.

## [1.1.1](https://github.com/CoCreateJS/CoCreate-yugabytedb/compare/v1.1.0...v1.1.1) (2026-07-19)


### Bug Fixes

* set default branch to main ([6c87d95](https://github.com/CoCreateJS/CoCreate-yugabytedb/commit/6c87d95faac786c605cfad1287c8129a3fc85f85))

# [1.1.0](https://github.com/CoCreateJS/CoCreate-yugabytedb/compare/v1.0.0...v1.1.0) (2026-07-19)


### Features

* Update README.md to reflect YugabyteDB integration and enhance documentation ([a76bcdf](https://github.com/CoCreateJS/CoCreate-yugabytedb/commit/a76bcdf01f8b27dec78407a1a85164900b9028d0))

# 1.0.0 (2026-07-18)


### Bug Fixes

* CHANGELOG.md ([d90e89e](https://github.com/CoCreateJS/CoCreate-yugabytedb/commit/d90e89eb4a193f4d114d514a658dc13f9661e8a2))


### Features

* Initial Release ([24f04d6](https://github.com/CoCreateJS/CoCreate-yugabytedb/commit/24f04d6aa9c4d82a93b128dc959e9722d6b5db29))
