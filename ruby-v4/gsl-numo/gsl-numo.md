# gsl-numo

**Tag**: web, testing

## 简介

gsl-numo wraps the double precision API of GNU Scientific Library 2.9 for Ruby 4.0 as a native C extension (no FFI): 3688 of GSL's 5528 public functions, generated from the GSL headers by the included tools/gen, with Ruby idioms (Vector, Matrix, decompositions, solvers with blocks, integer types, sparse matrices, random numbers, special functions), GSL errors as exceptions, a per-request memory limit and Ractor support. Complex values have double parts; single precision and long double are not provided. It links OpenBLAS by default.

## 官网

- 文档: https://www.rubydoc.info/gems/gsl-numo/1.0.1
- RubyGems: https://rubygems.org/gems/gsl-numo

## 历史版本号

- 1.0.1 (2026-12-16)
- 1.0.0 (2026-12-15)

## 获取地址

- RubyGems: https://rubygems.org/gems/gsl-numo
- gem 安装: `gem install gsl-numo`
- Bundler: `gem "gsl-numo"`
- 最新版本: 1.0.1
- 最新版归档: https://rubygems.org/downloads/gsl-numo-1.0.1.gem
- 版本锁定: `gem "gsl-numo", "~> 1.0.1"`
- 中央仓库: https://rubygems.org/
