# Security policy

## Supported versions

Only the [latest release](https://github.com/rlakey/stig-tools-ui/releases/latest) gets security fixes. Release notes name the vulnerabilities that a
version fixes and their severity.

Support for this project is best effort. There is no commitment to answer a report or to fix a problem within a specific time.

## Report a vulnerability

Don't open a public issue. Send an email to <rlakey81@outlook.com>, or use **Report a vulnerability** on the repository's **Security** tab if you
see it there.

Say which version you use, what happens, how to repeat it, and what an attacker could do. Leave out passwords, keys, addresses of your systems and
classified information.

Reports are reviewed as time allows. If a vulnerability is fixed, the fix comes in a new release.

Mistakes in the STIG content itself, such as the vendor's checks, playbooks and scripts, belong to
<https://github.com/vmware/dod-compliance-and-automation>.

## If an appliance may be compromised

Follow your site's own incident process, and:

1. Take the appliance off the network, but don't switch it off or delete anything.
2. Save the evidence as root on the appliance: run `bash install.sh --backup --include-vaults` in the folder of the installed release, and save the output
   of `journalctl -u stig-ui`.
3. Compare the audit log with the copy of the journal on your log server. `configuration-guide.md` in the package explains how.
4. Change the passwords of all users, all passwords in the Ansible vaults, and the credentials used in recent audits and remediation runs.
5. Set up a new appliance instead of cleaning this one.
