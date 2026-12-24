# gitlab-cbor

**Tag**: library

## 简介

GitLab's fork of the cbor gem. Decoding no longer reconstructs object-constructing tags (Regexp, URI) unless the caller opts in via reconstruct_from_tags:, so an untrusted CBOR.decode cannot reach Regexp.new. Based on Carsten Bormann's cbor, itself based on Sadayuki Furuhashi's MessagePack library.

## 官网

- 主页: https://gitlab.com/gitlab-org/ruby/gems/gitlab-cbor
- RubyGems: https://rubygems.org/gems/gitlab-cbor

## 历史版本号

- 1.0.0 (2026-11-09)

## 获取地址

- RubyGems: https://rubygems.org/gems/gitlab-cbor
- gem 安装: `gem install gitlab-cbor`
- Bundler: `gem "gitlab-cbor"`
- 最新版本: 1.0.0
- 最新版归档: https://rubygems.org/downloads/gitlab-cbor-1.0.0.gem
- 版本锁定: `gem "gitlab-cbor", "~> 1.0.0"`
- 中央仓库: https://rubygems.org/
