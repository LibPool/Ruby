# yuno-watch

**Tag**: web, template, filesystem, data

## 简介

yuno-watch runs on its own each day on a Linux server with systemd and Nginx. It keeps a dated archive of the Nginx logs, compresses it, and deletes old logs so that visitors' IP addresses are not kept longer than needed. It sums up the traffic over time without any personal data, and writes HTML reports of visitors, bots and errors. Everything comes from the server's own logs, so the website needs no tracking script. Mail is off by default. Once turned on in its settings, it sends the summaries and reports through the server's own mail program (sendmail). Install it for the whole system, so systemd can run it: sudo gem install yuno-watch

## 官网

- 主页: https://gitlab.com/alsen-ca/yuno-watch
- 更新日志: https://gitlab.com/alsen-ca/yuno-watch/-/blob/main/CHANGELOG.md
- 问题追踪: https://gitlab.com/alsen-ca/yuno-watch/-/issues
- RubyGems: https://rubygems.org/gems/yuno-watch

## 历史版本号

- 0.1.5 (2026-12-23)
- 0.1.4 (2026-12-16)
- 0.1.3 (2026-12-11)
- 0.1.2 (2026-12-10)
- 0.1.1 (2026-12-09)
- 0.1.0 (2026-12-08)

## 获取地址

- RubyGems: https://rubygems.org/gems/yuno-watch
- gem 安装: `gem install yuno-watch`
- Bundler: `gem "yuno-watch"`
- 最新版本: 0.1.5
- 最新版归档: https://rubygems.org/downloads/yuno-watch-0.1.5.gem
- 版本锁定: `gem "yuno-watch", "~> 0.1.5"`
- 中央仓库: https://rubygems.org/
