# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-07-18

### Changed
- `page.html` template override now injects PWA manifest link, Apple touch
  icon, and iOS meta tags via the `{% block meta %}` extension point.
  This replaces the nginx `sub_filter` approach that required
  `proxy_set_header Accept-Encoding ""` (disabling gzip) and was external
  to the application.

### Fixed
- `litellm_limits.yaml` was not included in the wheel distribution. The
  `pyproject.toml` package-data section only declared `templates/*.html`,
  so `pip install` never installed the limits config file. This caused the
  hub's first-boot copy logic (`shutil.copy2` from the installed package)
  to fail with `FileNotFoundError` on fresh deployments with an empty PVC.
  The deployed file only existed because it was manually placed on the
  hub's persistent volume.

### Changed
- Bump version to 0.2.0.
- `[tool.setuptools.package-data]` now includes `*.yaml` alongside
  `templates/*.html`.
