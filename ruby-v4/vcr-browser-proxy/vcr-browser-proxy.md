# vcr-browser-proxy

**Tag**: web, testing, security

## 简介

A threaded MITM forward proxy for Capybara/Cuprite system tests. It re-issues
each browser request through Excon, so VCR and WebMock see browser traffic
(an OAuth login, a third-party widget, a presigned S3 fetch) the same way
they see server traffic. No EventMachine, one certificate for every host.

## 官网

- 主页: https://github.com/andrewfader/vcr-browser-proxy
- 更新日志: https://github.com/andrewfader/vcr-browser-proxy/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/andrewfader/vcr-browser-proxy/issues
- RubyGems: https://rubygems.org/gems/vcr-browser-proxy

## 历史版本号

- 0.1.0 (2026-10-29)

## 获取地址

- RubyGems: https://rubygems.org/gems/vcr-browser-proxy
- gem 安装: `gem install vcr-browser-proxy`
- Bundler: `gem "vcr-browser-proxy"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/vcr-browser-proxy-0.1.0.gem
- 版本锁定: `gem "vcr-browser-proxy", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
