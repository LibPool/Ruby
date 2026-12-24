# rb_mujoco

**Tag**: web, testing, networking, template, tooling, devops

## 简介

All 672 functions of the MuJoCo 4.2.0 C API, with its structs, constants and callbacks, called through FFI under
their C names. The bindings add no features of their own.

Install it with "gem install rb_mujoco" and add the MuJoCo 4.2.0 libraries, which are not part of the gem.

Optional viewer for Ruby on Rails: "bin/rails generate rb_mujoco:install" adds the helper mujoco_viewer, which
runs a model in the browser with the official WebAssembly build of MuJoCo and draws it with Three.js.

Tutorials in English and Polish, from the first steps to expert level: https://inzlukaszfuszara.github.io/RbMuJoCo_AI/

Tested with Ruby 3.1, 3.2, 3.3, 3.4 and 4.0 on Linux (Ubuntu 24.04, x86_64 and ARM64), macOS 15 (ARM64), Windows
(x86_64) and Wine (x86_64). The Filament renderer is tested only on Linux. MuJoCo has no ready libraries for
32-bit systems, Macs with Intel processors and Windows on ARM64.

## 官网

- 主页: https://github.com/InzLukaszFuszara/RbMuJoCo_AI
- 源码仓库: https://github.com/InzLukaszFuszara/RbMuJoCo_AI/tree/main
- 文档: https://inzlukaszfuszara.github.io/RbMuJoCo_AI/
- 更新日志: https://github.com/InzLukaszFuszara/RbMuJoCo_AI/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/InzLukaszFuszara/RbMuJoCo_AI/issues
- RubyGems: https://rubygems.org/gems/rb_mujoco

## 历史版本号

- 1.1.0 (2026-12-23)
- 1.0.0 (2026-12-22)

## 获取地址

- RubyGems: https://rubygems.org/gems/rb_mujoco
- gem 安装: `gem install rb_mujoco`
- Bundler: `gem "rb_mujoco"`
- 最新版本: 1.1.0
- 最新版归档: https://rubygems.org/downloads/rb_mujoco-1.1.0.gem
- 版本锁定: `gem "rb_mujoco", "~> 1.1.0"`
- 中央仓库: https://rubygems.org/
