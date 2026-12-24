# parket

**Tag**: filesystem

## 简介

Parket reads and writes Apache Parquet files from Ruby. It is built on
the Apache arrow-rs parquet crate and puts its effort into the binding
layer: direct conversion between Arrow and Ruby objects, typed column
buffers, and decoding and encoding on threads outside the GVL. It
reads flat and nested columns. It writes flat columns, from rows,
column batches or packed buffers, checks every value against its
column, and puts a file at its path only when it is complete.

## 官网

- 主页: https://github.com/momiji-rs/parket
- 更新日志: https://github.com/momiji-rs/parket/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/momiji-rs/parket/issues
- RubyGems: https://rubygems.org/gems/parket

## 历史版本号

- 0.2.2 (2026-12-04)
- 0.2.2-x86_64-linux-musl (2026-12-04)
- 0.2.2-x86_64-linux-gnu (2026-12-04)
- 0.2.2-x86_64-darwin (2026-12-04)
- 0.2.2-arm64-darwin (2026-12-04)
- 0.2.2-aarch64-linux-musl (2026-12-04)
- 0.2.2-aarch64-linux-gnu (2026-12-04)
- 0.2.1 (2026-12-02)
- 0.2.1-x86_64-linux-musl (2026-12-02)
- 0.2.1-x86_64-linux-gnu (2026-12-02)
- 0.2.1-x86_64-darwin (2026-12-02)
- 0.2.1-arm64-darwin (2026-12-02)
- 0.2.1-aarch64-linux-musl (2026-12-02)
- 0.2.1-aarch64-linux-gnu (2026-12-02)
- 0.2.0 (2026-12-01)
- 0.2.0-x86_64-linux-musl (2026-12-01)
- 0.2.0-x86_64-linux-gnu (2026-12-01)
- 0.2.0-x86_64-darwin (2026-12-01)
- 0.2.0-arm64-darwin (2026-12-01)
- 0.2.0-aarch64-linux-musl (2026-12-01)
- 0.2.0-aarch64-linux-gnu (2026-12-01)
- 0.1.1 (2026-11-29)
- 0.1.1-x86_64-linux-musl (2026-11-29)
- 0.1.1-x86_64-linux-gnu (2026-11-29)
- 0.1.1-x86_64-darwin (2026-11-29)
- 0.1.1-arm64-darwin (2026-11-29)
- 0.1.1-aarch64-linux-musl (2026-11-29)
- 0.1.1-aarch64-linux-gnu (2026-11-29)
- 0.1.0 (2026-11-29)
- 0.0.0 (2026-11-28)

## 获取地址

- RubyGems: https://rubygems.org/gems/parket
- gem 安装: `gem install parket`
- Bundler: `gem "parket"`
- 最新版本: 0.2.2
- 最新版归档: https://rubygems.org/downloads/parket-0.2.2.gem
- 版本锁定: `gem "parket", "~> 0.2.2"`
- 中央仓库: https://rubygems.org/
