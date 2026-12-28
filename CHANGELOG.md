# Changelog

What changed in each release of `stig-ui`, newest first. Versions follow [Semantic Versioning](https://semver.org).

## [1.0.0] - 2026-12-28

The first release.

### Added

- Audits of vCenter, ESX hosts, virtual machines, SDDC Manager, NSX, VCF Operations, VCF Automation and other components of VCF 9.x.
- Results as checklists for STIG Viewer 2 (CKL) and 3 (CKLB), and as HDF JSON for Heimdall.
- Inputs, waivers and attestations for each environment, for all targets or selected ones.
- Compliance of each environment and target, with the history of every run.
- Remediation with VMware's Ansible playbooks and PowerCLI scripts, for all rules or selected ones.
- Sign-in with VCF SSO or local accounts, four roles, and an audit log that shows if it was changed.
- Backup and restore of all data with `install.sh`.

[1.0.0]: https://github.com/rlakey/stig-tools-ui/releases/tag/v1.0.0
