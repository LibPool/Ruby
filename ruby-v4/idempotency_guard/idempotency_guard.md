# idempotency_guard

**Tag**: web, cli

## 简介

Rack middleware that makes POST and PATCH requests safe to retry using an Idempotency-Key header. Replays the saved response for retries, answers 409 while the first request is still running, answers 422 when a key is reused for a different request, and isolates keys per client. Pluggable stores (memory, or any Rails.cache compatible cache). Pure Ruby, zero dependencies.

## 官网

- 主页: https://github.com/radwanalmsora/idempotency_guard
- 更新日志: https://github.com/radwanalmsora/idempotency_guard/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/radwanalmsora/idempotency_guard/issues
- RubyGems: https://rubygems.org/gems/idempotency_guard

## 历史版本号

- 0.1.0 (2026-12-19)

## 获取地址

- RubyGems: https://rubygems.org/gems/idempotency_guard
- gem 安装: `gem install idempotency_guard`
- Bundler: `gem "idempotency_guard"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/idempotency_guard-0.1.0.gem
- 版本锁定: `gem "idempotency_guard", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
