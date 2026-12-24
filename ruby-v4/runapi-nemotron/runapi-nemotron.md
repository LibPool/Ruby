# runapi-nemotron

**Tag**: web

## 简介

Transcribe audio with Nemotron 3.5 through the asynchronous speech-to-text API.
Create a task with `model: "nemotron-3.5-transcribe"` and `source_audio_url`, then fetch its result by task ID.
Optional `timestamps` includes word timestamps and `target_language` selects the transcription language. Omit `target_language` when `timestamps` is true.
Completed results contain `text`, fractional-second `duration`, a transcript `url`, and `expires_at`.

## 官网

- 主页: https://runapi.ai/models/nemotron
- 源码仓库: https://github.com/runapi-ai/nemotron-sdk
- 文档: https://github.com/runapi-ai/nemotron-sdk/blob/main/ruby/README.md
- 更新日志: https://github.com/runapi-ai/nemotron-sdk/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/runapi-ai/nemotron-sdk/issues
- RubyGems: https://rubygems.org/gems/runapi-nemotron

## 历史版本号

- 0.1.1 (2026-12-01)

## 获取地址

- RubyGems: https://rubygems.org/gems/runapi-nemotron
- gem 安装: `gem install runapi-nemotron`
- Bundler: `gem "runapi-nemotron"`
- 最新版本: 0.1.1
- 最新版归档: https://rubygems.org/downloads/runapi-nemotron-0.1.1.gem
- 版本锁定: `gem "runapi-nemotron", "~> 0.1.1"`
- 中央仓库: https://rubygems.org/
