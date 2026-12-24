# adornment-model

**Tag**: testing, serialization, data

## 简介

Data transfer objects as plain Ruby classes: `Field` annotations above attribute readers,
`Validates` above custom validator methods. Each class's schema is compiled once into
specialized Ruby methods (validation, coercion, construction, serialization), so validating
input runs one generated method with inlined checks. validate never raises for any input
value; validate_json parses and validates JSON. Depends on adornment-core and json.

## 官网

- 主页: https://github.com/adornment-rb/adornment-model
- 更新日志: https://github.com/adornment-rb/adornment-model/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/adornment-rb/adornment-model/issues
- RubyGems: https://rubygems.org/gems/adornment-model

## 历史版本号

- 0.2.2 (2026-12-24)
- 0.2.1 (2026-12-23)
- 0.2.0 (2026-12-22)
- 0.1.0 (2026-12-21)

## 获取地址

- RubyGems: https://rubygems.org/gems/adornment-model
- gem 安装: `gem install adornment-model`
- Bundler: `gem "adornment-model"`
- 最新版本: 0.2.2
- 最新版归档: https://rubygems.org/downloads/adornment-model-0.2.2.gem
- 版本锁定: `gem "adornment-model", "~> 0.2.2"`
- 中央仓库: https://rubygems.org/
