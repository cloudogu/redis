# Redis Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v8.12.0-1] - 2026-12-04
### Changed
- [#54] Update redis to v8.12.0

## [v8.10.3-1] - 2026-11-19
### Changed
- [#52] Update redis to v8.10.3
- [#52] Update base image to v3.24.4-1
- [#52] Grant redis default user access to all Pub/Sub channels
- [#52] Save ACL channel permissions before upgrading from redis 6
  - Redis 7 and newer deny Pub/Sub to ACL users without an explicit channel rule
  - `pre-upgrade.sh` runs `ACL SAVE` in the old redis 6 container, which writes `&*` for every user into `data/service-accounts.acl`

## [v6.2.24-2] - 2026-09-17
### Changed
- [#50] Update base image to v3.24.1-3
- [#50] Bump golang to v1.26.6
### Security
- [#50] Fix [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/CVE-2026-56854)

## [v6.2.24-1] - 2026-09-04
### Changed
- [#46] Update redis to v6.2.24
### Security
- [#46] Rotate `default_admin_password` once on every instance, replacing a value that was generated insecurely
  - The rotation happens in `startup.sh` before the redis server starts, guarded by the new config key `default_admin_password_rotated`
  - Only the `default` user's line in `data/service-accounts.acl` is rewritten; service accounts of other dogus are kept
- [#46] Store the `default` user's password in `data/service-accounts.acl` as a SHA-256 hash instead of plaintext
  - For the rotation as well as for fresh installations
  - This way the volume no longer holds plaintext password

## [v6.2.23-1] - 2026-08-05
### Changed
- [#44] Update base image to v3.24.1-2
- [#44] Update redis to v6.2.23
- [#44] Update go dependencies

## [v6.2.22-1] - 2026-06-26
### Changed
- [#41] Update base image to v3.24.1-1
- [#41] Update redis to v6.2.22
### Security
- [#41] Fix [CVE-2026-31789](https://nvd.nist.gov/vuln/detail/CVE-2026-31789)
- [#41] Stop advertising Redis as a web application

## [v6.2.21-4] - 2026-02-18
### Fixed
- [#39] Upgrade base-image to 3.23.3-4
    - This fixes a bug in doguctl, to not check the local config if volume is not mounted.

## [v6.2.21-3] - 2026-02-13
### Security
- [#37] Fix Go stdlib CVE-2025-68121

## [v6.2.21-2] - 2026-01-29
### Changed
- [#35] Update Makefiles to v10.5.0
- [#35] Update build-time stage images
### Security
- [#35] Fixes [CVE-2026-0861](https://avd.aquasec.com/nvd/2026/cve-2026-0861)

## [v6.2.21-1] - 2025-11-06
### Changed 
- [#33] Update redis to 6.2.21
- [#33] Added wget for MN integrationtest 

## [v6.2.20-1] - 2025-10-07
### Changed 
- [#31] Update redis to 6.2.20
### Security
- [#31] CVE Fixes:
* [CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844) - A Lua script may lead to remote code execution  
* [CVE-2025-46817](https://nvd.nist.gov/vuln/detail/CVE-2025-46817) - A Lua script may lead to integer overflow and potential RCE  
* [CVE-2025-46818](https://www.wiz.io/vulnerability-database/cve/cve-2025-46818) - A Lua script can be executed in the context of another user  
* [CVE-2025-46819](https://nvd.nist.gov/vuln/detail/CVE-2025-46819) - LUA out-of-bound read  

## [v6.2.19-1] - 2025-07-08
### Changed 
- [#29] Update redis to 6.2.19
- [#29] Implemented pipe-build-lib
- [#29] Upgraded golang to 1.22.4

## [v6.2.17-3] - 2025-04-25
### Changed
- [#27] Set sensible resource requests and limits

## [v6.2.17-2] - 2025-02-12
### Changed
- [#25] Add missing keys to dogu.json

## [v6.2.17-1] - 2025-01-24
### Changed 
- [#21] Update redis to 6.2.17
- [#21] Update golang to 1.21.12 to fix CVE-2023-24538, CVE-2023-24540, CVE-2024-24790
- [#21] Update Base to 3.15.11-4
- [#21] Update ces-build-lib to 4.0.1
- [#21] Update dogu-build-lib to v3.0.0
- [#19] Update Makefiles to 9.5.3
- [#23] Add PreRelease-Build-Step

## [v6.2.14-4] - 2024-09-25
### Fixed
- Add local config volume to fix issue #16

### Changed
- Upgrade Makefiles to 9.2.1

## [v6.2.14-3] - 2024-09-18
### Changed
- Relicense to AGPL-3.0-only

## [v6.2.14-2] - 2024-08-07
### Changed
- [#12] Upgrade base image to 3.15.11-2

### Security
- fix CVE-2024-41110

## [v6.2.14-1] - 2024-07-03
### Changed
- [#8] Upgrade base image to 3.15.11-1
- [#8] Upgrade redis to 6.2.14-r0

### Removed
- [#8] State check for `upgrading`, since that state is never set.

## [v6.2.12-1] - 2023-04-21
### Changed
- Upgrade base image to 3.15.8-1 (#6)
- Upgrade redis to 6.2.12-r0 (#6)

## [v6.2.6-2] - 2022-04-11
### Changed
- Upgrade base image to 3.15.3-1
- Upgrade zlib package to fix CVE-2018-25032; #3

## [v6.2.6-1] - 2017-06-20
### Added
- First version of the redis Dogu (#1)
