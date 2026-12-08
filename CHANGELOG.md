# Changelog

All notable changes to this project are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/).

## [1.1.1] - 2026-12-04

### Changed
- Rewrote the README: new introduction, install and quick start first, model and MCP tool overview, example prompts.
- Updated the plugin description to match the current catalog (10,000+ AI tools & models, optional MCP tools).
- Added a banner and a demo to the README.

### Added
- CHANGELOG, CONTRIBUTING, SECURITY, CODEOWNERS, issue and pull request templates.

No code changes in this release.

## [1.1.0]

### Added
- Opt-in AI/ML API MCP server setup in `hermes model` (off by default, written to `config.yaml` only on an explicit yes, added with `trust: untrusted`, never overwrites an existing entry).
- Marketplace banner.

## [1.0.0]

### Added
- Initial release: `aimlapi` model provider for Hermes Agent over the OpenAI-compatible endpoint, guided sign-up, live model picker with a curated fallback list, opt-in attribution headers.
