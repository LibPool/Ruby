# activerecord-migrate-fix

**Tag**: web, database, data

## 简介

Rails/ActiveRecord 8.0 changed the behavior of the db:migrate task so that on an empty database it no longer
    runs all migrations, but instead loads the schema from db/schema.rb. This gem
    patches ActiveRecord::Tasks::DatabaseTasks to make it skip loading the schema and run all migrations instead
    like in previous versions of Rails.

## 官网

- 源码仓库: https://tangled.org/mackuba.eu/activerecord-migrate-fix
- 更新日志: https://tangled.org/mackuba.eu/activerecord-migrate-fix/blob/master/CHANGELOG.md
- 问题追踪: https://tangled.org/mackuba.eu/activerecord-migrate-fix/issues
- RubyGems: https://rubygems.org/gems/activerecord-migrate-fix

## 历史版本号

- 0.1.0 (2026-11-19)

## 获取地址

- RubyGems: https://rubygems.org/gems/activerecord-migrate-fix
- gem 安装: `gem install activerecord-migrate-fix`
- Bundler: `gem "activerecord-migrate-fix"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/activerecord-migrate-fix-0.1.0.gem
- 版本锁定: `gem "activerecord-migrate-fix", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
