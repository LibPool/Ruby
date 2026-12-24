# sequel-sqlformat

**Tag**: database, data

## 简介

Adds Database#format_sql and Dataset#formatted_sql to Sequel. Formatting runs inside the Ruby process through a native extension (magnus) that wraps the Rust sqlformat crate, so no external process starts and many statements format in milliseconds.

## 官网

- 主页: https://github.com/outcomesinsights/sequel-sqlformat
- 更新日志: https://github.com/outcomesinsights/sequel-sqlformat/blob/main/CHANGELOG.md
- RubyGems: https://rubygems.org/gems/sequel-sqlformat

## 历史版本号

- 0.1.0 (2026-10-28)
- 0.1.0-arm64-darwin (2026-10-28)
- 0.1.0-x86_64-darwin (2026-10-28)
- 0.1.0-aarch64-linux (2026-10-28)
- 0.1.0-x86_64-linux (2026-10-28)

## 获取地址

- RubyGems: https://rubygems.org/gems/sequel-sqlformat
- gem 安装: `gem install sequel-sqlformat`
- Bundler: `gem "sequel-sqlformat"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/sequel-sqlformat-0.1.0.gem
- 版本锁定: `gem "sequel-sqlformat", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
