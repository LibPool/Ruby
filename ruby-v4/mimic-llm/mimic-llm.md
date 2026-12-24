# mimic-llm

**Tag**: web, cli, tooling

## 简介

Two CLIs over a local llama.cpp stack. `llm` sets up and runs the inference server: it picks a GGUF, sizes the context against the card's real VRAM -- sliding-window, recurrent and MTP draft caches included -- builds llama.cpp, ik_llama.cpp or PrismML's llama.cpp fork when no binary exists, and pushes the active model into whatever agent configs already exist. `mimic` launches Claude Code or Codex against that server through their own documented provider settings, each in an isolated config dir, so a local model answers instead of a hosted one. Linux only, and it downloads no models.

## 官网

- 主页: https://github.com/raykin/mimic-llm
- 更新日志: https://github.com/raykin/mimic-llm/commits/main
- 问题追踪: https://github.com/raykin/mimic-llm/issues
- RubyGems: https://rubygems.org/gems/mimic-llm

## 历史版本号

- 0.1.0 (2026-11-16)

## 获取地址

- RubyGems: https://rubygems.org/gems/mimic-llm
- gem 安装: `gem install mimic-llm`
- Bundler: `gem "mimic-llm"`
- 最新版本: 0.1.0
- 最新版归档: https://rubygems.org/downloads/mimic-llm-0.1.0.gem
- 版本锁定: `gem "mimic-llm", "~> 0.1.0"`
- 中央仓库: https://rubygems.org/
