# fast-digest

**Tag**: data

## 简介

Fast::Digest implements RFC 9530 Digest Fields — the four integrity
fields as frozen value objects over fast-sfv: ContentDigest and
ReprDigest (algorithm key => digest Byte Sequence) with the
fail-closed recipient semantics of RFC 9651 2.2, and
WantContentDigest and WantReprDigest (algorithm key => Integer
0..10 preference). The hash-algorithm registry of RFC 9530 7.2
Table 2 as frozen data with unknown-key passthrough, and digest
computing over the stdlib digest library for sha-256, sha-512, md5
and sha. One runtime dependency, fast-sfv.

## 官网

- 主页: https://github.com/jetpks/fast-http-fields
- 文档: https://github.com/jetpks/fast-http-fields/tree/main/gems/digest/docs
- 更新日志: https://github.com/jetpks/fast-http-fields/blob/main/gems/digest/CHANGELOG.md
- RubyGems: https://rubygems.org/gems/fast-digest

## 历史版本号

- 0.1.2 (2026-11-27)
- 0.1.1 (2026-11-27)
- 0.1.0 (2026-11-26)

## 获取地址

- RubyGems: https://rubygems.org/gems/fast-digest
- gem 安装: `gem install fast-digest`
- Bundler: `gem "fast-digest"`
- 最新版本: 0.1.2
- 最新版归档: https://rubygems.org/downloads/fast-digest-0.1.2.gem
- 版本锁定: `gem "fast-digest", "~> 0.1.2"`
- 中央仓库: https://rubygems.org/
