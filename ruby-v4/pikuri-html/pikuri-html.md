# pikuri-html

**Tag**: web, serialization, template

## 简介

pikuri-html plugs HTML → Markdown rendering into pikuri-core's
+Pikuri::Extractor+ registry: +Pikuri::Extractors::HTML+ keeps a
page's or a mail's content (readability plus a <main> fallback,
and any schema.org JSON-LD) and drops its CSS, layout and chrome.
Text the markup hides is kept, labelled as hidden.

A gem of its own so an offline agent (the Thunderbird mail agent
reading an HTML attachment) renders HTML without loading
pikuri-web, the gem that reaches the internet. Requiring it
registers the extractor.

## 官网

- 主页: https://github.com/mvysny/pikuri
- 源码仓库: https://github.com/mvysny/pikuri/tree/master
- 更新日志: https://github.com/mvysny/pikuri/blob/master/CHANGELOG.md
- 问题追踪: https://github.com/mvysny/pikuri/issues
- RubyGems: https://rubygems.org/gems/pikuri-html

## 历史版本号

- 0.2.0 (2026-11-21)

## 获取地址

- RubyGems: https://rubygems.org/gems/pikuri-html
- gem 安装: `gem install pikuri-html`
- Bundler: `gem "pikuri-html"`
- 最新版本: 0.2.0
- 最新版归档: https://rubygems.org/downloads/pikuri-html-0.2.0.gem
- 版本锁定: `gem "pikuri-html", "~> 0.2.0"`
- 中央仓库: https://rubygems.org/
