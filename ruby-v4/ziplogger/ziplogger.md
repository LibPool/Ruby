# ziplogger

**Tag**: web, cli, serialization, networking, filesystem

## 简介

Ruby client and ::Logger for ZipLogger (https://ziplogger.ai). A logging call never blocks and never raises: entries buffer in a bounded queue and ship as NDJSON batches with retry and backoff (429-aware), drop-on-backpressure, and automatic enrichment (source, release, commit SHA, environment, hostname). Optional Rack middleware for ZipLogger Bot Protection (require "ziplogger/bot_protection"). Standard library only.

## 官网

- 主页: https://ziplogger.ai
- 源码仓库: https://github.com/ziploggerhq/ZipLogger_Client/tree/main/sdk_ruby
- 文档: https://github.com/ziploggerhq/ZipLogger_Client/blob/main/docs/ruby.md
- 更新日志: https://github.com/ziploggerhq/ZipLogger_Client/blob/main/sdk_ruby/CHANGELOG.md
- 问题追踪: https://github.com/ziploggerhq/ZipLogger_Client/issues
- RubyGems: https://rubygems.org/gems/ziplogger

## 历史版本号

- 0.5.0 (2026-12-15)

## 获取地址

- RubyGems: https://rubygems.org/gems/ziplogger
- gem 安装: `gem install ziplogger`
- Bundler: `gem "ziplogger"`
- 最新版本: 0.5.0
- 最新版归档: https://rubygems.org/downloads/ziplogger-0.5.0.gem
- 版本锁定: `gem "ziplogger", "~> 0.5.0"`
- 中央仓库: https://rubygems.org/
