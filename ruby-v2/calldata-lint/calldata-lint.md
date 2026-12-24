# calldata-lint

**Tag**: web, serialization, networking, tooling, filesystem, data

## 简介

calldata-lint checks structured call-data JSON records (AI voice-agent call exports, telephony webhooks, CRM call logs) before they reach your systems. It verifies required fields (call_id, started_at, direction, from_number, to_number), field types, ISO-8601 timestamp validity and UTC normalization, E.164 phone-number format, negative/oversize duration checks, empty-transcript capture warnings, and HTTPS recording URLs. Supports extra required fields, --strict CI gating, --json output, and multiple files. Zero runtime dependencies — stdlib only (json, optparse, time).

## 官网

- 主页: https://develoapps.com/
- RubyGems: https://rubygems.org/gems/calldata-lint

## 历史版本号

- 1.0.0 (2026-10-31)

## 获取地址

- RubyGems: https://rubygems.org/gems/calldata-lint
- gem 安装: `gem install calldata-lint`
- Bundler: `gem "calldata-lint"`
- 最新版本: 1.0.0
- 最新版归档: https://rubygems.org/downloads/calldata-lint-1.0.0.gem
- 版本锁定: `gem "calldata-lint", "~> 1.0.0"`
- 中央仓库: https://rubygems.org/
