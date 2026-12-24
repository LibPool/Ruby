# rails-observe

**Tag**: web, database, serialization

## 简介

The in-app half of rails-observe, an alpha release. It tags every span and event with the running release, turns each SQL statement into a masked span, writes structured JSON events, classifies exception stack frames, and redacts all of it before it leaves the app, so the rails-observe-toolkit gem can find and explain problems from telemetry alone. It only emits telemetry: it never queries a backend and holds no credentials for one.

## 官网

- 主页: https://github.com/jeferson-sb/rails-observe
- 源码仓库: https://github.com/jeferson-sb/rails-observe/tree/main/gems/rails-observe
- 文档: https://github.com/jeferson-sb/rails-observe/blob/main/gems/rails-observe/README.md
- 更新日志: https://github.com/jeferson-sb/rails-observe/blob/main/gems/rails-observe/CHANGELOG.md
- 问题追踪: https://github.com/jeferson-sb/rails-observe/issues
- RubyGems: https://rubygems.org/gems/rails-observe

## 历史版本号

- 0.2.0 (2026-12-22)
- 0.1.2 (2026-12-16)
- 0.1.1 (2026-12-16)
- 0.1.0 (2026-12-16)

## 获取地址

- RubyGems: https://rubygems.org/gems/rails-observe
- gem 安装: `gem install rails-observe`
- Bundler: `gem "rails-observe"`
- 最新版本: 0.2.0
- 最新版归档: https://rubygems.org/downloads/rails-observe-0.2.0.gem
- 版本锁定: `gem "rails-observe", "~> 0.2.0"`
- 中央仓库: https://rubygems.org/
