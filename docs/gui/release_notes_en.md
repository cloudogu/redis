# Release Notes

Below you will find the release notes for the Redis Dogu. 

Technical details on a release can be found in the corresponding Changelog.

## [Unreleased]

## [v8.12.0-1] - 2026-12-04
### Changed
- Redis has been updated to version v8.12.0 [Release Notes](https://github.com/redis/redis/releases/tag/8.12.0)

## [v8.10.3-1] - 2026-11-19
### Changed
- Redis has been updated to version v8.10.3 [Release Notes](https://github.com/redis/redis/releases/tag/8.10.3)
- Existing Redis users, including the service accounts of other dogus, keep their access to Pub/Sub channels after the upgrade; no action is required.
- Redis 8 stores its data in a format that older Redis versions cannot read. A downgrade to an older version of this dogu is therefore not possible after the upgrade.

## [v6.2.24-2] - 2026-09-17
### Security
- Fix vulnerability [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/CVE-2026-56854)

## [v6.2.24-1] - 2026-09-04
### Changed
- Redis has been updated to version v6.2.24 [Release Notes](https://github.com/redis/redis/releases/tag/6.2.24)
### Security
- The password of the redis administration user is replaced once by a more securely generated one. The access of other dogus to redis stays unchanged; no action is required.

## [v6.2.23-1] - 2026-08-05
- We have only made technical changes. You can find more details in the changelogs.

## [v6.2.22-1] - 2026-06-26
### Security
- Fix vulnerability [CVE-2026-31789](https://nvd.nist.gov/vuln/detail/CVE-2026-31789)
- Redis is no longer advertised as a web application.

## [v6.2.21-4] - 2026-02-18
- We have only made technical changes. You can find more details in the changelogs.

## [v6.2.21-3] - 2026-02-13
### Security
- Fix CVE-2025-68121

## [v6.2.21-2] - 2026-01-29
### Security
- [CVE-2026-0861](https://avd.aquasec.com/nvd/2026/cve-2026-0861) closed.
### Changed
- Furthermore only made technical changes. You can find more details in the changelogs.

## [v6.2.21-1] - 2025-11-06
### Changed 
- Redis has been updated to version v6.2.21 [Release Notes](https://github.com/redis/redis/releases/tag/6.2.21)
### Security

## [v6.2.20-1] - 2025-10-07
### Changed 
- Redis has been updated to version v6.2.20 [Release Notes](https://github.com/redis/redis/releases/tag/6.2.20)
### Security
- CVE Fixes:
* [CVE-2025-49844](https://nvd.nist.gov/vuln/detail/CVE-2025-49844) – A Lua script may lead to remote code execution  
* [CVE-2025-46817](https://nvd.nist.gov/vuln/detail/CVE-2025-46817) – A Lua script may lead to integer overflow and potential RCE  
* [CVE-2025-46818](https://www.wiz.io/vulnerability-database/cve/cve-2025-46818) – A Lua script can be executed in the context of another user  
* [CVE-2025-46819](https://nvd.nist.gov/vuln/detail/CVE-2025-46819) – Lua out-of-bound read  

## [v6.2.19-1] - 2025-07-08
### Changed 
- Redis has been updated to version v6.2.19 [Release Notes](https://github.com/redis/redis/releases/tag/6.2.19)

## [v6.2.17-3] - 2025-04-25
### Changed
- Usage of memory and CPU was optimized for the Kubernetes Mutlinode environment.

## [v6.2.17-2] - 2025-02-12
We have only made technical changes. You can find more details in the changelogs.

## [v6.2.17-1] - 2025-01-24

### Redis 6.2.17 (January 6, 2025)
- **Security Fixes**
  - **CVE-2024-46981**: Fixed an issue where Lua script commands could lead to remote code execution.


### Redis 6.2.16 (October 2, 2024)
- **Security Fixes**
  - **CVE-2024-31449**: Resolved an issue where Lua library commands could lead to a stack overflow, potentially resulting in remote code execution.
  - **CVE-2024-31227**: Fixed a potential denial-of-service vulnerability due to malformed ACL selectors.
  - **CVE-2024-31228**: Addressed a potential denial-of-service vulnerability caused by unbounded pattern matching.

### Redis 6.2.15 (October 18, 2023)
- **Security Fixes**
  - **CVE-2023-45145**: Addressed a race condition during startup caused by the incorrect order of `listen(2)` and `chmod(2)` system calls. This vulnerability could allow another process to bypass the intended Unix socket permissions.

## Release 6.2.14-3

- Relicense own code to AGPL-3.0-only
