# rhoella-cldr

**Tag**: serialization, filesystem, data

## 简介

rhoella-cldr — the OPTIONAL CLDR locale data for the rhoella Fluent engine: checksum-sealed JSON artifacts (plural rules, RBNF spellout/ordinal rule sets, calendar symbol tables for the gregorian and sixteen non-gregorian CLDR calendars, list patterns, per-locale number symbols) baked from unicode-org/cldr-json at the release pinned in data/manifest.json. Pure data — no code beyond the package PATH constant, no dependencies. Install it alongside rhoella when the locale functions (SPELLOUT, ORDINAL, LIST, plural categories, calendar symbols, number symbols) are needed; without it, rhoella's core Fluent resolution works and the locale functions raise the named install-hint error.

## 官网

- 主页: https://www.rhoella.org
- 源码仓库: https://github.com/rhoella/rhoella-cldr
- 更新日志: https://github.com/rhoella/rhoella-cldr/releases
- 问题追踪: https://github.com/rhoella/rhoella-cldr/issues
- RubyGems: https://rubygems.org/gems/rhoella-cldr

## 历史版本号

- 0.2.44 (2026-12-23)
- 0.2.43 (2026-12-19)
- 0.2.42 (2026-12-19)
- 0.2.41 (2026-12-19)
- 0.2.40 (2026-12-19)
- 0.2.39 (2026-12-19)
- 0.2.38 (2026-12-18)
- 0.2.37 (2026-12-18)
- 0.2.36 (2026-12-18)
- 0.2.35 (2026-12-18)
- 0.2.34 (2026-12-18)
- 0.2.33 (2026-12-18)
- 0.2.32 (2026-12-18)
- 0.2.31 (2026-12-18)
- 0.2.30 (2026-12-18)
- 0.2.29 (2026-12-17)
- 0.2.28 (2026-12-17)
- 0.2.27 (2026-12-17)
- 0.2.26 (2026-12-17)
- 0.2.25 (2026-12-17)
- 0.2.24 (2026-12-17)
- 0.2.23 (2026-12-17)
- 0.2.22 (2026-12-17)
- 0.2.21 (2026-12-16)
- 0.2.20 (2026-12-16)
- 0.2.19 (2026-12-16)
- 0.2.18 (2026-12-16)
- 0.2.17 (2026-12-16)
- 0.2.16 (2026-12-15)
- 0.2.15 (2026-12-15)
- 0.2.14 (2026-12-15)
- 0.2.13 (2026-12-15)
- 0.2.12 (2026-12-15)
- 0.2.11 (2026-12-13)
- 0.2.10 (2026-12-13)
- 0.2.9 (2026-12-13)
- 0.2.8 (2026-12-13)
- 0.2.7 (2026-12-09)
- 0.2.6 (2026-12-07)
- 0.2.5 (2026-12-07)
- 0.2.4 (2026-12-04)
- 0.2.3 (2026-12-04)
- 0.2.2 (2026-12-02)
- 0.2.1 (2026-12-01)
- 0.2.0 (2026-12-01)
- 0.1.1 (2026-11-30)
- 0.1.0 (2026-11-30)

## 获取地址

- RubyGems: https://rubygems.org/gems/rhoella-cldr
- gem 安装: `gem install rhoella-cldr`
- Bundler: `gem "rhoella-cldr"`
- 最新版本: 0.2.44
- 最新版归档: https://rubygems.org/downloads/rhoella-cldr-0.2.44.gem
- 版本锁定: `gem "rhoella-cldr", "~> 0.2.44"`
- 中央仓库: https://rubygems.org/
