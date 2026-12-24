# upload_inspector

**Tag**: web, cli, testing, networking, template, tooling, devops, filesystem, data

## 简介

Fail-closed structural inspection and content disarm and reconstruction (CDR) for untrusted uploads. UploadInspector.sanitize writes a clean copy keeping only parts known to be safe (strips EXIF/GPS, XMP, comments, unknown chunks/boxes from PNG, JPEG, GIF, WebP, HEIC, AVIF, MP4, QuickTime; rebuilds SVG from an allowlist; neutralizes CSV formulas; optional ruby-vips re-encode). Structural checks reject macros, PDF JavaScript/actions, OLE objects, remote templates, DDE, zip bombs, image polyglots, and dangerous filenames (hidden extensions, bidi tricks). Malware scanning (0.10): pluggable scanner adapters including ClamAV (clamd INSTREAM via pure-Ruby socket), custom command binaries, and AWS GuardDuty Malware Protection for S3 tags. Integrations & CLI (0.11): upload_inspector CLI (check, scan directory, sanitize), signed Active Storage analyzer, Shrine plugin, CarrierWave mixin, and Rack middleware. Works with Rails uploads, S3 presigned URLs, and plain IO in a resource-limited child process. Pure Ruby (libvips only for optional re-encode). Usage and options: https://akarui2004.github.io/upload_inspector

## 官网

- 主页: https://akarui2004.github.io/upload_inspector
- 源码仓库: https://github.com/akarui2004/upload_inspector
- 更新日志: https://github.com/akarui2004/upload_inspector/blob/main/CHANGELOG.md
- RubyGems: https://rubygems.org/gems/upload_inspector

## 历史版本号

- 0.11.1 (2026-11-27)
- 0.11.0 (2026-11-27)
- 0.9.1 (2026-11-25)
- 0.9.0 (2026-11-25)
- 0.8.1 (2026-11-23)
- 0.8.0 (2026-11-23)
- 0.7.2 (2026-11-20)
- 0.7.1 (2026-11-20)
- 0.7.0 (2026-11-20)
- 0.6.0 (2026-11-13)
- 0.5.0 (2026-11-13)
- 0.4.0 (2026-11-13)
- 0.3.0 (2026-11-12)
- 0.2.0 (2026-11-12)
- 0.1.0 (2026-11-12)

## 获取地址

- RubyGems: https://rubygems.org/gems/upload_inspector
- gem 安装: `gem install upload_inspector`
- Bundler: `gem "upload_inspector"`
- 最新版本: 0.11.1
- 最新版归档: https://rubygems.org/downloads/upload_inspector-0.11.1.gem
- 版本锁定: `gem "upload_inspector", "~> 0.11.1"`
- 中央仓库: https://rubygems.org/
