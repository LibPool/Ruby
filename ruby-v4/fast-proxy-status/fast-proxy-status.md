# fast-proxy-status

**Tag**: web, networking, data

## 简介

The diagnostics gem of the family, three frozen value-object
classes over fast-sfv. Fast::ProxyStatus implements RFC 9209
Proxy-Status — the HTTP response field as a List of parameterized
members, one per intermediary that handled the response, the first
closest to the origin server, with the five section 2.1 parameters
as typed readers, the diagnostic leniency of RFC 9651 2.2 (a
malformed field is treated as absent; unknown and wrong-typed
parameters are preserved in the data and ignored semantically), the
append-yourself operation, the section 2 trailer-promotion
algorithm and the 32-entry section 2.3 proxy error type registry as
frozen data with unknown passthrough. Fast::CacheStatus implements
RFC 9211 Cache-Status — the same List shape, one member per cache
that handled the request, with the eight section 2.1-2.8 parameters
as typed readers, the hit/fwd exclusivity surface, the section 2.2
fwd value set validated on emit only, and the append-yourself
operation. Fast::TargetedCacheControl implements RFC 9213 Targeted
HTTP Cache Control — the CDN-Cache-Control Dictionary of cache
directives with the section 2.1 type-inference rules enforced on
emit, the known-directive table as data, and a violating directive
preserved-but-flagged on parse. The two List fields share one
engine, Fast::ProxyStatus::ListField. One runtime dependency,
fast-sfv.

## 官网

- 主页: https://github.com/jetpks/fast-http-fields
- 文档: https://github.com/jetpks/fast-http-fields/tree/main/gems/proxy_status/docs
- 更新日志: https://github.com/jetpks/fast-http-fields/blob/main/gems/proxy_status/CHANGELOG.md
- RubyGems: https://rubygems.org/gems/fast-proxy-status

## 历史版本号

- 0.1.2 (2026-11-27)
- 0.1.1 (2026-11-27)
- 0.1.0 (2026-11-26)

## 获取地址

- RubyGems: https://rubygems.org/gems/fast-proxy-status
- gem 安装: `gem install fast-proxy-status`
- Bundler: `gem "fast-proxy-status"`
- 最新版本: 0.1.2
- 最新版归档: https://rubygems.org/downloads/fast-proxy-status-0.1.2.gem
- 版本锁定: `gem "fast-proxy-status", "~> 0.1.2"`
- 中央仓库: https://rubygems.org/
