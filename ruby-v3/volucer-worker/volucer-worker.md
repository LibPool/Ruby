# volucer-worker

**Tag**: web, cli, testing

## 简介

The Ruby end of volucer's worker protocol. The specification is
`docs/worker-protocol.md` in sailantis/volucer; this gem implements it beside the PHP
and Python SDKs. Includes a Rack adapter, CALL/RETURN and JOB support, an `[rpc]` client
for applications that are not workers, and gRPC services dispatched from the service
descriptor `protoc` already generates. No runtime dependencies beyond the standard
library: `google-protobuf` is needed only by an application that serves gRPC calls.

## 官网

- 主页: https://github.com/sailantis/volucer-ruby-sdk
- 文档: https://github.com/sailantis/volucer/blob/main/docs/worker-protocol.md
- RubyGems: https://rubygems.org/gems/volucer-worker

## 历史版本号

- 0.4.0 (2026-12-09)
- 0.3.0 (2026-12-09)
- 0.2.0 (2026-11-16)
- 0.1.0 (2026-10-27)

## 获取地址

- RubyGems: https://rubygems.org/gems/volucer-worker
- gem 安装: `gem install volucer-worker`
- Bundler: `gem "volucer-worker"`
- 最新版本: 0.4.0
- 最新版归档: https://rubygems.org/downloads/volucer-worker-0.4.0.gem
- 版本锁定: `gem "volucer-worker", "~> 0.4.0"`
- 中央仓库: https://rubygems.org/
