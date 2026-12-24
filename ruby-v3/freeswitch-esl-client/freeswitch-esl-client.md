# freeswitch-esl-client

**Tag**: web, cli, serialization, networking, tooling

## 简介

EventMachine-based client for the FreeSWITCH Event Socket Layer (mod_event_socket).
Supports inbound mode (connect to port 8021, subscribe to events, run api/bgapi,
auto-reconnect) and outbound mode (an embedded TCP server that FreeSWITCH dials into
with the socket application, so call control lives in Ruby instead of dialplan XML).
Includes a binary-safe ESL frame parser, an originate helper covering FreeSWITCH
variable scopes and positional arguments, and per-channel outbound sessions.

## 官网

- 主页: https://github.com/miclast/freeswitch-esl-client
- 文档: https://www.rubydoc.info/gems/freeswitch-esl-client
- 更新日志: https://github.com/miclast/freeswitch-esl-client/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/miclast/freeswitch-esl-client/issues
- RubyGems: https://rubygems.org/gems/freeswitch-esl-client

## 历史版本号

- 0.1.0 (2026-10-29)

## 获取地址

- RubyGems: https://rubygems.org/gems/freeswitch-esl-client
- gem 安装: `gem install freeswitch-esl-client`
- Bundler: `gem "freeswitch-esl-client"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/freeswitch-esl-client-0.1.0.gem
- 版本锁定: `gem "freeswitch-esl-client", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
