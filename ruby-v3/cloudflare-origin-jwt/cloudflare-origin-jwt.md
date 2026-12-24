# cloudflare-origin-jwt

**Tag**: web, security, devops, data

## 简介

Rack middleware that verifies a short-lived EdDSA JWT minted by a Cloudflare
Worker in front of your app. Requests without a valid token get a 404 and
never reach the application. Claims can carry data the origin needs, such as
feature flags. No Rails or ActiveSupport dependency at runtime.

## 官网

- 主页: https://github.com/aileron-inc/cloudflare-origin-jwt
- RubyGems: https://rubygems.org/gems/cloudflare-origin-jwt

## 历史版本号

- 0.1.0 (2026-11-20)

## 获取地址

- RubyGems: https://rubygems.org/gems/cloudflare-origin-jwt
- gem 安装: `gem install cloudflare-origin-jwt`
- Bundler: `gem "cloudflare-origin-jwt"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/cloudflare-origin-jwt-0.1.0.gem
- 版本锁定: `gem "cloudflare-origin-jwt", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
