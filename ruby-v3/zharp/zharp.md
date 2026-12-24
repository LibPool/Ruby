# zharp

**Tag**: web, database, networking, data

## 简介

One gem for Zharp Application Monitoring. Rails starts it by itself; Rack apps add `use Zharp::Rack`;
scripts and workers call `Zharp.init`. Built on the official OpenTelemetry SDK: requests, database
queries, outgoing HTTP calls and jobs are traced, each error is reported once with the code that
ran, headers are recorded with secrets filtered, failed queries carry their statement, and each log
line in a request ends with its trace and span id.

## 官网

- 主页: https://zharp.io
- 源码仓库: https://github.com/zharp-io/zharp-ruby-lib
- 文档: https://zharp.io/docs
- 更新日志: https://github.com/zharp-io/zharp-ruby-lib/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/zharp-io/zharp-ruby-lib/issues
- RubyGems: https://rubygems.org/gems/zharp

## 历史版本号

- 0.1.0 (2026-11-22)

## 获取地址

- RubyGems: https://rubygems.org/gems/zharp
- gem 安装: `gem install zharp`
- Bundler: `gem "zharp"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/zharp-0.1.0.gem
- 版本锁定: `gem "zharp", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
