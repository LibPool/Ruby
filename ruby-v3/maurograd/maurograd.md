# maurograd

**Tag**: library

## 简介

Maurograd is a tensor-based automatic differentiation framework for
Ruby, written to be read end to end. Tensors and the autograd engine are
plain Ruby; the math runs on a pluggable backend. The default CPU
backend uses Numo::NArray plus a C extension for convolution, pooling,
ReLU and BatchNorm (BLAS from Apple's Accelerate on macOS, OpenBLAS
elsewhere). Includes SGD with momentum, Adam, Dropout and BatchNorm.
An Apple Silicon GPU backend is available separately, in the
maurograd-mlx gem.

## 官网

- 主页: https://github.com/mtortonesi/maurograd
- 更新日志: https://github.com/mtortonesi/maurograd/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/mtortonesi/maurograd/issues
- RubyGems: https://rubygems.org/gems/maurograd

## 历史版本号

- 0.3.0 (2026-11-29)
- 0.2.0 (2026-11-28)
- 0.1.0 (2026-11-27)

## 获取地址

- RubyGems: https://rubygems.org/gems/maurograd
- gem 安装: `gem install maurograd`
- Bundler: `gem "maurograd"`
- 最新版本: 0.3.0
- 最新版归档: https://rubygems.org/downloads/maurograd-0.3.0.gem
- 版本锁定: `gem "maurograd", "~> 0.3.0"`
- 中央仓库: https://rubygems.org/
