# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [3.1.23](https://github.com/nativescript-community/ble/compare/v3.1.22...v3.1.23) (2026-12-31)

### Bug Fixes

* **android:** Device disconnect type error ([0c7e1ec](https://github.com/nativescript-community/ble/commit/0c7e1ecbda1dbbeb4ebad32f52dca061ab83296d))
* **android:** do not throw when a disconnect arrives for an address without a connection entry ([239c79a](https://github.com/nativescript-community/ble/commit/239c79a29150749f6a36a5cba7a37598ed6e0921))

## [3.1.22](https://github.com/nativescript-community/ble/compare/v3.1.21...v3.1.22) (2025-02-07)

### Bug Fixes

* `autoDiscoverAll` default was not handled correctly. Now default to true ([9b49888](https://github.com/nativescript-community/ble/commit/9b49888fa1027e179fcb8b213d26d6a60e043d8c))

## [3.1.21](https://github.com/nativescript-community/ble/compare/v3.1.20...v3.1.21) (2025-01-17)

### Bug Fixes

* **ios:** readRssi fix ([8850968](https://github.com/nativescript-community/ble/commit/8850968f58e6f6f689d4639cbe510a2185832e88))

## [3.1.20](https://github.com/nativescript-community/ble/compare/v3.1.19...v3.1.20) (2025-01-17)

### Bug Fixes

* `autoDiscoverAll` is not true by default ([ec56527](https://github.com/nativescript-community/ble/commit/ec5652784fcbd5afc613872364afd11d3410ab56))

## [3.1.19](https://github.com/nativescript-community/ble/compare/v3.1.18...v3.1.19) (2024-02-06)

### Bug Fixes

* **android:** set default encoding to prevent errors ([4ee622f](https://github.com/nativescript-community/ble/commit/4ee622f652171f6e4c35cee29fbb88718df1e6ae))

## [3.1.18](https://github.com/nativescript-community/ble/compare/v3.1.17...v3.1.18) (2024-01-11)

### Bug Fixes

* **android:** location permission was always returned granted ([e3625f5](https://github.com/nativescript-community/ble/commit/e3625f51680741195e5b12dfc0e8228d6fbf746b))
* **android:** make it clearer how to use permissions in the doc. Also code changed a bit to reflect that. NOW YOU NEED TO DEFINE PERMISSIONS IN YOUR MANIFEST. The plugin wont do it anymore to not add unecessary permissions ([63b8750](https://github.com/nativescript-community/ble/commit/63b87508905f4edc36758998c7b312168323dd73))

## [3.1.17](https://github.com/nativescript-community/ble/compare/v3.1.16...v3.1.17) (2023-11-17)

### Bug Fixes

* **android:** error wile sending array to char ([6ffa83f](https://github.com/nativescript-community/ble/commit/6ffa83fc327b1c8a1422a27eb07de68d21a409ca))

## [3.1.16](https://github.com/nativescript-community/ble/compare/v3.1.15...v3.1.16) (2023-11-08)

### Bug Fixes

* export BluetoothError and improve BluetoothError logging ([adff148](https://github.com/nativescript-community/ble/commit/adff148ea632fad38749622a866aea9231bc8dcd))
* user @nativescript-community/perms ([6a66786](https://github.com/nativescript-community/ble/commit/6a66786aa3d66ad4541aa755d1639222e9bb0138))

## [3.1.15](https://github.com/nativescript-community/ble/compare/v3.1.14...v3.1.15) (2023-02-07)

### Bug Fixes

* ensure we always work with lowercase UUIDs so that callbacks always work correctly ([313d3c0](https://github.com/nativescript-community/ble/commit/313d3c0e270427f4e6250282e17fa1c762f9efdf))

## [3.1.14](https://github.com/nativescript-community/ble/compare/v3.1.13...v3.1.14) (2023-01-24)

### Bug Fixes

* **android:** native-api-usage fix ([c3d5f07](https://github.com/nativescript-community/ble/commit/c3d5f078a1f4ec065c92e75e5ade0adca17f53bd))

## [3.1.13](https://github.com/nativescript-community/ble/compare/v3.1.12...v3.1.13) (2023-01-23)

### Bug Fixes

* **android:** improved native-api-usage ([df7431d](https://github.com/nativescript-community/ble/commit/df7431d645a95aa0e603599d41450ba670c83f7d))
* **android:** more native-api-usage fixes ([6c48bb6](https://github.com/nativescript-community/ble/commit/6c48bb6ea4349f2e67c7362f3e2ba998192945a4))
* **android:** more native-api-usage improvements ([c1f6519](https://github.com/nativescript-community/ble/commit/c1f6519372118b25c38b2c50146ed5e1091a3eb8))

## [3.1.12](https://github.com/nativescript-community/ble/compare/v3.1.11...v3.1.12) (2023-01-08)

### Bug Fixes

* **android:** onCharacteristicRead deprecated ([9acfe2a](https://github.com/nativescript-community/ble/commit/9acfe2a969e4453ad1ad099f1430be84995ec533))
* refactoring to handle deprecated methods on android 13 ([10bb8ec](https://github.com/nativescript-community/ble/commit/10bb8ec934e8d7be4fc7f677ae5de7e4d5ace756))

## [3.1.11](https://github.com/nativescript-community/ble/compare/v3.1.10...v3.1.11) (2022-11-27)

### Bug Fixes

* **android:** prevent errors ([fdf6355](https://github.com/nativescript-community/ble/commit/fdf6355d1e3cae77d063e3d424865817c5abfcf5))

## [3.1.10](https://github.com/nativescript-community/ble/compare/v3.1.9...v3.1.10) (2022-10-24)

**Note:** Version bump only for package @nativescript-community/ble

## [3.1.9](https://github.com/nativescript-community/ble/compare/v3.1.8...v3.1.9) (2022-10-24)

### Bug Fixes

* **android:** crash in `onConnectionStateChange` ([0310f00](https://github.com/nativescript-community/ble/commit/0310f009dd74c27ded737c6fa1d77748a7a6ceac))

## [3.1.8](https://github.com/nativescript-community/ble/compare/v3.1.7...v3.1.8) (2022-05-15)

### Bug Fixes

* **android:** refactoring using @nativescript-community/arraybuffers ([ae5683b](https://github.com/nativescript-community/ble/commit/ae5683b136a5d3a8b0a9989ac50b3cde93f4a9bf))

## [3.1.7](https://github.com/nativescript-community/ble/compare/v3.1.6...v3.1.7) (2022-05-10)

### Features

* **android:** android priority connect parameter ([16fdcc2](https://github.com/nativescript-community/ble/commit/16fdcc283625816dbc9998e8f14cbd66c279320a))

## [3.1.6](https://github.com/nativescript-community/ble/compare/v3.1.5...v3.1.6) (2022-02-18)

### Features

* `avoidDuplicates` option on `startScanning` method ([25dba13](https://github.com/nativescript-community/ble/commit/25dba1334735ded0f7b71d5b55c9b6f58ca25d9a))

## [3.1.5](https://github.com/nativescript-community/ble/compare/v3.1.4...v3.1.5) (2022-01-20)

### Bug Fixes

* **ios:** trying to fix `serviceUUIDs` ([84cbf7f](https://github.com/nativescript-community/ble/commit/84cbf7f43e89eed56d5a8f95af5308e8bfd538ba))

## [3.1.4](https://github.com/nativescript-community/ble/compare/v3.1.3...v3.1.4) (2022-01-20)

### Bug Fixes

* **ios:** `connect` `serviceUUIDs` fix ([b467e7d](https://github.com/nativescript-community/ble/commit/b467e7dbb75d7c69ef81e380d314b8aa7f1afb89))

## [3.1.3](https://github.com/nativescript-community/ble/compare/v3.1.2...v3.1.3) (2022-01-20)

**Note:** Version bump only for package @nativescript-community/ble

## [3.1.2](https://github.com/nativescript-community/ble/compare/v3.1.1...v3.1.2) (2022-01-18)

### Features

* `readRssi` ([016135b](https://github.com/nativescript-community/ble/commit/016135b03b6d8b633b9f32cf7fc5438644d6f6de))

## [3.1.1](https://github.com/nativescript-community/ble/compare/v3.1.0...v3.1.1) (2022-01-15)

### Bug Fixes

* **android:** missing native-api-usage ([d417bbb](https://github.com/nativescript-community/ble/commit/d417bbb8b3b875de99f5fda92e78b4bd1e9d91d7))

# [3.1.0](https://github.com/nativescript-community/ble/compare/v3.0.34...v3.1.0) (2022-01-15)

### Bug Fixes

* isConnected should not throw if device is not connected but return false ([49fe431](https://github.com/nativescript-community/ble/commit/49fe431e60becea5df69c64e33d0c0f27bc2f362))

### Features

* **android:** native-api-usage ([41911d0](https://github.com/nativescript-community/ble/commit/41911d0dc9f8852837c26f807911b577849ee48c))
* alternative to `discoverAll`: `serviceUUIDs`. Will discover only those services and no chars(faster) ([c39dd3b](https://github.com/nativescript-community/ble/commit/c39dd3be31e25620be08cce2c9a930fbca6b8529))

## [3.0.34](https://github.com/nativescript-community/ble/compare/v3.0.33...v3.0.34) (2022-01-15)

### Bug Fixes

* export `BleTraceCategory` ([cb5c7d7](https://github.com/nativescript-community/ble/commit/cb5c7d7570f64f67b8293d76e6f80445dc8ae559))

## [3.0.33](https://github.com/nativescript-community/ble/compare/v3.0.32...v3.0.33) (2021-12-10)

### Bug Fixes

* revert breaking changes from PR [#235](https://github.com/nativescript-community/ble/issues/235) ([aea9fb4](https://github.com/nativescript-community/ble/commit/aea9fb4c5567862c52ccbd5ebe11b65f6e8842b1))

## [3.0.32](https://github.com/nativescript-community/ble/compare/v3.0.31...v3.0.32) (2021-12-09)

### Bug Fixes

* revert 1028c15c707cb0409eac64e15ccc2b84cb0c4f42 as it broken users workflow ([513953d](https://github.com/nativescript-community/ble/commit/513953dc005e7ade7a0295822670243652c71f0c))

## [3.0.31](https://github.com/nativescript-community/ble/compare/v3.0.30...v3.0.31) (2021-12-01)

### Bug Fixes

* **android:** correctly update device state on disconnect ([8c67892](https://github.com/nativescript-community/ble/commit/8c6789202251956c5246fb7b27a7a7bb2f45bcde))

## [3.0.30](https://github.com/nativescript-community/ble/compare/v3.0.29...v3.0.30) (2021-11-30)

### Bug Fixes

* **android:** isConnected wrong state after disconnection ([a038f1b](https://github.com/nativescript-community/ble/commit/a038f1bee75b4927b022b063c356f6437cd70c7c))
* **android:** Notification streams are now properly disabled when stop requested. ([b4afb5a](https://github.com/nativescript-community/ble/commit/b4afb5a849b64cb4b13398a181b2bee8bceab8ca))
* **ios:** Ensure the Central Manager is created prior to waiting for the bluetooth_status_event. ([999616f](https://github.com/nativescript-community/ble/commit/999616fbaaf3d9dd920df5e44b1e97be73a74e75))

### Features

* **android:** corrects Promise handling and introduces the ability to disable the plugin queue. ([1028c15](https://github.com/nativescript-community/ble/commit/1028c15c707cb0409eac64e15ccc2b84cb0c4f42))
* **ios:** explicitly allow restoreIdentifer = null to disable restoring. ([9beb319](https://github.com/nativescript-community/ble/commit/9beb3197410d491aad22e9bac76fe2a925a2369a))

## [3.0.29](https://github.com/nativescript-community/ble/compare/v3.0.28...v3.0.29) (2021-07-09)

### Bug Fixes

* **android:** default transport revert to TRANSPORT_LE ([0087a8d](https://github.com/nativescript-community/ble/commit/0087a8de135a904951203325862ea48a83011af2))

## [3.0.28](https://github.com/nativescript-community/ble/compare/v3.0.27...v3.0.28) (2021-07-09)

### Bug Fixes

* **android:** connect transport set to TRANSPORT_AUTO. Allow to pass custom one ([2285aa1](https://github.com/nativescript-community/ble/commit/2285aa162471137d9f44fdbef9f1c0fdeb729c11))

## [3.0.27](https://github.com/nativescript-community/ble/compare/v3.0.26...v3.0.27) (2021-07-09)

### Bug Fixes

* **android:** refreshDeviceCache fix ([7ece4ff](https://github.com/nativescript-community/ble/commit/7ece4ff4bb6f7ee505b0c0421e08957f8a2564b3))

## [3.0.26](https://github.com/nativescript-community/ble/compare/v3.0.25...v3.0.26) (2021-07-04)

### Bug Fixes

* **android:** register notifyCallback earlier and optimistically ([b79f475](https://github.com/nativescript-community/ble/commit/b79f475723ed2ef9a1a3775d950408a07628e847))

### Features

* **android:** new clearCache option for discoverServices ([2a1066d](https://github.com/nativescript-community/ble/commit/2a1066d45ae04604a04e556c68a6cec8eba264d8))

## [3.0.25](https://github.com/nativescript-community/ble/compare/v3.0.24...v3.0.25) (2021-06-03)

### Bug Fixes

* **ios:** try to fix build errors on iOS (caused by exported native class) ([63f8fb3](https://github.com/nativescript-community/ble/commit/63f8fb3b8cc7dea4528e0903fb7781e7c29474b9))

## [3.0.24](https://github.com/nativescript-community/ble/compare/v3.0.23...v3.0.24) (2021-05-27)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.23](https://github.com/nativescript-community/ble/compare/v3.0.22...v3.0.23) (2021-05-27)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.22](https://github.com/nativescript-community/ble/compare/v3.0.21...v3.0.22) (2021-05-27)

### Features

* timeout for read / write ([ff3bbc8](https://github.com/nativescript-community/ble/commit/ff3bbc82b91fe49b7547d5aaaa6ca2373e35499b))

## [3.0.21](https://github.com/nativescript-community/ble/compare/v3.0.20...v3.0.21) (2021-05-18)

### Bug Fixes

* typings fix ([32ec0a8](https://github.com/nativescript-community/ble/commit/32ec0a817440d53809acd4cc268bef7f4771f42a))
* **ios:** console log fixes ([b6c0a04](https://github.com/nativescript-community/ble/commit/b6c0a04702dcb224c9e1dbed4eaa338fe601308b))

## [3.0.20](https://github.com/nativescript-community/ble/compare/v3.0.19...v3.0.20) (2021-05-12)

### Bug Fixes

* rollback p-queue version to fix build ([ee5bdb0](https://github.com/nativescript-community/ble/commit/ee5bdb06369650577a26ea932354fe9d0d5bafd3))

## [3.0.19](https://github.com/nativescript-community/ble/compare/v3.0.18...v3.0.19) (2021-05-06)

### Bug Fixes

* updated deps ([563147a](https://github.com/nativescript-community/ble/commit/563147aef0152fa32c7fc48ff67245cb08d4cf79))

## [3.0.18](https://github.com/nativescript-community/ble/compare/v3.0.17...v3.0.18) (2021-05-06)

### Bug Fixes

* **ios:** fix for wrong first isEnabled state ([7076cc0](https://github.com/nativescript-community/ble/commit/7076cc0f4e8c7526ac9067e8d947e0a90b28c07e))

## [3.0.17](https://github.com/nativescript-community/ble/compare/v3.0.16...v3.0.17) (2021-05-04)

### Features

* add acces to native device ([58b92cf](https://github.com/nativescript-community/ble/commit/58b92cf72a5ae6a3a139e22f3ae09c442997507a))

## [3.0.16](https://github.com/nativescript-community/ble/compare/v3.0.15...v3.0.16) (2021-03-24)

### Bug Fixes

* typings fix ([0a3afc0](https://github.com/nativescript-community/ble/commit/0a3afc071ac723a6c823298d323510396d3d3209))
* **android:** 2m phy selection is now only attempted if isLe2MPhySupported is true. ([8124923](https://github.com/nativescript-community/ble/commit/81249234c380d983f14c62924fb4f0ceb4a723b7))

## [3.0.15](https://github.com/nativescript-community/ble/compare/v3.0.14...v3.0.15) (2021-02-18)

### Bug Fixes

* **android:** autoDiscoverAll was broken in last version ([dda3876](https://github.com/nativescript-community/ble/commit/dda38763680a926a131e2ee136be412cb08ae706))
* **ios:** correctly query mtu on connection ([6b1a8f8](https://github.com/nativescript-community/ble/commit/6b1a8f81dead28755e350cfba9cbddb74b63006a))

## [3.0.14](https://github.com/nativescript-community/ble/compare/v3.0.13...v3.0.14) (2021-02-12)

### Bug Fixes

* **android:** Disconnect listeners now only accept disconnect events from matching devices. ([213e7e4](https://github.com/nativescript-community/ble/commit/213e7e4013a2377c2cca197835aa1be048529861))

### Features

* **android:** Connections can now be made with 2M PHY and Max MTU. Also removes code duplication by introducing attachSubDelegate. ([e7dee52](https://github.com/nativescript-community/ble/commit/e7dee522b8203e613b8d9dba2feabe081d9f0066))

## [3.0.13](https://github.com/nativescript-community/ble/compare/v3.0.12...v3.0.13) (2020-12-14)

### Bug Fixes

* **android:** fix ble not working after disconnexion during write ([f038cb0](https://github.com/nativescript-community/ble/commit/f038cb05d588d02f3bd72993317073d6eddf23e9))

## [3.0.12](https://github.com/nativescript-community/ble/compare/v3.0.11...v3.0.12) (2020-11-23)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.11](https://github.com/nativescript-community/ble/compare/v3.0.10...v3.0.11) (2020-11-23)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.10](https://github.com/nativescript-community/ble/compare/v3.0.9...v3.0.10) (2020-11-22)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.9](https://github.com/nativescript-community/ble/compare/v3.0.8...v3.0.9) (2020-11-17)

### Bug Fixes

* ios fix serviceUUIDs not reported correctly ([6a55b6d](https://github.com/nativescript-community/ble/commit/6a55b6d6ad040c4f1681114bf14ace69c217ad7c))

## [3.0.8](https://github.com/nativescript-community/ble/compare/v3.0.7...v3.0.8) (2020-11-06)

### Bug Fixes

* wrong encoding fix ([15d5ee3](https://github.com/nativescript-community/ble/commit/15d5ee352a9058616bf57ca7458bd129ae7ba4c4))

## [3.0.7](https://github.com/nativescript-community/ble/compare/v3.0.6...v3.0.7) (2020-11-05)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.6](https://github.com/nativescript-community/ble/compare/v3.0.5...v3.0.6) (2020-11-02)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.5](https://github.com/nativescript-community/ble/compare/v3.0.4...v3.0.5) (2020-11-02)

### Bug Fixes

* android fix for null owner ([44d0c03](https://github.com/nativescript-community/ble/commit/44d0c03469cca85e38b7c3eb27d314a420e69c1d))

## [3.0.4](https://github.com/nativescript-community/ble/compare/v3.0.3...v3.0.4) (2020-10-07)

### Bug Fixes

* android fixed advertisment serviceUuids reading ([3268e11](https://github.com/nativescript-community/ble/commit/3268e11e37b559ea11b82510715d50132480970a))
* Bluetooth GIF path was wrong. ([8f553b4](https://github.com/nativescript-community/ble/commit/8f553b439f327636dbb46b314f970071c6b4f851))

## [3.0.3](https://github.com/nativescript-community/ble/compare/v3.0.2...v3.0.3) (2020-09-16)

### Bug Fixes

* Scan not working in API < 21 as reported in [#165](https://github.com/nativescript-community/ble/issues/165) ([070c06f](https://github.com/nativescript-community/ble/commit/070c06fc9064c7d63132b605c16b17f033135bee))

## [3.0.2](https://github.com/nativescript-community/ble/compare/v3.0.1...v3.0.2) (2020-09-10)

**Note:** Version bump only for package @nativescript-community/ble

## [3.0.1](https://github.com/nativescript-community/ble/compare/v3.0.0...v3.0.1) (2020-09-01)

### Bug Fixes

* **android:** correctly check for ermission ([af963e3](https://github.com/nativescript-community/ble/commit/af963e3c1d9fac87b38bdcab5fff50821fd4248c))
* **ios:** manufacturerData fixes ([cdc5cd8](https://github.com/nativescript-community/ble/commit/cdc5cd8cbcbd356fe77b00d387e1e5af4665a33d))

# 3.0.0 (2020-08-27)

### Bug Fixes

* **ios:** fixed wrong format for valueToString ([d4b3004](https://github.com/nativescript-community/ble/commit/d4b30042daf3def4a4aa5b1dd5dd9b08836e2e41))
* **ios:** read was not working for notifying chars ([e3fc4f0](https://github.com/nativescript-community/ble/commit/e3fc4f00a77759d74638c498dd5f9061dcd40b12))
* any gatt queue promise need to reject on device disconnection ([d7c6834](https://github.com/nativescript-community/ble/commit/d7c6834a594e3c79abdf098411c3cb9b178c9d40))
* call device.disconnect to get the status change event ([658907d](https://github.com/nativescript-community/ble/commit/658907d273948305a53f10b455bfba42f66ba561))
* crash on pre lollipop ([dd2623c](https://github.com/nativescript-community/ble/commit/dd2623cb281092916eea68ba39d022c4f34a236c))
* dont clear adv data automatically, will create side errors ([65d3fe6](https://github.com/nativescript-community/ble/commit/65d3fe61ef9c335f81aeaefdcb611fc3f89bff7d))
* fixed edge cases for android. needs more refactoring ([aa0b152](https://github.com/nativescript-community/ble/commit/aa0b1521dd7b6a50ff5c68ffb31bde52ffcf9213))
* fixed ios requestMtu ([05209d6](https://github.com/nativescript-community/ble/commit/05209d614eb08ba8dfb19f9a12ce8d0854490b2f))
* ios disconnect method was deleted onDisconnected callback from connect ([9427be6](https://github.com/nativescript-community/ble/commit/9427be640b7b1af49d2b57eca817eb26bdf647df))
* missing export ([fd96ff9](https://github.com/nativescript-community/ble/commit/fd96ff9bcb3b74fb0b6ec73bbed4f73db5a22827))
* missing localName and manufacturerId from connect event ([a3eeb4d](https://github.com/nativescript-community/ble/commit/a3eeb4d80c61b1cde5dd87eb0236db559cef2229))
* throw Error and not a string ([77b2e75](https://github.com/nativescript-community/ble/commit/77b2e75db912240771f8003c041923fcd319b87b))

### Features

* requestMtu for iOS ([665ef11](https://github.com/nativescript-community/ble/commit/665ef11793276ef41dbd148dea4bee74f6a1a4cf))

## 1.2.4 (2018-12-07)

# 1.3.0 (2017-10-27)

# 1.2.0 (2017-08-13)

## 1.1.6 (2017-05-01)

## 1.1.5 (2017-03-29)

### Bug Fixes

* update package.json to allow webpack bundling ([ef9ec29](https://github.com/nativescript-community/ble/commit/ef9ec29296ae0e5ed4ab70dfe8426eb156d2714f))

## 1.1.4 (2016-11-22)

## 1.1.3 (2016-10-05)

## 1.1.2 (2016-05-11)

## 1.1.1 (2016-03-15)

# 1.1.0 (2016-03-08)

# 1.0.0 (2016-03-05)
