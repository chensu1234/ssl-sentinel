# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-04-08

### Added
- Initial release
- SSL/TLS certificate expiration monitoring
- Automatic certificate retrieval from servers
- Support for Slack Webhook notifications (Block Kit format)
- Support for Bark push notifications (iOS)
- Config file parsing (`domain:port` format)
- Environment variable configuration support
- Daemon mode for continuous monitoring
- JSON output mode for monitoring system integration
- Verbose logging with timestamps
- Certificate details: issuer, subject, validity dates, serial number, signature algorithm
- Status classification: expired, critical (≤7d), warning (≤30d), healthy
- Multi-notification channel support (Console, Slack, Bark)
