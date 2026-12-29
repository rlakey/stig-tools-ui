# Changelog

What changed in each release of `stig-ui`, newest first. Versions follow [Semantic Versioning](https://semver.org).

## [1.0.1] - 2026-12-29

### Fixed

- A first install saved Docker's firewall rules in `/etc/systemd/scripts/ip4save`. The installer now adds only the rule for the
  app, and corrects a file that 1.0.0 wrote.
- `allowedips` on the PowerCLI tab also accepts ranges separated by commas, and a list as in the vendor's file.

### Changed

- The app uses a FIPS 140-3 validated module, the Go Cryptographic Module v1.26.0, and doesn't start without it.
- For CNSA 2.0, connections use ML-KEM-1024 if the browser offers it.
- The app can't connect anymore to systems that offer only TLS 1.2 without Extended Master Secret, X25519, CBC ciphers with SHA-1, or SSH with
  `curve25519-sha256`, Diffie-Hellman groups or SHA-1 signatures. Browsers and proxies that use TLS 1.2 also need Extended Master Secret.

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

[1.0.1]: https://github.com/rlakey/stig-tools-ui/releases/tag/v1.0.1
[1.0.0]: https://github.com/rlakey/stig-tools-ui/releases/tag/v1.0.0
