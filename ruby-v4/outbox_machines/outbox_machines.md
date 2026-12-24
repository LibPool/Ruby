# outbox_machines

**Tag**: web

## 简介

Tracks every message owed to the outside world as pending, claimed by one attempt, confirmed or dead. Each claim carries an attempt identity issued once and never again, so a late worker cannot settle an attempt handed to someone else, and a lease that runs out is reported as an unknown outcome, not a failure. Bound to Ruby from the no_std outbox-machines crate: the delivery policy only, not a transactional outbox, a queue or a retry engine.

## 官网

- 主页: https://github.com/seuros/outbox_machines
- RubyGems: https://rubygems.org/gems/outbox_machines

## 历史版本号

- 0.8.1-x86_64-linux-musl (2026-11-16)
- 0.8.1-x86_64-darwin (2026-11-16)
- 0.8.1-x86_64-linux (2026-11-16)
- 0.8.1-aarch64-linux (2026-11-16)
- 0.8.1-arm64-darwin (2026-11-16)
- 0.8.1 (2026-11-16)

## 获取地址

- RubyGems: https://rubygems.org/gems/outbox_machines
- gem 安装: `gem install outbox_machines`
- Bundler: `gem "outbox_machines"`
- 最新版本: 0.8.1
- 最新版归档: https://rubygems.org/downloads/outbox_machines-0.8.1.gem
- 版本锁定: `gem "outbox_machines", "~> 0.8.1"`
- 中央仓库: https://rubygems.org/
