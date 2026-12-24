# active_storage_metadata_stripper

**Tag**: security, filesystem, data

## 简介

Remove EXIF and GPS from photos, author information from PDFs, and selected
ID3 and QuickTime tags from audio and video. Opt in per Active Storage
attachment or process a local file before importing it. The gem rewrites
supported files on a copy, verifies selected metadata is gone, and updates
the blob's checksum and size. Uses libvips, ExifTool, and qpdf on the host.
Extracted from EthicsPortal's upload pipeline.

## 官网

- 主页: https://github.com/yshmarov/active_storage_metadata_stripper
- 源码仓库: https://github.com/yshmarov/active_storage_metadata_stripper/tree/main
- 文档: https://github.com/yshmarov/active_storage_metadata_stripper#readme
- 更新日志: https://github.com/yshmarov/active_storage_metadata_stripper/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/yshmarov/active_storage_metadata_stripper/issues
- RubyGems: https://rubygems.org/gems/active_storage_metadata_stripper

## 历史版本号

- 1.0.1 (2026-12-23)
- 1.0.0 (2026-12-13)
- 0.2.0 (2026-12-12)
- 0.1.0 (2026-12-11)

## 获取地址

- RubyGems: https://rubygems.org/gems/active_storage_metadata_stripper
- gem 安装: `gem install active_storage_metadata_stripper`
- Bundler: `gem "active_storage_metadata_stripper"`
- 最新版本: 1.0.1
- 最新版归档: https://rubygems.org/downloads/active_storage_metadata_stripper-1.0.1.gem
- 版本锁定: `gem "active_storage_metadata_stripper", "~> 1.0.1"`
- 中央仓库: https://rubygems.org/
