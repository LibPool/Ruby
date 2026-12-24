# wasmo

**Tag**: web, testing, networking, devops

## 简介

wasmo runs a stateful AWS mock inside the test process. A Seahorse plugin replaces the HTTP send
handler of the AWS SDK for Ruby v3 and answers every request from a WebAssembly module run with
wasmtime-rb, so signing, retries, checksums, and response parsing stay in the SDK. Each mock owns
an isolated instance, with no Docker, ports, or sidecar process.

## 官网

- 主页: https://github.com/conao3/wasm-wasmo
- 源码仓库: https://github.com/conao3/wasm-wasmo/tree/main/ruby
- 文档: https://github.com/conao3/wasm-wasmo/tree/main/ruby#readme
- 更新日志: https://github.com/conao3/wasm-wasmo/releases
- 问题追踪: https://github.com/conao3/wasm-wasmo/issues
- RubyGems: https://rubygems.org/gems/wasmo

## 历史版本号

- 0.1.3 (2026-12-17)
- 0.1.2 (2026-11-28)
- 0.1.1 (2026-10-29)

## 获取地址

- RubyGems: https://rubygems.org/gems/wasmo
- gem 安装: `gem install wasmo`
- Bundler: `gem "wasmo"`
- 最新版本: 0.1.3
- 最新版归档: https://rubygems.org/downloads/wasmo-0.1.3.gem
- 版本锁定: `gem "wasmo", "~> 0.1.3"`
- 中央仓库: https://rubygems.org/
