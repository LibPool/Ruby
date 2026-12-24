# active_storage_clamav

**Tag**: web, filesystem

## 简介

Add background malware scanning to selected Active Storage attachments.
The Rails download guard blocks those files until ClamAV returns a clean
result. Active Job handles scanning, signature refreshes, and recovery of
missed jobs. Malware detections purge attachments, while scanner outages
leave files pending for retry. The host app runs ClamAV on its own workers.
Extracted from EthicsPortal's upload pipeline.

## 官网

- 主页: https://github.com/yshmarov/active_storage_clamav
- 源码仓库: https://github.com/yshmarov/active_storage_clamav/tree/main
- 文档: https://github.com/yshmarov/active_storage_clamav#readme
- 更新日志: https://github.com/yshmarov/active_storage_clamav/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/yshmarov/active_storage_clamav/issues
- RubyGems: https://rubygems.org/gems/active_storage_clamav

## 历史版本号

- 1.0.1 (2026-12-23)
- 1.0.0 (2026-12-13)
- 0.1.0 (2026-12-11)

## 获取地址

- RubyGems: https://rubygems.org/gems/active_storage_clamav
- gem 安装: `gem install active_storage_clamav`
- Bundler: `gem "active_storage_clamav"`
- 最新版本: 1.0.1
- 最新版归档: https://rubygems.org/downloads/active_storage_clamav-1.0.1.gem
- 版本锁定: `gem "active_storage_clamav", "~> 1.0.1"`
- 中央仓库: https://rubygems.org/
