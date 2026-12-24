# authproto

**Tag**: web, cli, database, testing, security, serialization, filesystem, data

## 简介

A Ruby gem implementing an OAuth 2.1 client specifically targeted for use in AT Protocol context. Supports both
    public and confidential clients, handles DPoP, nonce management, client and server metadata JSON, PAR, PKCE,
    client assertions for confidential clients, storage of session state, and at rest encryption of stored tokens.
    Includes SQLite, Redis and in-memory storage backends, and an adapter for using the Minisky gem with OAuth
    login support.

    This gem deliberately does not support any features, profiles and configurations of OAuth that are not currently
    used in ATProto, and does not support turning off any additional requirements and restrictions that ATProto
    introduces on top of standard OAuth specifications.

## 官网

- 源码仓库: https://tangled.org/mackuba.eu/authproto
- 更新日志: https://tangled.org/mackuba.eu/authproto/blob/master/CHANGELOG.md
- 问题追踪: https://tangled.org/mackuba.eu/authproto/issues
- RubyGems: https://rubygems.org/gems/authproto

## 历史版本号

- 0.3.0.beta6 (2026-11-24)
- 0.3.0.beta5 (2026-11-10)
- 0.3.0.beta4 (2026-11-03)
- 0.3.0.beta3 (2026-11-02)
- 0.3.0.beta2 (2026-10-31)
- 0.3.0.beta1 (2026-10-29)

## 获取地址

- RubyGems: https://rubygems.org/gems/authproto
- gem 安装: `gem install authproto`
- Bundler: `gem "authproto"`
- 最新版本: 0.3.0.beta6
- 最新版归档: https://rubygems.org/downloads/authproto-0.3.0.beta6.gem
- 版本锁定: `gem "authproto", "~> 0.3.0.beta6"`
- 中央仓库: https://rubygems.org/
