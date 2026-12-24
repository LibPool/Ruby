# ruby-figma-bridge

**Tag**: web, cli, tooling

## 简介

A Ruby CLI that bridges Figma MCP with local workflows.
Reads designs over two channels: MCP (remote/desktop) and REST (PAT, zero MCP quota).
Generates design briefs, verifies pixel fidelity, and attributes every diff region to text:
offset with exact dx/dy, color with hex pairs, missing or extra elements.
Sessions track progress per frame, so weaker models can run the full design-to-code loop.
Includes layer lint, a recipe compiler for write-back edits, and skill export.
All writes require explicit confirmation.

## 官网

- 主页: https://github.com/ixepet/ruby-figma-bridge
- 文档: https://github.com/ixepet/ruby-figma-bridge/blob/main/README.md
- 更新日志: https://github.com/ixepet/ruby-figma-bridge/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/ixepet/ruby-figma-bridge/issues
- RubyGems: https://rubygems.org/gems/ruby-figma-bridge

## 历史版本号

- 0.16.5 (2026-12-22)
- 0.16.4 (2026-12-21)
- 0.16.3 (2026-12-21)
- 0.16.2 (2026-12-21)
- 0.16.1 (2026-12-21)
- 0.16.0 (2026-12-21)
- 0.15.1 (2026-12-21)
- 0.15.0 (2026-12-21)
- 0.14.0 (2026-12-21)
- 0.13.0 (2026-12-21)
- 0.12.7 (2026-12-21)
- 0.12.6 (2026-12-21)
- 0.12.4 (2026-12-21)
- 0.12.2 (2026-12-21)
- 0.12.1 (2026-12-21)

## 获取地址

- RubyGems: https://rubygems.org/gems/ruby-figma-bridge
- gem 安装: `gem install ruby-figma-bridge`
- Bundler: `gem "ruby-figma-bridge"`
- 最新版本: 0.16.5
- 最新版归档: https://rubygems.org/downloads/ruby-figma-bridge-0.16.5.gem
- 版本锁定: `gem "ruby-figma-bridge", "~> 0.16.5"`
- 中央仓库: https://rubygems.org/
