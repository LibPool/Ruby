# solana-ruby-watchtower

**Tag**: web

## 简介

Watches a Solana validator from the cluster's side, the way agave-watchtower
does, and adds the checks an active/standby pair needs: each node present in
gossip, the staked identity on a known host, and the staked identity
advertised by two nodes at once. It can also watch the identity and vote
account balances, and the versions the Solana Foundation Delegation Program
requires. Alerts go to Telegram or a webhook (Slack or Discord) once, again
while a problem lasts, and when it clears.

## 官网

- 主页: https://github.com/idhra/solana-ruby-watchtower
- 源码仓库: https://github.com/idhra/solana-ruby-watchtower/tree/main
- 更新日志: https://github.com/idhra/solana-ruby-watchtower/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/idhra/solana-ruby-watchtower/issues
- RubyGems: https://rubygems.org/gems/solana-ruby-watchtower

## 历史版本号

- 0.2.0 (2026-12-18)
- 0.1.1 (2026-11-27)
- 0.1.0 (2026-11-18)

## 获取地址

- RubyGems: https://rubygems.org/gems/solana-ruby-watchtower
- gem 安装: `gem install solana-ruby-watchtower`
- Bundler: `gem "solana-ruby-watchtower"`
- 最新版本: 0.2.0
- 最新版归档: https://rubygems.org/downloads/solana-ruby-watchtower-0.2.0.gem
- 版本锁定: `gem "solana-ruby-watchtower", "~> 0.2.0"`
- 中央仓库: https://rubygems.org/
