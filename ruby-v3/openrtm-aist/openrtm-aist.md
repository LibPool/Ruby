# openrtm-aist

**Tag**: web, data

## 简介

RT components (RTCs) written in Ruby, run by OpenRTM-aist (C++) through librtmc, its
ORB-independent C API (rustorb/openrtm-aist-c). The CORBA side of the components is the
C++ one, on whichever ORB OpenRTM-aist was built with (omniORB, rustorb, ...); Ruby gives
the component logic. Data and service port values are converted with rustorb's Ruby
mapping, and the code of IDL types is generated with rustorb-idl -bruby.

## 官网

- 主页: https://github.com/rustorb/openrtm-aist-ruby
- 更新日志: https://github.com/rustorb/openrtm-aist-ruby/releases
- RubyGems: https://rubygems.org/gems/openrtm-aist

## 历史版本号

- 0.1.0 (2026-12-11)

## 获取地址

- RubyGems: https://rubygems.org/gems/openrtm-aist
- gem 安装: `gem install openrtm-aist`
- Bundler: `gem "openrtm-aist"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/openrtm-aist-0.1.0.gem
- 版本锁定: `gem "openrtm-aist", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
