# respondo-grpc

**Tag**: cli, serialization, networking, template, data

## 简介

RespondoGrpc standardizes the responses your gRPC services send. Every rpc can
return one protobuf envelope (respondo.v1.Response: success, message, data,
errors, meta), built from the same expressive helpers as its siblings
(render_grpc_ok, render_grpc_not_found, render_grpc_unprocessable, ...).
Failures finish the call with the matching gRPC status code (NOT_FOUND,
INVALID_ARGUMENT, ...) and carry the envelope in the trailing metadata, so
clients get both a proper status and structured field errors. Protobuf messages
travel as typed payloads, hashes and ActiveRecord records as JSON-like data.
Standalone gem — it does not depend on respondo (JSON) or respondo-graphql.

## 官网

- 主页: https://github.com/spatelpatidar/respondo-grpc
- 更新日志: https://github.com/spatelpatidar/respondo-grpc/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/spatelpatidar/respondo-grpc/issues
- RubyGems: https://rubygems.org/gems/respondo-grpc

## 历史版本号

- 1.0.0 (2026-11-02)

## 获取地址

- RubyGems: https://rubygems.org/gems/respondo-grpc
- gem 安装: `gem install respondo-grpc`
- Bundler: `gem "respondo-grpc"`
- 最新版本: 1.0.0
- 最新版归档: https://rubygems.org/downloads/respondo-grpc-1.0.0.gem
- 版本锁定: `gem "respondo-grpc", "~> 1.0.0"`
- 中央仓库: https://rubygems.org/
