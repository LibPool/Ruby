# csv_preview

**Tag**: web, networking, template, devops, filesystem, data

## 简介

csv_preview is a Ruby gem that renders CSV and TSV files as preview images (PNG, JPEG or WebP) and adds an Active Storage previewer to Rails. It turns the first rows of a file into a clean, readable table image: a thumbnail for a file list or a larger preview for a detail page. In Rails, CsvPreview::ActiveStoragePreviewer (an ActiveStorage::Previewer) makes CSV attachments work with blob.preview, blob.representation and previewable? the same way PDFs and videos do. It draws text with libvips (vips) and Pango, needs no LibreOffice, headless browser or ImageMagick, never starts another process or opens a network connection, and treats every file as untrusted input with bounded reads, memory and time.

## 官网

- 主页: https://github.com/garyhtou/csv_preview
- 源码仓库: https://github.com/garyhtou/csv_preview/tree/v0.1.0
- 文档: https://rubydoc.info/gems/csv_preview/0.1.0
- 更新日志: https://github.com/garyhtou/csv_preview/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/garyhtou/csv_preview/issues
- RubyGems: https://rubygems.org/gems/csv_preview

## 历史版本号

- 0.1.0 (2026-11-17)

## 获取地址

- RubyGems: https://rubygems.org/gems/csv_preview
- gem 安装: `gem install csv_preview`
- Bundler: `gem "csv_preview"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/csv_preview-0.1.0.gem
- 版本锁定: `gem "csv_preview", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
