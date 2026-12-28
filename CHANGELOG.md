# Changelog

## [1.4.0](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.14...v1.4.0) (2026-12-28)


### Features

* **hermes_runtime:** allow a gateway without a dashboard service ([#127](https://github.com/jpe-ansible/ansible-ai-agents/issues/127)) ([d0cd74c](https://github.com/jpe-ansible/ansible-ai-agents/commit/d0cd74c5d410004d53b12234c24ffc71d2fe0a6f))

## [1.3.14](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.13...v1.3.14) (2026-12-26)


### Bug Fixes

* **hermes_runtime:** keep the state directories owner-only ([#125](https://github.com/jpe-ansible/ansible-ai-agents/issues/125)) ([471fffa](https://github.com/jpe-ansible/ansible-ai-agents/commit/471fffa300662d17c2b8582b1bf0a180a4e65710))

## [1.3.13](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.12...v1.3.13) (2026-12-20)


### Bug Fixes

* **hermes_runtime:** pin the Hermes checkout without a shallow fetch ([#122](https://github.com/jpe-ansible/ansible-ai-agents/issues/122)) ([1c9a878](https://github.com/jpe-ansible/ansible-ai-agents/commit/1c9a8780f6ca58f6bdca9c34b5262bd655f90b39))

## [1.3.12](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.11...v1.3.12) (2026-12-12)


### Bug Fixes

* **release:** publish releases instead of leaving them as drafts ([#118](https://github.com/jpe-ansible/ansible-ai-agents/issues/118)) ([7dc7aa0](https://github.com/jpe-ansible/ansible-ai-agents/commit/7dc7aa04bf38f933d7e247af60880a939d21116c))

## [1.3.11](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.10...v1.3.11) (2026-12-12)


### Bug Fixes

* **hermes_runtime:** resolve the PM-managed uv in its own task file ([#115](https://github.com/jpe-ansible/ansible-ai-agents/issues/115)) ([925613c](https://github.com/jpe-ansible/ansible-ai-agents/commit/925613cee5934a7067fd0ae9d093d4bd27d6f81b))

## [1.3.10](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.9...v1.3.10) (2026-12-06)


### Bug Fixes

* **hermes_runtime:** give the service user the installer's state directories ([#112](https://github.com/jpe-ansible/ansible-ai-agents/issues/112)) ([713ea8a](https://github.com/jpe-ansible/ansible-ai-agents/commit/713ea8ae045fc8c4c92507376b09a84018868f0c))

## [1.3.9](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.8...v1.3.9) (2026-12-06)


### Bug Fixes

* **hermes_runtime:** publish the PM-managed uv for the service home ([#109](https://github.com/jpe-ansible/ansible-ai-agents/issues/109)) ([7ae3815](https://github.com/jpe-ansible/ansible-ai-agents/commit/7ae3815e865fd81e536b1db86093b371f8b14075))

## [1.3.8](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.7...v1.3.8) (2026-12-06)


### Bug Fixes

* **hermes_runtime:** give the service user its Hermes home directory ([#106](https://github.com/jpe-ansible/ansible-ai-agents/issues/106)) ([66e77ec](https://github.com/jpe-ansible/ansible-ai-agents/commit/66e77ece3f68e27aaf2f0f9bdc3a64abdc53e80d))

## [1.3.7](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.6...v1.3.7) (2026-12-06)


### Bug Fixes

* **hermes_runtime:** link a missing CLI path to the checkout launcher ([#103](https://github.com/jpe-ansible/ansible-ai-agents/issues/103)) ([91242d4](https://github.com/jpe-ansible/ansible-ai-agents/commit/91242d431616c2ae72f5f35f40acc3e9867a3881))

## [1.3.6](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.5...v1.3.6) (2026-12-05)


### Bug Fixes

* **hermes_runtime:** keep a consumer's guest proxy off controller tasks ([#100](https://github.com/jpe-ansible/ansible-ai-agents/issues/100)) ([a9f8daa](https://github.com/jpe-ansible/ansible-ai-agents/commit/a9f8daa8e6e543d508ed1831fc59fe9fbbcb4635))

## [1.3.5](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.4...v1.3.5) (2026-12-05)


### Bug Fixes

* **hermes_runtime:** run the installer tag lookup without become on the controller ([#97](https://github.com/jpe-ansible/ansible-ai-agents/issues/97)) ([99ffc75](https://github.com/jpe-ansible/ansible-ai-agents/commit/99ffc7599b03c76cc7953f0fdf33ff88032b7dde))

## [1.3.4](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.3...v1.3.4) (2026-12-05)


### Bug Fixes

* **hermes_runtime:** pin the installer to the release commit ([#94](https://github.com/jpe-ansible/ansible-ai-agents/issues/94)) ([fb11189](https://github.com/jpe-ansible/ansible-ai-agents/commit/fb11189a8fe660ad5a1649d6b0f4cf396261984e))

## [1.3.3](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.2...v1.3.3) (2026-11-17)


### Bug Fixes

* **hermes_runtime:** never escalate in the controller archive tasks, and run them in check mode ([#87](https://github.com/jpe-ansible/ansible-ai-agents/issues/87)) ([fc91a62](https://github.com/jpe-ansible/ansible-ai-agents/commit/fc91a622537b5a2d8d68bc9adf519e6001107877))

## [1.3.2](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.1...v1.3.2) (2026-11-17)


### Bug Fixes

* **hermes_runtime:** fetch plugin archives once on the controller ([#84](https://github.com/jpe-ansible/ansible-ai-agents/issues/84)) ([98486d9](https://github.com/jpe-ansible/ansible-ai-agents/commit/98486d996b8d008028686b5cf50f6723e12b6b78))

## [1.3.1](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.3.0...v1.3.1) (2026-11-17)


### Bug Fixes

* **hermes_runtime:** bound the plugin archive download ([#81](https://github.com/jpe-ansible/ansible-ai-agents/issues/81)) ([e98dce7](https://github.com/jpe-ansible/ansible-ai-agents/commit/e98dce72778e52f00e856a810435a63735858ce0))

## [1.3.0](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.10...v1.3.0) (2026-11-16)


### Features

* **hermes_runtime:** add an installer skip-browser switch ([#78](https://github.com/jpe-ansible/ansible-ai-agents/issues/78)) ([2b965f8](https://github.com/jpe-ansible/ansible-ai-agents/commit/2b965f8684a7fde57bd4edad0f43a48b29642221))

## [1.2.10](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.9...v1.2.10) (2026-11-04)


### Bug Fixes

* **hermes_runtime:** set the plugin directory mode from the source ([#72](https://github.com/jpe-ansible/ansible-ai-agents/issues/72)) ([5dfbca7](https://github.com/jpe-ansible/ansible-ai-agents/commit/5dfbca7f46193868fb62a6265ecbc5ab61bee6d7))

## [1.2.9](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.8...v1.2.9) (2026-10-30)


### Bug Fixes

* **hermes_runtime:** let the service user read the install stamp ([#69](https://github.com/jpe-ansible/ansible-ai-agents/issues/69)) ([c151b74](https://github.com/jpe-ansible/ansible-ai-agents/commit/c151b74024662efeac3abb0f36e9ee0362a14a49))

## [1.2.8](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.7...v1.2.8) (2026-10-30)


### Bug Fixes

* **hermes_runtime:** search install state recursively for unfinished repairs ([#66](https://github.com/jpe-ansible/ansible-ai-agents/issues/66)) ([389c4be](https://github.com/jpe-ansible/ansible-ai-agents/commit/389c4beb6672d3d5813a55119f9b500402128467))

## [1.2.7](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.6...v1.2.7) (2026-10-30)


### Bug Fixes

* **hermes_runtime:** repair an unfinished dependency environment as the service user ([#63](https://github.com/jpe-ansible/ansible-ai-agents/issues/63)) ([e813ee6](https://github.com/jpe-ansible/ansible-ai-agents/commit/e813ee67dd48a60611e89e5c5cf23f07f2e1ef5a))

## [1.2.6](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.5...v1.2.6) (2026-10-30)


### Bug Fixes

* **hermes_runtime:** trust the root-owned checkout in the system git config ([#60](https://github.com/jpe-ansible/ansible-ai-agents/issues/60)) ([5541595](https://github.com/jpe-ansible/ansible-ai-agents/commit/5541595a7abfec80df4a123f542a640bc76b0d10))

## [1.2.5](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.4...v1.2.5) (2026-10-30)


### Bug Fixes

* **hermes_runtime:** give the service user its install and tool state ([#57](https://github.com/jpe-ansible/ansible-ai-agents/issues/57)) ([e57a9fe](https://github.com/jpe-ansible/ansible-ai-agents/commit/e57a9fe287bf418099ae53dc5e438ee0f78d22df))

## [1.2.4](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.3...v1.2.4) (2026-10-30)


### Bug Fixes

* **hermes_runtime:** remove checkout launchers bound to root's Hermes home ([#54](https://github.com/jpe-ansible/ansible-ai-agents/issues/54)) ([8809291](https://github.com/jpe-ansible/ansible-ai-agents/commit/880929160a6293864b9f34b348c1c794453b2bad))

## [1.2.3](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.2...v1.2.3) (2026-10-29)


### Bug Fixes

* **hermes_runtime:** remove root-home install state by listing it ([#51](https://github.com/jpe-ansible/ansible-ai-agents/issues/51)) ([e402860](https://github.com/jpe-ansible/ansible-ai-agents/commit/e4028605e886263a168353b3144eb8fd897080b8))

## [1.2.2](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.1...v1.2.2) (2026-10-29)


### Bug Fixes

* **hermes_runtime:** report the launcher binding when the version read fails ([#48](https://github.com/jpe-ansible/ansible-ai-agents/issues/48)) ([3f1a60f](https://github.com/jpe-ansible/ansible-ai-agents/commit/3f1a60fbebef66b2f7a650be2bdea0f02206cbae))

## [1.2.1](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.2.0...v1.2.1) (2026-10-28)


### Bug Fixes

* **hermes_runtime:** bind the launcher to the service home ([#45](https://github.com/jpe-ansible/ansible-ai-agents/issues/45)) ([25ed638](https://github.com/jpe-ansible/ansible-ai-agents/commit/25ed638659132f00d7970704deac290433734a44))

## [1.2.0](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.1.5...v1.2.0) (2026-10-28)


### Features

* **hermes_runtime:** publish the PM-selected virtualenv ([#41](https://github.com/jpe-ansible/ansible-ai-agents/issues/41)) ([1bc9ac7](https://github.com/jpe-ansible/ansible-ai-agents/commit/1bc9ac7d047531a3bd1e7c14edac645c415bc5ae))

## [1.1.5](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.1.4...v1.1.5) (2026-10-28)


### Bug Fixes

* **hermes_runtime:** build and verify the PM-selected environment ([#39](https://github.com/jpe-ansible/ansible-ai-agents/issues/39)) ([0fa0826](https://github.com/jpe-ansible/ansible-ai-agents/commit/0fa08260251a38aa1b74232da9e874127fd805b2))

## [1.1.4](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.1.3...v1.1.4) (2026-10-28)


### Bug Fixes

* **hermes_runtime:** point the installer at the managed install dir ([#36](https://github.com/jpe-ansible/ansible-ai-agents/issues/36)) ([aa4d15c](https://github.com/jpe-ansible/ansible-ai-agents/commit/aa4d15c7ad829458f0a5f95d6b4098ec79d44eb2))

## [1.1.3](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.1.2...v1.1.3) (2026-10-28)


### Bug Fixes

* **hermes_runtime:** rerun installer stages on an existing checkout ([#33](https://github.com/jpe-ansible/ansible-ai-agents/issues/33)) ([755355d](https://github.com/jpe-ansible/ansible-ai-agents/commit/755355de2ef6ae9ed575a00a129b0e8432bb1065))

## [1.1.2](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.1.1...v1.1.2) (2026-10-28)


### Bug Fixes

* **hermes_runtime:** reinstall when the runtime venv Python differs from the PM pin ([#30](https://github.com/jpe-ansible/ansible-ai-agents/issues/30)) ([d1f1282](https://github.com/jpe-ansible/ansible-ai-agents/commit/d1f1282c61e31cd7bbc7bbebea2099fec7cc510d))

## [1.1.1](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.1.0...v1.1.1) (2026-10-28)


### Bug Fixes

* **hermes_runtime:** match the installed CLI version by its banner title ([#25](https://github.com/jpe-ansible/ansible-ai-agents/issues/25)) ([55c1fda](https://github.com/jpe-ansible/ansible-ai-agents/commit/55c1fda4d4b07003fad4dddaed2bd39b7cc2ecf6))

## [1.1.0](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.0.2...v1.1.0) (2026-10-28)


### Features

* **hermes_runtime:** install checksum-pinned plugins into each home ([#24](https://github.com/jpe-ansible/ansible-ai-agents/issues/24)) ([bfb3366](https://github.com/jpe-ansible/ansible-ai-agents/commit/bfb3366cd5b73c087385d218a9db18f57d068aad))


### Bug Fixes

* **hermes_runtime:** time out the first-install run ([#22](https://github.com/jpe-ansible/ansible-ai-agents/issues/22)) ([038e10b](https://github.com/jpe-ansible/ansible-ai-agents/commit/038e10b872c115296aa1115342df2f7b61e83146))

## [1.0.2](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.0.1...v1.0.2) (2026-10-20)


### Bug Fixes

* **hermes_runtime:** skip the checkout pin check mode cannot predict ([#20](https://github.com/jpe-ansible/ansible-ai-agents/issues/20)) ([bd620cd](https://github.com/jpe-ansible/ansible-ai-agents/commit/bd620cd3f48a1ef083859366aa1c9b7d5e1bc92b))

## [1.0.1](https://github.com/jpe-ansible/ansible-ai-agents/compare/v1.0.0...v1.0.1) (2026-10-14)


### Bug Fixes

* **hermes_runtime:** skip the checkout pin and reinstall when the CLI reports the pinned release ([#12](https://github.com/jpe-ansible/ansible-ai-agents/issues/12)) ([2456a81](https://github.com/jpe-ansible/ansible-ai-agents/commit/2456a817cd80ef5a5619d8f57310aa2c8a6cca45))

## 1.0.0 (2026-10-13)


### Features

* add the agent roster contract collection scaffold ([#1](https://github.com/jpe-ansible/ansible-ai-agents/issues/1)) ([09ced39](https://github.com/jpe-ansible/ansible-ai-agents/commit/09ced39f223822e2a4842236740c83264e29a8ae))
* **hermes_runtime:** add install and units entry points ([#8](https://github.com/jpe-ansible/ansible-ai-agents/issues/8)) ([e6f0bd4](https://github.com/jpe-ansible/ansible-ai-agents/commit/e6f0bd48014c8546096f41be1b72f48bbdff78f6))
* **hermes_runtime:** add the pinned Hermes install and systemd unit role ([#6](https://github.com/jpe-ansible/ansible-ai-agents/issues/6)) ([cf567ac](https://github.com/jpe-ansible/ansible-ai-agents/commit/cf567acfb0fef80787ef8d3745761540faeda3fd))

## Changelog

Release notes are maintained by Release Please.
