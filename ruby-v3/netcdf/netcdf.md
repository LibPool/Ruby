# netcdf

**Tag**: template, data

## 简介

A literal translation of the NetCDF C library into Ruby: every function
under its own name, with libnetcdf's own documentation to read it by.
Bulk data is passed through Ruby's MemoryView protocol: an array
library's own memory is handed to libnetcdf, which reads or writes it
where it lies, and array I/O runs with the GVL released.

## 官网

- 主页: https://github.com/himotoyoshi/netcdf
- 文档: https://www.rubydoc.info/gems/netcdf/0.2.0
- RubyGems: https://rubygems.org/gems/netcdf

## 历史版本号

- 0.2.0 (2026-10-29)
- 0.1.0 (2026-10-26)

## 获取地址

- RubyGems: https://rubygems.org/gems/netcdf
- gem 安装: `gem install netcdf`
- Bundler: `gem "netcdf"`
- 最新版本: 0.2.0
- 最新版归档: https://rubygems.org/downloads/netcdf-0.2.0.gem
- 版本锁定: `gem "netcdf", "~> 0.2.0"`
- 中央仓库: https://rubygems.org/
