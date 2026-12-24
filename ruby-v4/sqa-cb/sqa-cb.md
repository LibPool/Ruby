# sqa-cb

**Tag**: testing

## 简介

SQA::CB reads a stock's daily open/high/low/close history through the sqa
gem's market store, takes the day-over-day percentage changes the stock
made around the same time one year ago, and compounds them forward from
its latest bar. Each price array is projected on its own. Source windows
around the same date in each of several past years give several
forward-looking trends plus a low/median/high range for every day of the
period. An educational tool, not a prediction.

## 官网

- 主页: https://github.com/MadBomber/sqa-cb
- 更新日志: https://github.com/MadBomber/sqa-cb/blob/main/CHANGELOG.md
- RubyGems: https://rubygems.org/gems/sqa-cb

## 历史版本号

- 0.0.1 (2026-12-21)

## 获取地址

- RubyGems: https://rubygems.org/gems/sqa-cb
- gem 安装: `gem install sqa-cb`
- Bundler: `gem "sqa-cb"`
- 最新版本: 0.0.1
- 最新版归档: https://rubygems.org/downloads/sqa-cb-0.0.1.gem
- 版本锁定: `gem "sqa-cb", "~> 0.0.1"`
- 中央仓库: https://rubygems.org/
