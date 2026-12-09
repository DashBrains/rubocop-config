# Project rules

## Layout and gem contract

- `dashbrains-rubocop-config` is a Ruby gem shipping the shared RuboCop configuration in `rubocop.yml`.
- Keep `.rubocop.yml` inheriting from `./rubocop.yml` so this repository lints itself with the shipped rules.
- Every config entry in `rubocop.yml` must resolve from the gem's runtime dependency graph declared in `dashbrains-rubocop-config.gemspec`.
- Keep Ruby files formatted with `# frozen_string_literal: true` and single-quoted strings as configured in `rubocop.yml`.
- Keep `sig/config.rbs` aligned with `lib/version.rb` if the version module signature changes.

## Toolchain and commands

- Development uses Ruby `4.0.1`, pinned in both `.ruby-version` and `.tool-versions`. Keep those two files in sync.
- `dashbrains-rubocop-config.gemspec` declares `required_ruby_version = '>= 3.0.0'` (the development `Gemfile.lock` resolves `activesupport` 8.1.2, which requires Ruby >= 3.2.0). Keep the declared floor and ensure dependency changes keep consumer resolution working on Ruby 3.0+.
- Install dependencies with `bundle install`.
- Use `bundle exec rubocop <path>` for changed Ruby files, `bundle exec rubocop` to validate `rubocop.yml` changes, and `bundle exec bundler-audit --update` after dependency changes.
- CI in `.github/workflows/lint_format.yml` is configured to run `bundle exec rubocop -f github` and `bundle exec bundler-audit --update` on pull requests and merge groups.

## Releases

- `.github/workflows/release.yml` runs `lint_format.yml` on pushes to `main`, then runs `release-please-action` (`release-type: ruby`) to open a release PR with the version and `CHANGELOG.md` update. After that PR merges, the `publish gem` step builds and pushes the gem to `https://rubygems.org` only when `release_created` is true.
- Do not hand-edit `lib/version.rb` or `CHANGELOG.md` to cut a release unless explicitly asked.
