# fast-client-cert

**Tag**: cli, security

## 简介

Fast::ClientCert implements RFC 9440 — the two request fields a
TLS-terminating reverse proxy sends to convey the client
certificate of a mutually authenticated TLS connection, as frozen
value objects over fast-sfv: Cert (the Client-Cert field, a
singleton Byte Sequence Item carrying the end-entity certificate
with fail-closed recipient semantics — a malformed field answers
nil, the unauthenticated connection) and Chain (the
Client-Cert-Chain field, a List of Byte Sequences in TLS order
that MAY split across field instances), plus the four pure-Ruby
PEM conversion helpers — the RFC 9440 2.1 string surgery in both
directions, no OpenSSL, DER bytes opaque. One runtime dependency,
fast-sfv.

## 官网

- 主页: https://github.com/jetpks/fast-http-fields
- 文档: https://github.com/jetpks/fast-http-fields/tree/main/gems/client_cert/docs
- 更新日志: https://github.com/jetpks/fast-http-fields/blob/main/gems/client_cert/CHANGELOG.md
- RubyGems: https://rubygems.org/gems/fast-client-cert

## 历史版本号

- 0.1.2 (2026-11-27)
- 0.1.1 (2026-11-27)
- 0.1.0 (2026-11-26)

## 获取地址

- RubyGems: https://rubygems.org/gems/fast-client-cert
- gem 安装: `gem install fast-client-cert`
- Bundler: `gem "fast-client-cert"`
- 最新版本: 0.1.2
- 最新版归档: https://rubygems.org/downloads/fast-client-cert-0.1.2.gem
- 版本锁定: `gem "fast-client-cert", "~> 0.1.2"`
- 中央仓库: https://rubygems.org/
