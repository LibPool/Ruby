# ferrox

**Tag**: web, cli, networking, filesystem

## 简介

Ferrox is a Ruby 4.0+ Ractor-native Rack 3 HTTP/1.1 & HTTP/2 (h2/h2c ALPN) web server powered by Rust (mio + httparse + fluke-hpack + rustls + mimalloc), featuring a built-in per-Ractor Fiber Scheduler, incremental chunked response streaming, zero-copy sendfile, full/partial rack.hijack & WebSockets, Unix domain sockets, native TLS termination, bounded queue/timeout hardening, CLI/Configuration DSL, Rackup handler, and a zero-Ruby pre-Rack CORS engine.

## 官网

- 主页: https://github.com/momiji-rs/ferrox
- 更新日志: https://github.com/momiji-rs/ferrox/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/momiji-rs/ferrox/issues
- RubyGems: https://rubygems.org/gems/ferrox

## 历史版本号

- 0.7.0 (2026-12-12)
- 0.7.0-x86_64-linux (2026-12-12)
- 0.7.0-x86_64-linux-musl (2026-12-12)
- 0.7.0-x86_64-darwin (2026-12-12)
- 0.7.0-arm64-darwin (2026-12-12)
- 0.7.0-aarch64-linux (2026-12-12)
- 0.7.0-aarch64-linux-musl (2026-12-12)
- 0.6.0 (2026-12-11)
- 0.6.0-x86_64-linux (2026-12-11)
- 0.6.0-x86_64-linux-musl (2026-12-11)
- 0.6.0-x86_64-darwin (2026-12-11)
- 0.6.0-arm64-darwin (2026-12-11)
- 0.6.0-aarch64-linux (2026-12-11)
- 0.6.0-aarch64-linux-musl (2026-12-11)
- 0.5.0 (2026-12-11)
- 0.5.0-x86_64-linux (2026-12-11)
- 0.5.0-x86_64-linux-musl (2026-12-11)
- 0.5.0-x86_64-darwin (2026-12-11)
- 0.5.0-arm64-darwin (2026-12-11)
- 0.5.0-aarch64-linux (2026-12-11)
- 0.5.0-aarch64-linux-musl (2026-12-11)
- 0.4.0 (2026-12-11)
- 0.4.0-x86_64-linux (2026-12-11)
- 0.4.0-x86_64-linux-musl (2026-12-11)
- 0.4.0-x86_64-darwin (2026-12-11)
- 0.4.0-arm64-darwin (2026-12-11)
- 0.4.0-aarch64-linux (2026-12-11)
- 0.4.0-aarch64-linux-musl (2026-12-11)
- 0.3.0-x86_64-darwin (2026-12-11)
- 0.3.0-arm64-darwin (2026-12-11)
- 0.3.0-aarch64-linux-musl (2026-12-11)
- 0.3.0-x86_64-linux-musl (2026-12-11)
- 0.3.0-aarch64-linux (2026-12-11)
- 0.3.0-x86_64-linux (2026-12-11)
- 0.3.0 (2026-12-11)
- 0.2.0-x86_64-darwin (2026-12-11)
- 0.2.0-arm64-darwin (2026-12-11)
- 0.2.0-aarch64-linux-musl (2026-12-11)
- 0.2.0-x86_64-linux-musl (2026-12-11)
- 0.2.0-aarch64-linux (2026-12-11)
- 0.2.0-x86_64-linux (2026-12-11)
- 0.2.0 (2026-12-11)
- 0.1.0 (2026-12-11)
- 0.0.1 (2026-12-10)

## 获取地址

- RubyGems: https://rubygems.org/gems/ferrox
- gem 安装: `gem install ferrox`
- Bundler: `gem "ferrox"`
- 最新版本: 0.7.0
- 最新版归档: https://rubygems.org/downloads/ferrox-0.7.0.gem
- 版本锁定: `gem "ferrox", "~> 0.7.0"`
- 中央仓库: https://rubygems.org/
