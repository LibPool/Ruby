# eikogram-svg-conform

**Tag**: cli, security, serialization, template, tooling, filesystem

## 简介

Eikogram::SvgConform validates SVG documents against configurable profiles and
remediates profile violations where a fix is possible. Profiles are
consumer policy: requirements, remediations and configuration are
declared in YAML, so a consumer can author its own profile instead of
editing code. Validation streams through a SAX parser, so memory use
does not scale with document size; remediation runs on a DOM. Ships a
Thor CLI (eikogram-svg-conform check / profiles / svgcheck) and a reference
manifest of IDs and references for consumer-level checks. Diagnostic
rendering rides the lens_core gem.

## 官网

- 主页: https://github.com/eikogram/eikogram-svg-conform
- 更新日志: https://github.com/eikogram/eikogram-svg-conform/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/eikogram/eikogram-svg-conform/issues
- RubyGems: https://rubygems.org/gems/eikogram-svg-conform

## 历史版本号

- 0.2.15 (2026-12-23)
- 0.2.14 (2026-12-21)

## 获取地址

- RubyGems: https://rubygems.org/gems/eikogram-svg-conform
- gem 安装: `gem install eikogram-svg-conform`
- Bundler: `gem "eikogram-svg-conform"`
- 最新版本: 0.2.15
- 最新版归档: https://rubygems.org/downloads/eikogram-svg-conform-0.2.15.gem
- 版本锁定: `gem "eikogram-svg-conform", "~> 0.2.15"`
- 中央仓库: https://rubygems.org/
