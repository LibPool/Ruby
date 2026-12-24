# rails-observe-toolkit

**Tag**: web, cli, devops

## 简介

The out-of-process half of rails-observe, an alpha release. It reads an app's telemetry from Tempo, Prometheus, Loki and Sentry through GET-only, allowlisted requests, and never changes anything in them. It ships analyzers (slow endpoints, deploy diffs, repeated queries, exception explainer), a CLI, an MCP server for AI agents, redaction over every output, and an investigation loop with incident memory. It runs outside the Rails app and has no dependency on Rails.

## 官网

- 主页: https://github.com/jeferson-sb/rails-observe
- 源码仓库: https://github.com/jeferson-sb/rails-observe/tree/main/gems/rails-observe-toolkit
- 文档: https://github.com/jeferson-sb/rails-observe/blob/main/gems/rails-observe-toolkit/README.md
- 更新日志: https://github.com/jeferson-sb/rails-observe/blob/main/gems/rails-observe-toolkit/CHANGELOG.md
- 问题追踪: https://github.com/jeferson-sb/rails-observe/issues
- RubyGems: https://rubygems.org/gems/rails-observe-toolkit

## 历史版本号

- 0.2.0 (2026-12-22)
- 0.1.1 (2026-12-16)
- 0.1.0 (2026-12-16)

## 获取地址

- RubyGems: https://rubygems.org/gems/rails-observe-toolkit
- gem 安装: `gem install rails-observe-toolkit`
- Bundler: `gem "rails-observe-toolkit"`
- 最新版本: 0.2.0
- 最新版归档: https://rubygems.org/downloads/rails-observe-toolkit-0.2.0.gem
- 版本锁定: `gem "rails-observe-toolkit", "~> 0.2.0"`
- 中央仓库: https://rubygems.org/
