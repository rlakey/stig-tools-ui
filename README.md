![STIG Tools Appliance UI: audit, remediate and track compliance of VCF 9.x](docs/images/social-card.png)

# stig-tools-ui

`stig-ui` is a web UI for VMware's STIG Tools Appliance. It audits VMware Cloud Foundation (VCF) 9.x systems against the STIG content on the
appliance, remediates them and tracks their compliance, without typing commands on the appliance.

It runs the tools and content that the appliance already has: CINC Auditor and the SAF CLI for audits and checklists, and VMware's Ansible
playbooks and PowerCLI scripts for remediation. It is one program with nothing else to install, and it works without internet access.

This repository has the releases. [Download the latest one](https://github.com/rlakey/stig-tools-ui/releases/latest).

![The dashboard: version of the appliance, audit tools, services, alerts and recent jobs](docs/images/dashboard.png)

## Features

- **Audit** vCenter, ESX hosts, virtual machines, SDDC Manager, NSX, VCF Operations, VCF Automation and other components over SSH, PowerCLI or
  the product's API. Follow the output live.
- **Download results** as checklists for STIG Viewer 2 (CKL) and 3 (CKLB), and as HDF JSON for Heimdall.
- **Keep inputs, waivers and attestations** for each environment, for all targets or selected ones.
- **Track compliance** of each environment and target, with the history of every run.
- **Remediate** with VMware's Ansible playbooks and PowerCLI scripts, for all rules, selected ones, or only those that failed.
- **Control access** with VCF SSO or local accounts, four roles, and an audit log that shows if it was changed.
- **Protect connections** with a FIPS 140-3 validated module.

![The Targets page: overall compliance of an environment, and each target with its latest results](docs/images/targets.png)

## Requirements

`stig-ui` runs only on the **VMware STIG Tools Appliance**. It isn't a standalone program: it uses the audit tools, the remediation tools and the
STIG content that come with the appliance. The appliance isn't part of this project. For more information on how to get the appliance please reach out to your account team.

## Install or update

Download these two files from the [latest release](https://github.com/rlakey/stig-tools-ui/releases/latest):

- `stig-ui-v<version>-linux-amd64.tar.gz`
- `SHA256SUMS`

Copy both to `/root/` on the appliance. Don't use `/tmp`, because programs can't run from there. Then run these commands as root, with the version
that you downloaded:

```bash
cd /root
version=1.0.1
sha256sum -c --ignore-missing SHA256SUMS
tar xzf stig-ui-v$version-linux-amd64.tar.gz
cd stig-ui-v$version
bash install.sh --dry-run   # shows what would change
bash install.sh
```

Continue only if `sha256sum` says `OK`. The first install asks you to choose a password for the administrator `admin`.

An update keeps accounts, settings and results. If the new version doesn't start, the previous one is restored.

## First steps

1. Open `https://<appliance>:8443` and sign in as `admin`.
2. Under **Environments**, add an environment, choose its VCF release, and add your targets.
3. Set your own inputs. Some defaults are only samples, such as the NTP and syslog servers.
4. On the **Targets** page, select **Run audit** for a target.
5. Under **Users**, add the people who need access. To let them sign in with VCF SSO, set it up under **Settings**.

## Before you remediate

- Take a snapshot or backup first. Applying changes can restart services.
- Only the Ansible playbooks for appliance rules can be checked without changing anything. Product rules and PowerCLI scripts can't, so run an
  audit first to see what isn't compliant.
- **NSX:** list the gateways that use DHCP or multicast under **Ansible variables** first. The playbook turns both off on all other gateways, and
  workloads behind them can lose their network.

## Files and folders

These are the defaults on the appliance. `bash install.sh --dry-run` shows the service, program and data folder that an installation uses.

| Path | Contents |
|---|---|
| `/opt/stig-ui/stig-ui` | The program |
| `/etc/systemd/system/stig-ui.service` | The service. It runs as root. |
| `/etc/systemd/system/stig-ui.service.d/` | Changes to the service, if there are any |
| `/etc/stig-ui/stig-ui.env` | Optional environment variables for the service. The installer doesn't create it. |
| `/var/lib/stig-ui/` | All data, see below |
| `/var/backups/stig-ui/` | Backups. Each install or update makes a folder named after its date and time, and `install.sh --backup` makes `stig-ui-data-<time>.tar.gz`. |
| `/run/stig-ui/` | Temporary files with the credentials of running jobs. It is in memory. Each job removes its files, and a start of the service removes what is left. |

The app also uses these files of the appliance:

| Path | Used for |
|---|---|
| `/usr/share/stigs/vcf/9.x/` | The STIG content. The app only reads it. |
| `/etc/cap/docsite/cert.pem` and `key.pem` | The certificate for HTTPS. The app only reads them. |
| `/etc/vmware/cap/product.info` | The version of the appliance. The app only reads it. |
| `/etc/systemd/scripts/ip4save` | The saved firewall rules. If the firewall blocks the port, the first install adds a rule for TCP 8443 here. |

### Data folder

| Path in `/var/lib/stig-ui/` | Contents |
|---|---|
| `state.db`, `state.db-wal`, `state.db-shm` | The SQLite database: accounts, settings, environments, the list of jobs and the audit log. The last two files belong to it while the app runs, so never delete them. |
| `runs/<job>/` | The files of one job, such as `console.log`, `hdf-results.json`, `checklist.ckl` and `reports/` |
| `vaults/<environment>.yml` | The encrypted Ansible vault of an environment, if it has one |
| `sso-secret` | The client secret for VCF SSO, if it is set up. It isn't encrypted, and only root can read it. |
| `before-restore-<time>/` | The data from before a restore. Delete it when you no longer need it. |

## Troubleshooting

Run these commands as root on the appliance:

| To | Use |
|---|---|
| See if the app runs | `systemctl status stig-ui` |
| Restart it. This stops running jobs. | `systemctl restart stig-ui` |
| Read its log | `journalctl -u stig-ui` |
| Find the cause of an error with a reference, such as `err-1a2b` | `journalctl -u stig-ui \| grep err-1a2b` |
| Read the audit log | `journalctl -u stig-ui \| grep AUDIT` |
| See the installed version | `/opt/stig-ui/stig-ui -version` |
| See what uses disk space | `du -sh /var/lib/stig-ui/* /var/backups/stig-ui/*` |
| Get a new temporary password for `admin` | `/opt/stig-ui/stig-ui -data-dir /var/lib/stig-ui -reset-admin admin` |

The output of a job is on its page in the app, and in `console.log` in its folder.

## Clean up or remove

- **Old jobs:** delete them on the **Jobs** page, or have them deleted automatically under **Settings**. Don't delete folders in `runs` by hand, because
  the app would still list their jobs.
- **Old backups:** delete the ones that you no longer need from `/var/backups/stig-ui/`. They contain password hashes, so keep copies in a safe place.
- **Installation files:** after an install, you can delete the package and its folder from `/root/`. Keep `install.sh` for backups and removal.

To remove the app, run one of these in the folder with `install.sh`. Both list what they remove and ask you to confirm.

```bash
bash install.sh --uninstall                 # keeps the data
bash install.sh --uninstall --delete-data   # deletes the data too, which can't be undone
```

Both also remove the firewall rule for the port. Backups made with `--backup` and the entries in the system journal always stay.

## Documentation

Each package includes:

| File | Contents |
|---|---|
| `README.md` | How to use the app, including backup, restore and removal |
| `configuration-guide.md` | How to set up the app securely |
| `THIRD-PARTY-LICENSES.txt` | The licenses of the libraries in the program |

Each release also has a software bill of materials (SBOM) and the test coverage.

## Help and source code

- **Problems and ideas:** open an [issue](https://github.com/rlakey/stig-tools-ui/issues). It is public, so leave out passwords, host names, addresses,
  audit results and classified information.
- **Vulnerabilities:** don't open an issue. Follow the [security policy](SECURITY.md).
- **Mistakes in the STIG content**, such as the vendor's checks, playbooks and scripts: report them to
  [VMware's project](https://github.com/vmware/dod-compliance-and-automation).

## License

[Apache License 2.0](LICENSE)
