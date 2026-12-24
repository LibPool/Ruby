# dedup_machines

**Tag**: library

## 简介

A bounded claim ledger: claim a key before acting on a message, and the next copy learns it is in progress or already done instead of causing a second side effect. Claim ids are checked on completion, records expire by TTL, and a full ledger refuses new keys instead of evicting. Bound to Ruby from the no_std dedup-machines crate: in memory, not durable storage or exactly-once delivery.

## 官网

- 主页: https://github.com/seuros/dedup_machines
- RubyGems: https://rubygems.org/gems/dedup_machines

## 历史版本号

- 0.7.2-x86_64-linux-musl (2026-11-16)
- 0.7.2-x86_64-darwin (2026-11-16)
- 0.7.2-arm64-darwin (2026-11-16)
- 0.7.2-aarch64-linux (2026-11-16)
- 0.7.2-x86_64-linux (2026-11-16)
- 0.7.2 (2026-11-16)
- 0.2.2-x86_64-linux-musl (2026-11-10)
- 0.2.2-aarch64-linux (2026-11-10)
- 0.2.2-x86_64-darwin (2026-11-10)
- 0.2.2-arm64-darwin (2026-11-10)
- 0.2.2-x86_64-linux (2026-11-10)
- 0.2.2 (2026-11-10)

## 获取地址

- RubyGems: https://rubygems.org/gems/dedup_machines
- gem 安装: `gem install dedup_machines`
- Bundler: `gem "dedup_machines"`
- 最新版本: 0.7.2
- 最新版归档: https://rubygems.org/downloads/dedup_machines-0.7.2.gem
- 版本锁定: `gem "dedup_machines", "~> 0.7.2"`
- 中央仓库: https://rubygems.org/
