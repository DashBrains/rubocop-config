# Project rules

## Layout and gem contract

- `dashbrains-rubocop-config` is a Ruby gem shipping the shared RuboCop configuration in `rubocop.yml`.
- Keep `.rubocop.yml` inheriting from `./rubocop.yml` so this repository lints itself with the shipped rules.
- Keep RuboCop plugin entries in `rubocop.yml` aligned with runtime dependencies in `dashbrains-rubocop-config.gemspec` and `Gemfile`.
- Keep Ruby files formatted with `# frozen_string_literal: true` and single-quoted strings as configured in `rubocop.yml`.
- Keep `sig/config.rbs` aligned with `lib/version.rb` if the version module signature changes.

## Toolchain and commands

- Development uses Ruby `4.0.1`, pinned in both `.ruby-version` and `.tool-versions`. Keep those two files in sync.
- `dashbrains-rubocop-config.gemspec` declares `required_ruby_version = '>= 3.0.0'`. Do not break compatibility with Ruby 3.0+ consumers unless requested.
- Install dependencies with `bundle install`.
- Run targeted checks locally, and let CI run the full suite. Use `bundle exec rubocop <path>` for changed Ruby files, `bundle exec rubocop` to validate `rubocop.yml` changes, and `bundle exec bundler-audit --update` after dependency changes.
- CI in `.github/workflows/lint_format.yml` runs `bundle exec rubocop -f github` and `bundle exec bundler-audit --update` on pull requests and merge groups.

## Releases

- `.github/workflows/release.yml` runs `lint_format.yml` on pushes to `main`, then runs `release-please-action` (`release-type: ruby`) to manage version bumps, `CHANGELOG.md`, tags, and publishing (`gem build *.gemspec` and `gem push *.gem` to `https://rubygems.org`).
- Do not hand-edit `lib/version.rb` or `CHANGELOG.md` to cut a release unless explicitly asked. Use Conventional Commit subjects so release-please computes the next version.
