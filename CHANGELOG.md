# Changelog

All notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org).

## [Unreleased]

### Fixed

- `appsettings.json` used the section name `GoogleFirebaseCredentials`, but the app reads `GoogleCredential`, so the Firebase credentials were never found.
- `dotnet run` started without the Development environment, so Swagger and user secrets were off. A `PN` launch profile now sets it.
- README: the clone command, endpoints and configuration keys now match the code.

### Added

- User secrets for the Firebase and Notification Hubs keys.
- MIT license notice in the README, CI build, issue and pull request templates, contributing guide, security policy and this changelog.
