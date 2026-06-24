# BIG-IP Hardening

Ansible automation to apply a baseline security-hardening configuration to F5
BIG-IP devices: login banners, GUI/SSH/CLI idle timeouts, HTTPD limits, local
password policy, NTP, and audit/system logging.

## Requirements

- Ansible (or `ansible-navigator`) on the control node
- The F5 collection:
  ```bash
  ansible-galaxy collection install -r requirements.yml
  ```
- Network access to the BIG-IP management interface (TCP 443)

## Credentials (Ansible Vault)

Credentials are **never** stored in plaintext in this repo. They live in a
vault-encrypted file:

```bash
cp group_vars/vault.yaml.example group_vars/vault.yaml
# edit group_vars/vault.yaml with the real username/password
ansible-vault encrypt group_vars/vault.yaml
```

`group_vars/vault.yaml` is gitignored until encrypted; once encrypted you may
`git add -f group_vars/vault.yaml`.

## Usage

```bash
ansible-navigator run playbook.yml --ask-vault-pass
# or with core ansible:
ansible-playbook playbook.yml --ask-vault-pass
```

## Configuration

- `inventory.yml` — target host(s) and connection settings.
- `group_vars/all.yaml` — all tunable hardening values (timeouts, password
  policy, NTP servers, banners, SSH allow-list, etc.).

### Important settings to review before running

| Variable | Notes |
| --- | --- |
| `ssh_allow` | Restrict to your management subnet(s). **Do not** use `"all"`. |
| `validate_certs` | Keep `true`; trust the device certificate / CA on the control node. |
| `ntp_servers`, `time_zone` | Set to your environment. |

## Roles

| Role | Purpose |
| --- | --- |
| `configure_banners` | GUI/SSH banners, HTTPD limits, idle timeouts |
| `ntp_configuration` | NTP servers and timezone |
| `console_logging` | TMM/MCPD log levels and audit logging |
| `local_passwd_configuration` | Local password policy and lockout |

> `syslog_configuration` and `ssh_configuration` are referenced in
> `playbook.yml` but not yet implemented.

## Notes

- TLS certificate validation and SSH host-key checking are **enabled** by
  design. Do not disable them.
- Some logging/policy tasks use raw `tmsh` commands and may report `changed`
  on every run.
