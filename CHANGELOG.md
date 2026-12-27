# Changelog

## [1.0.2](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v1.0.1...v1.0.2) (2026-12-27)


### Bug Fixes

* Update requirements for habluetooth and bluetooth-auto-recovery integration ([c4063c3](https://github.com/hondzik/predistribuce-consumption-profiles/commit/c4063c3f40e66ce1d54a95e5404a901252e95e0d))

## [1.0.1](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v1.0.0...v1.0.1) (2026-10-26)


### Bug Fixes

* Add expected intervals calculation and enhance hourly aggregation tests for DST handling ([0471fee](https://github.com/hondzik/predistribuce-consumption-profiles/commit/0471feed4368857182bfb14841b4b00fb5f2202b))

## [1.0.0](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.11...v1.0.0) (2026-09-20)


### Bug Fixes

* handle leading zero-consumption days, network errors, and stale date default ([a2201a9](https://github.com/hondzik/predistribuce-consumption-profiles/commit/a2201a957c7944591f6886cddab5cdae6bde8529))

## [0.0.11](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.10...v0.0.11) (2026-09-20)


### Features

* enhance date validation and improve aggregation logic for unclosed days ([468a5bd](https://github.com/hondzik/predistribuce-consumption-profiles/commit/468a5bd212d3e60914e0b6951a4569c814b25719))

## [0.0.10](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.9...v0.0.10) (2026-09-20)


### Bug Fixes

* correct running sum baseline when backfilling historical data ([cb6badc](https://github.com/hondzik/predistribuce-consumption-profiles/commit/cb6badce9578998d361ccc425f29f5c7f06f1a39))

## [0.0.9](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.8...v0.0.9) (2026-09-20)


### Features

* add manual historical data import service and UI integration ([3e779d1](https://github.com/hondzik/predistribuce-consumption-profiles/commit/3e779d1b887c1c5b47fe546b756087f85c7ebaf7))

## [0.0.8](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.7...v0.0.8) (2026-09-20)


### Bug Fixes

* improve label extraction logic for consumption profiles ([f110f08](https://github.com/hondzik/predistribuce-consumption-profiles/commit/f110f089b28943ba710150cfa161a090a73d923b))

## [0.0.7](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.6...v0.0.7) (2026-09-20)


### Bug Fixes

* enhance configuration and translations for PREdistribuce Consumption Profiles ([28d6ca7](https://github.com/hondzik/predistribuce-consumption-profiles/commit/28d6ca7af2ecb7ce982aaad884c59536ae30acaa))

## [0.0.6](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.5...v0.0.6) (2026-09-20)


### Features

* refactor import time handling in configuration and update translations ([4c0fff2](https://github.com/hondzik/predistribuce-consumption-profiles/commit/4c0fff2896a06c2f6b37a38eddf6909cc7d5cf06))

## [0.0.5](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.4...v0.0.5) (2026-09-20)


### Features

* update HACS action and manifest for consistency in naming and integration type ([3fd71e5](https://github.com/hondzik/predistribuce-consumption-profiles/commit/3fd71e5930cc0ed372afee299ec9e5f21cdc327a))

## [0.0.4](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.3...v0.0.4) (2026-09-19)


### Bug Fixes

* update StatisticMetaData to use StatisticMeanType.NONE for consistency ([deb5026](https://github.com/hondzik/predistribuce-consumption-profiles/commit/deb5026ec7fb746b6113e19c8266ca5b5dc70dd0))

## [0.0.3](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.2...v0.0.3) (2026-09-19)


### Features

* add repairs flow for handling pending data issues ([7bc93a9](https://github.com/hondzik/predistribuce-consumption-profiles/commit/7bc93a93eb6894ecf97deec7153ec6ca7a39a80c))
* enhance PendingDataRepairFlow to utilize issue translation placeholders and update related tests ([0a58094](https://github.com/hondzik/predistribuce-consumption-profiles/commit/0a5809408244632492df3ea150678215f5196b1c))
* update HACS action to ignore archived brands ([8569775](https://github.com/hondzik/predistribuce-consumption-profiles/commit/8569775e9130167c29029777964bca11c39c92d3))
* update Home Assistant compatibility to 2026.9.0 ([7bc93a9](https://github.com/hondzik/predistribuce-consumption-profiles/commit/7bc93a93eb6894ecf97deec7153ec6ca7a39a80c))

## [0.0.2](https://github.com/hondzik/predistribuce-consumption-profiles/compare/v0.0.1...v0.0.2) (2026-09-18)


### Features

* add HACS Action workflow ([4c8735d](https://github.com/hondzik/predistribuce-consumption-profiles/commit/4c8735d7359d56c81e09b9f74d11f195e5b29164))
* initial PREdistribuce integration ([d1205bd](https://github.com/hondzik/predistribuce-consumption-profiles/commit/d1205bdb93cd9d6f2c3ee782330a97fc20740103))


### Bug Fixes

* add dependencies to manifest.json ([17d02da](https://github.com/hondzik/predistribuce-consumption-profiles/commit/17d02daeb9bf1e89a4a0c886f92911b976b0416b))
* update actions versions in workflows and add CLAUDE.md to .gitignore ([bd11a51](https://github.com/hondzik/predistribuce-consumption-profiles/commit/bd11a5136133d92f8225b40dfc40f3694cd2ec5a))
* update Python version to 3.14 in validation workflow ([1bdea82](https://github.com/hondzik/predistribuce-consumption-profiles/commit/1bdea8203c7ef1d5bc3a9a4653e5ec76894984fe))
