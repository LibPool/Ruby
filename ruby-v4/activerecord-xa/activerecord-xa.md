# activerecord-xa

**Tag**: database, data

## 简介

Nested transaction blocks on different databases look atomic but are not:
the inner one commits when its block exits. ActiveRecord::XA runs them as one
transaction with MySQL's XA two-phase commit, so every database commits or
none does. A durable decision log and a recovery task finish whatever a
crash leaves half done. Models are used exactly as normal inside the block.

## 官网

- 主页: https://github.com/studio51/activerecord-xa
- 文档: https://github.com/studio51/activerecord-xa/tree/main/docs
- 更新日志: https://github.com/studio51/activerecord-xa/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/studio51/activerecord-xa/issues
- RubyGems: https://rubygems.org/gems/activerecord-xa

## 历史版本号

- 0.1.0 (2026-11-27)

## 获取地址

- RubyGems: https://rubygems.org/gems/activerecord-xa
- gem 安装: `gem install activerecord-xa`
- Bundler: `gem "activerecord-xa"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/activerecord-xa-0.1.0.gem
- 版本锁定: `gem "activerecord-xa", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
