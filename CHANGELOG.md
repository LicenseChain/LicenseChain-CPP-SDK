# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Documented the `POST /v1/licenses/activate` and `POST /v1/licenses/deactivate` request and response contract. This SDK still does not ship an HTTP client for those routes.
- Removed optional in-repo Conan and vcpkg packaging skeletons; install via CMake from GitHub source.

## [1.0.1] - 2026-10-10

- Relicensed public surface under Elastic License 2.0 (ELv2).
- Raised C++ standard to C++20 and CMake minimum to 3.16.
- Added Dependabot for GitHub Actions and a CMake CI workflow.

## [1.0.0] - 2026-04-06

- Initial public SDK surface with repository documentation kit.
