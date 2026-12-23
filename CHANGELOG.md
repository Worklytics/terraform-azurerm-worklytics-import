# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - Unreleased

### Breaking Changes
- Removed `todos_as_local_files` and the module's `local_file` resource; use the `todo_markdown`
  output instead (see `examples/basic/` for writing it to disk).
- Removed `todos_as_outputs`; `todo_markdown` is always emitted.
- Dropped `hashicorp/local` from module provider requirements.

### Changed
- `owners` applies only to the Entra application registration, not the service principal.
  Application owners retain least-privilege control over federation settings; SP ownership
  is not required for Worklytics blob import.
- Document the module as published on the Terraform Registry. Remove the in-repo release helper;
  cutting tags is handled by shared tooling.

### Fixed
- Integration CI preserves the Entra app client ID through destroy and deletes the app when
  Terraform cannot remove the service principal (GitHub OIDC teardown without SP owners).
- README badges and data-flow table render inline on GitHub and the Terraform Registry.

## [0.1.0] - 2026-08-27

Terraform module to import data from Azure Blob Storage into Worklytics (customer premises →
Worklytics). Published as `Worklytics/worklytics-import/azurerm`.
