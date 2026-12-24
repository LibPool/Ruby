# active_storage_authorization

**Tag**: web, security, filesystem

## 简介

Rails serves any Active Storage file to anyone holding its URL. This gem
flips that: a file is served only when a record it is attached to says the
current user may see it (or that it is public). Private responses are never
cached, direct uploads require a signed-in user and are rate limited, and
files embedded in rich text inherit their owning record's access.

## 官网

- 主页: https://github.com/yshmarov/active_storage_authorization
- 更新日志: https://github.com/yshmarov/active_storage_authorization/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/yshmarov/active_storage_authorization/issues
- RubyGems: https://rubygems.org/gems/active_storage_authorization

## 历史版本号

- 1.0.2 (2026-12-23)
- 1.0.1 (2026-12-15)
- 1.0.0 (2026-12-13)
- 0.1.0 (2026-11-14)

## 获取地址

- RubyGems: https://rubygems.org/gems/active_storage_authorization
- gem 安装: `gem install active_storage_authorization`
- Bundler: `gem "active_storage_authorization"`
- 最新版本: 1.0.2
- 最新版归档: https://rubygems.org/downloads/active_storage_authorization-1.0.2.gem
- 版本锁定: `gem "active_storage_authorization", "~> 1.0.2"`
- 中央仓库: https://rubygems.org/
