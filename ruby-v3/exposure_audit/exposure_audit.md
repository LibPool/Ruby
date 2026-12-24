# exposure_audit

**Tag**: web, database, serialization, networking, template, devops, filesystem, data

## 简介

Finds every open vulnerability a Rails app is exposed to and says whether the app really uses the
vulnerable part (in its Ruby, JavaScript or Python code) or only has it installed. Reads every lockfile in
the project (Gemfile.lock, package-lock.json, yarn.lock, pnpm-lock.yaml, bun.lock, requirements*.txt,
poetry.lock, Pipfile.lock, uv.lock) and what Rails asset pipelines load without one (import maps, CDN tags, asset gems, JavaScript
libraries copied into the project or compiled into bundles), plus the GitHub Actions in its workflows (by
version tag, or by commit with the version in a comment), the pinned Ruby, Node.js and Python versions, the
Rails and Django versions' end of life, and the database, cache, web server and base OS images in Dockerfiles
and compose files.
Checks them against OSV.dev, NVD, Ruby's and Node.js's own advisories and endoflife.date, runs bundler-audit, npm audit and Brakeman, and marks
what attackers already exploit (CISA KEV, EPSS) and malicious packages. Before a gem update is installed,
compares the new version with the one before and flags risky changes: a native extension or RubyGems plugin
appearing, decode-and-eval code, access to credential or AI-agent config files, new network or shell calls, or
no tag or signature when the versions before had one, as when a maintainer's rubygems.org key is stolen.
A gem new to the project is flagged when its name is not on rubygems.org (made up by an AI assistant, or
mistyped), is almost a well-known gem's, or has hardly any downloads.
Writes a report that says what to fix first, with the command for each fix and what holds a package back, and
which scans ran (HTML, Markdown, JSON, SARIF). In CI, as a GitHub Action, Docker image or command, it can fail
only on what a pull request adds, and says so in one comment on it; `exposure_audit init --ci` writes the GitHub
or GitLab file. Also writes a README badge, a
CycloneDX SBOM with checksums and the dependency graph, and a VEX with evidence.
Rails 2.3 to 8.1, Ruby 2.3 to 4.0, macOS, Linux and Windows; your code never leaves the machine.

## 官网

- 主页: https://github.com/vikashagarwal/exposure_audit
- 文档: https://github.com/vikashagarwal/exposure_audit#readme
- 更新日志: https://github.com/vikashagarwal/exposure_audit/blob/main/CHANGELOG.md
- 问题追踪: https://github.com/vikashagarwal/exposure_audit/issues
- RubyGems: https://rubygems.org/gems/exposure_audit

## 历史版本号

- 0.8.0 (2026-12-23)
- 0.7.0 (2026-12-23)
- 0.6.0 (2026-12-22)
- 0.5.0 (2026-12-22)
- 0.4.0 (2026-12-21)
- 0.3.1 (2026-12-20)
- 0.3.0 (2026-12-20)
- 0.2.0 (2026-12-20)
- 0.1.1 (2026-12-20)
- 0.1.0 (2026-12-20)

## 获取地址

- RubyGems: https://rubygems.org/gems/exposure_audit
- gem 安装: `gem install exposure_audit`
- Bundler: `gem "exposure_audit"`
- 最新版本: 0.8.0
- 最新版归档: https://rubygems.org/downloads/exposure_audit-0.8.0.gem
- 版本锁定: `gem "exposure_audit", "~> 0.8.0"`
- 中央仓库: https://rubygems.org/
