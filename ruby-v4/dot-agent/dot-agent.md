# dot-agent

**Tag**: serialization, template, filesystem

## 简介

Every coding agent keeps its own copy of the same skills, plugins and
instructions, so the copies drift from one machine and one agent to the next.
dot-agent installs the agents and executables a personal profile (a private git
repository holding one YAML configuration) lists, copies the skills and plugins
it selects into ~/.agents, and links every agent's instructions file to one
~/.agents/AGENTS.md. It also ships pr-review-labels, a helper that sets
review-verdict labels on a GitHub pull request.

## 官网

- 主页: https://dota.gent
- 源码仓库: https://github.com/kigster/dot-agent
- 更新日志: https://github.com/kigster/dot-agent/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/kigster/dot-agent/issues
- RubyGems: https://rubygems.org/gems/dot-agent

## 历史版本号

- 1.1.1 (2026-12-23)

## 获取地址

- RubyGems: https://rubygems.org/gems/dot-agent
- gem 安装: `gem install dot-agent`
- Bundler: `gem "dot-agent"`
- 最新版本: 1.1.1
- 最新版归档: https://rubygems.org/downloads/dot-agent-1.1.1.gem
- 版本锁定: `gem "dot-agent", "~> 1.1.1"`
- 中央仓库: https://rubygems.org/
