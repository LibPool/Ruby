# job_freshness

**Tag**: library

## 简介

JobFreshness captures keyed HMAC fingerprints of selected record attributes when an ActiveJob is enqueued and compares them with the persisted state right before the job runs. Stale jobs (e.g. a confirmation email for an order that was cancelled in the meantime) are skipped in enforce mode or reported in monitor mode.

## 官网

- 主页: https://github.com/Aminakhan7/job_freshness
- 更新日志: https://github.com/Aminakhan7/job_freshness/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/Aminakhan7/job_freshness/issues
- RubyGems: https://rubygems.org/gems/job_freshness

## 历史版本号

- 0.1.0 (2026-12-12)

## 获取地址

- RubyGems: https://rubygems.org/gems/job_freshness
- gem 安装: `gem install job_freshness`
- Bundler: `gem "job_freshness"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/job_freshness-0.1.0.gem
- 版本锁定: `gem "job_freshness", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
