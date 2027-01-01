# Changelog

## [0.3.5](https://github.com/Project-Colony/Collector/compare/v0.3.4...v0.3.5) (2027-01-01)


### Fixes

* **deps:** bump smallvec from 1.16.6 to 1.16.8 ([#43](https://github.com/Project-Colony/Collector/issues/43)) ([215c8df](https://github.com/Project-Colony/Collector/commit/215c8dfcd4be1efa49f77f02746038112fcc0366))
* **deps:** bump the cargo-minor group with 12 updates ([#42](https://github.com/Project-Colony/Collector/issues/42)) ([80420aa](https://github.com/Project-Colony/Collector/commit/80420aa578ecdf33cce7c3696c420d50322d1f06))

## [0.3.4](https://github.com/Project-Colony/Collector/compare/v0.3.3...v0.3.4) (2026-12-25)


### Fixes

* **deps:** bump the cargo-minor group with 3 updates ([#40](https://github.com/Project-Colony/Collector/issues/40)) ([97bfe24](https://github.com/Project-Colony/Collector/commit/97bfe24a89a4f8b369430cc1d40494eaf8793de1))
* **deps:** bump windows-sys from 0.61.2 to 0.101.0 ([#35](https://github.com/Project-Colony/Collector/issues/35)) ([2f3b188](https://github.com/Project-Colony/Collector/commit/2f3b188477fc08f237201d9e181fa5c539ef2c5a))

## [0.3.3](https://github.com/Project-Colony/Collector/compare/v0.3.2...v0.3.3) (2026-12-18)


### Fixes

* **deps:** bump allocator-api2 from 0.2.21 to 0.2.22 ([#30](https://github.com/Project-Colony/Collector/issues/30)) ([2c25175](https://github.com/Project-Colony/Collector/commit/2c25175497aab9632b61e510f31f7c10c34930ed))
* **deps:** bump the cargo-minor group across 1 directory with 15 updates ([#37](https://github.com/Project-Colony/Collector/issues/37)) ([053f9cc](https://github.com/Project-Colony/Collector/commit/053f9cc7eb243fb6766d7eb3e65075496a9d81dc))
* **deps:** bump the cargo-minor group with 7 updates ([#32](https://github.com/Project-Colony/Collector/issues/32)) ([11d6688](https://github.com/Project-Colony/Collector/commit/11d668886d367119e35acb716efe80288746af9f))

## [0.3.2](https://github.com/Project-Colony/Collector/compare/v0.3.1...v0.3.2) (2026-11-24)


### Fixes

* **deps:** update dependencies and Rust to 1.100 ([#26](https://github.com/Project-Colony/Collector/issues/26)) ([25856fc](https://github.com/Project-Colony/Collector/commit/25856fcd6df79a702c3ee2db90bca6b6ea6b1339))

## [0.3.1](https://github.com/Project-Colony/Collector/compare/v0.3.0...v0.3.1) (2026-11-09)


### Fixes

* **deps:** update dependencies and Rust to 1.99 ([#21](https://github.com/Project-Colony/Collector/issues/21)) ([25d6f3c](https://github.com/Project-Colony/Collector/commit/25d6f3c4ac8924f4125e9abb2da19431d3b404e0))

## [0.3.0](https://github.com/Project-Colony/Collector/compare/v0.2.1...v0.3.0) (2026-10-14)


### Features

* add French, a Preferences page saved under Colony/Collector, and the Colony themes and accents with high contrast ([#13](https://github.com/Project-Colony/Collector/issues/13)) ([d3be277](https://github.com/Project-Colony/Collector/commit/d3be277bfb3db127c49bd959116d069333d1a425))


### Fixes

* keep every set-aside preferences file, leave unreadable ones in place, and mute unselected Preferences categories ([#15](https://github.com/Project-Colony/Collector/issues/15)) ([51b5eb6](https://github.com/Project-Colony/Collector/commit/51b5eb68ad97f13b7eae0ea222d46f633852e5e7))


### Documentation

* re-cut the roadmap around what 0.3.0 ships, follow the current README signing template and install Rust with rustup ([#12](https://github.com/Project-Colony/Collector/issues/12)) ([3a1ebe1](https://github.com/Project-Colony/Collector/commit/3a1ebe1b94fa2dd3092cb976c547d1c63a6669e2))

## [0.2.1](https://github.com/Project-Colony/Collector/compare/v0.2.0...v0.2.1) (2026-10-09)


### Fixes

* leave loopback traffic out of the network rates and list disks by mount point ([#9](https://github.com/Project-Colony/Collector/issues/9)) ([a901d28](https://github.com/Project-Colony/Collector/commit/a901d28e59c547543d355d1a584186bab5abe354))
* stop crashing when a reading goes over 100% and restore the terminal on SIGTERM and SIGHUP ([#7](https://github.com/Project-Colony/Collector/issues/7)) ([0c304a6](https://github.com/Project-Colony/Collector/commit/0c304a6e178fd8299544a06df1b0b10325fe0bb6))


### Internals

* split the program into cli, terminal, app and ui modules ([#11](https://github.com/Project-Colony/Collector/issues/11)) ([e14fc3c](https://github.com/Project-Colony/Collector/commit/e14fc3c0a2752d248c3470e34ee06a93c78a1c35))

## [0.2.0](https://github.com/Project-Colony/Collector/releases/tag/v0.2.0) (2026-10-08)


### Features

* add --help, --version and Ctrl+C, restore the terminal on panic, and ship signed releases ([359363f](https://github.com/Project-Colony/Collector/commit/359363fef60d3c3c69d16858fb8f4288d5ce8059))


### Fixes

* refresh the readings once per second, not on every key event ([#2](https://github.com/Project-Colony/Collector/issues/2)) ([76aff8a](https://github.com/Project-Colony/Collector/commit/76aff8a344cf14ce4cc4fc238be3bd541118e7ef))
