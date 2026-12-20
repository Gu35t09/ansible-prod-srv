# ansible-prod-srv

Ansible configuration for the production homelab server: Debian 13 with rootless Docker, behind an OPNsense firewall. The design decisions behind it are in [homelab-prod](https://github.com/Gu35t09/homelab-prod).

It covers the server foundations, detection (ClamAV, integrity check, YARA) and the backup (restic to a USB disk and S3). Traefik, Vaultwarden, Immich, OpenCloud, Paperless and Uptime Kuma are in place, each as its own role, with Renovate proposing image updates. DNS stays on Unbound (OPNsense).

A second, smaller host, **ai-srv-01** (a mini PC with an N100 and 32 GB, on the AI VLAN), runs Ollama for Paperless's AI suggestions, with the same foundations and detection roles; see [AI server](#5-ai-server-ai-srv-01).

## Layout

```text
.
├── ansible.cfg
├── requirements.yml                  # ansible.posix, community.general
├── site.yml                          # the only playbook (one play per server); areas are selected by tag
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
│       ├── all/main.yml              # shared by both servers: admin user, keys, timezone, Telegram
│       ├── prod_servers/
│       │   ├── main.yml              # prod-srv-01: addresses, VLANs, services, backup
│       │   ├── vault.yml             # secrets, always encrypted (create it from the example)
│       │   └── vault.yml.example
│       └── ai_servers/
│           ├── main.yml              # ai-srv-01: address, firewall, Ollama models
│           ├── vault.yml             # the Telegram token, encrypted (create it from the example)
│           └── vault.yml.example
├── roles/                            # in the order site.yml runs them
│   ├── base/                         # packages, time, journal, unattended-upgrades and its Telegram report
│   ├── hardening/                    # admin user, sudo, SSH drop-in, sysctl
│   ├── network/                      # VLAN trunk, source routing, rollback (tag: network)
│   ├── firewall_host/                # nftables, inbound deny by default
│   ├── docker_rootless/              # Docker for a dedicated service user
│   ├── clamav/                       # daemon, scheduled scan, quarantine
│   ├── monitoring/                   # SMART and disk space alerts
│   ├── integrity/                    # NTP, sshd logging, unpackaged libraries, Ebury
│   ├── yara/                         # YARA rules and nightly scan
│   ├── backup/                       # restic to a USB disk and an S3 bucket
│   ├── traefik/                      # reverse proxy, Let's Encrypt wildcard (tags: traefik, update-containers)
│   ├── vaultwarden/                  # password manager, SQLite (tags: vaultwarden, update-containers)
│   ├── immich/                       # photos, without machine learning (tags: immich, update-containers)
│   ├── opencloud/                    # file sync and share, replaces Nextcloud (tags: opencloud, update-containers)
│   ├── paperless/                    # document archive with OCR (tags: paperless, update-containers)
│   ├── uptime_kuma/                  # service checks with Telegram alerts (tags: uptime-kuma, update-containers)
│   ├── ollama/                       # local LLM on ai-srv-01, for Paperless (tags: ollama, update-containers)
│   ├── update_os/                    # package upgrades, reboot or report (tag: update-os)
│   └── notify/                       # Telegram helper, a dependency of the roles that send messages
├── renovate.json                     # which image versions Renovate watches
├── .github/workflows/renovate.yml    # runs Renovate every Saturday, Telegram summary
├── .github/renovate-image            # the Renovate image the workflow runs
├── scripts/update-yara-rules.sh      # refreshes the vendored YARA rules
├── docs/                             # walkthrough, container and maintenance guides
├── verify.md                         # commands to check each part on the server
└── .githooks/pre-commit              # refuses an unencrypted vault.yml (the file itself is in .gitignore)
```

## Roles

| Role | What it does |
| --- | --- |
| `base` | Hostname, timezone, NTP from OPNsense (timesyncd always on), persistent journal capped at 500 MB, base packages. Unattended-upgrades installs every night at 04:00 Debian's stable, update and security packages and Docker's, and never reboots; needrestart restarts the affected services. After a Docker upgrade it restarts the rootless daemon and waits for every container to be running (and healthy) again. A Telegram message after every unattended-upgrades run (upgraded, nothing to install, errors, Docker not back, reboot needed), and when the package lists fail to download. |
| `hardening` | Admin user in `sudo` with a passwordless rule, SSH keys managed exclusively (unlisted keys are removed), OpenSSH drop-in validated with `sshd -t` (`LogLevel VERBOSE`, so every login and its key are logged), kernel and network sysctl hardening. |
| `network` | Writes `/etc/network/interfaces` (ifupdown): one NIC on an 802.1Q trunk, one address per VLAN, one routing table and `ip rule` per address so replies leave from the VLAN they came in on. Applies the change with a reboot and an automatic rollback. |
| `firewall_host` | nftables: inbound denied by default; SSH only to the management address, ports 80/443 only to the services address (on ai-srv-01: port 11434, and only from prod-srv-01); forwarding off; outbound left to OPNsense. |
| `docker_rootless` | Docker from the official repository, rootful daemon disabled, rootless daemon as a user unit of `svc-docker` (no login, no sudo). Port driver `slirp4netns`, so containers see the real client IP. |
| `clamav` | `clamav-daemon` and `clamav-freshclam`, a systemd timer for the scan (daily at 00:00), quarantine outside the scanned paths, Telegram report. Image layers are not scanned. |
| `monitoring` | smartd with self-tests and temperature alerts (skipped on VMs), disk space check every 15 minutes with one alert per threshold crossing. |
| `integrity` | Every 15 minutes: NTP on and synchronized, sshd logging at INFO or above, no setuid/setgid or ownerless files and no shared object outside the packages in the library directories (how Ebury 1.8.3 hides), no `/etc/ld.so.preload`, nothing but sshd in `ssh.service`, no Ebury socket. Telegram alert when the findings change, repeated daily while they last. |
| `yara` | YARA with rules vendored in the repository (ESET for Ebury and the OpenSSH backdoors, Elastic for Linux rootkits, miners, botnets, C2 implants, webshells). Nightly scan at 01:00 of binaries, libraries, configuration, temporary directories, application data and container layers, plus the memory of the sshd processes. Reports only; nothing is moved. |
| `backup` | restic, daily at 02:30, to two encrypted repositories: an external USB disk (found by its label, mounted only during the backup) and an S3 bucket. Backs up `/srv` and `/etc` after the applications' dump scripts in `/etc/backup/pre.d/`. Keeps 7 daily, 4 weekly, 12 monthly snapshots; prune and `restic check` on Sundays, which also reads back 5% of the stored data (`backup_check_read_data_subset`). One Telegram message per run with the result of each copy. |
| `traefik` | Traefik in `/srv/docker/system/traefik`, image pinned by tag and digest. Ports 80/443 on the services address only, HTTP redirected to HTTPS, one Let's Encrypt wildcard certificate for the domain (Cloudflare DNS challenge), dashboard on `proxy.<domain>` behind a password. Routes come only from files in `dynamic/`, one per service: Traefik has no access to the Docker socket. Read-only container, no capabilities except binding ports. |
| `vaultwarden` | Vaultwarden in `/srv/docker/app/vaultwarden` with SQLite, image pinned by tag and digest, on `vault.<domain>`. Only on its internal network with Traefik: no published ports, no Internet access (so no favicon downloads). Sign-ups off, admin page disabled, password hints off. Read-only container with no capabilities. A dump script for the backup copies the database with SQLite's online backup and checks it. |
| `immich` | Immich in `/srv/docker/app/immich` on `photo.<domain>`: server, Postgres and Valkey, images pinned by tag and digest; **no machine learning** container. Only the server is on Traefik's network; the database and Valkey share an internal network with it. No container has Internet access. Read-only server with no capabilities; Postgres and Valkey keep only what their entrypoints need. A dump script for the backup runs `pg_dumpall` and checks the result; the live database directory is left out of the backup. |
| `opencloud` | OpenCloud (production release line) in `/srv/docker/app/opencloud` on `cloud.<domain>`, image pinned by tag and digest, built-in user directory, PosixFS storage (files on disk as the user sees them, no database). Only on its internal network with Traefik, where Traefik also answers to `cloud.<domain>` so the login checks need no Internet access. Read-only container with no capabilities. Stopped during the nightly backup for a consistent copy, started again after it. No Collabora. |
| `paperless` | Paperless-ngx in `/srv/docker/app/paperless` on `document.<domain>`: Paperless, Postgres 18 and Valkey, images pinned by tag and digest; OCR in Italian and English; no e-mail import, Tika or AI. Paperless runs as its image's own user (UID 1000, a subordinate ID on the host) with no capabilities; only it is on Traefik's network, the database and Valkey on an internal one; no Internet access. Originals stored as `<year>/<correspondent>/<title>`. A dump script for the backup runs `pg_dumpall`; the live database directory is left out. |
| `uptime_kuma` | Uptime Kuma in `/srv/docker/app/uptime-kuma` on `health.<domain>`, image pinned by tag and digest (`slim-rootless`: runs as its own user, read-only, no capabilities, SQLite). It checks every service through Traefik under its public name (aliases on its network `proxy-uptime-kuma`) and alerts on Telegram, through its own network with Internet access. Monitors and notifications are set up in its web interface; a dump script for the backup copies its database. |
| `ollama` | On ai-srv-01: Ollama in `/srv/docker/app/ollama`, image pinned by tag and digest, CPU only. The API is published on the host's address, port 11434, which nftables opens only to prod-srv-01 (Ollama has no authentication). Read-only container with no capabilities; cloud features off (`OLLAMA_NO_CLOUD`). Pulls the models listed in `ollama_models` when they are missing. |
| `update_os` | `apt dist-upgrade`; when a newer kernel is waiting or a package asks for a reboot, reboot (if allowed) or report it on Telegram; restart of the rootless daemon after a Docker upgrade. |
| `notify` | `/usr/local/sbin/notify-telegram`. The token lives only in `/etc/homelab/notify.env` (root, 0600), never in the scripts or in the process list. |

## Tags

| Command | Use |
| --- | --- |
| `ansible-playbook site.yml` | Full configuration. Safe to run again: it changes nothing when the server already matches. |
| `--limit prod-srv-01`, `--limit ai-srv-01` | One server only (both are configured otherwise). |
| `--tags base,hardening,firewall,docker,traefik,vaultwarden,immich,opencloud,paperless,uptime-kuma,ollama,clamav,monitoring,integrity,yara,backup` | One or more areas only. `security` = hardening + firewall. |
| `--tags update-containers` | Every container service, at the versions pinned in the repository: after merging an image update. |
| `--tags update-os` | By hand, rarely: a full `dist-upgrade` for what unattended-upgrades keeps back (shown as "Kept back" in its report); reports on Telegram when a reboot is needed (no automatic reboot on prod-srv-01). Never part of a full run. |
| `--tags network` | Network changes only, run by hand. Never part of a full run. |

Both `update-os` and `network` carry the `never` tag, so they run only when asked for by name.

The playbook runs from the laptop (`--ask-vault-pass`): it holds the SSH key that becomes root on the server, so it is part of production (encrypted disk, a passphrase on the key). Nothing is scheduled from outside the server; Semaphore is not deployed (maintenance guide, "Running the playbook").

## First setup

### 1. Install Debian 13

Install from the netinst image with SSH server and no desktop. During the installation:

- create the admin user (the name in `admin_user`) and leave the root password empty, so the user gets sudo;
- configure a static address on the management network: this is what `ansible_host` points to;
- prod-srv-01 uses guided partitioning with **encrypted LVM** (LUKS). The passphrase is then typed at the console at every boot: nothing reboots the server by itself (`update_os_allow_reboot: false`), and the network change below needs someone at the machine.

Then copy your key once so Ansible can log in: `ssh-copy-id <admin_user>@<management IP>`.

### 2. Prepare the repository

```bash
ansible-galaxy collection install -r requirements.yml
git config core.hooksPath .githooks          # once per clone
cp inventory/group_vars/prod_servers/vault.yml.example inventory/group_vars/prod_servers/vault.yml
ansible-vault encrypt inventory/group_vars/prod_servers/vault.yml
ansible-vault edit inventory/group_vars/prod_servers/vault.yml
```

Then edit `inventory/hosts.ini` (management IP and user) and `inventory/group_vars/prod_servers/main.yml`.

For Traefik you need, before the first run:

- **A Cloudflare API token** limited to the zone, with *Zone → Zone → Read* and *Zone → DNS → Edit*, in the vault as `vault_cloudflare_dns_api_token`.
- **The dashboard password**, as a bcrypt htpasswd line in `vault_traefik_dashboard_users`:
  ```bash
  podman run --rm docker.io/library/httpd:2.4 htpasswd -nbB admin '<password>'
  ```
- **Internal DNS names** pointing to the services address (`proxy.greyroom.net` for the dashboard, then one per service), as host overrides in Unbound on OPNsense.
- `api.cloudflare.com` and `acme-v02.api.letsencrypt.org` allowed on OPNsense.

For Vaultwarden you need `vaultwarden` in `traefik_networks` (run `--tags traefik` once after adding it) and a host override `vault.greyroom.net` → services address in Unbound. No secret: the admin page stays disabled. To create the first account:

1. Set `vaultwarden_signups_allowed: true` in `main.yml` and run `--tags vaultwarden`.
2. Register at `https://vault.greyroom.net` (through WireGuard or from the LAN).
3. Set it back to `false` and run `--tags vaultwarden` again. Family members can then be invited from an organization in the web vault: invited addresses can register even with sign-ups off.

Vaultwarden sends no e-mail (no SMTP, egress is blocked): there is no password reset by mail, so the master password must be on the emergency secrets key (maintenance guide).

For Immich you need `immich` in `traefik_networks` (run `--tags traefik` once after adding it), a host override `photo.greyroom.net` → services address in Unbound, and `vault_immich_db_password` in the vault (letters and digits only: `openssl rand -hex 24`). After the first run:

1. Open `https://photo.greyroom.net` and create the admin account (the first account becomes admin).
2. *Administration → Settings → Machine Learning Settings*: turn off **Enable machine learning**. There is no machine learning container, so otherwise every upload logs errors.
3. *Administration → Settings → Version Check*: turn it off (the server has no Internet access; Renovate reports new versions).

For OpenCloud you need `opencloud` in `traefik_networks` and in `traefik_network_aliases` (`opencloud: ["cloud.{{ traefik_domain }}"]`, already in `main.yml`; run `--tags traefik` once after adding them), a host override `cloud.greyroom.net` → services address in Unbound, and `vault_opencloud_admin_password` in the vault (`openssl rand -base64 24`). After the first run, log in at `https://cloud.greyroom.net` as `admin`, create the users under *Admin settings → Users*, and log in once as each user so that OpenCloud creates their personal space. Clients: the OpenCloud desktop and mobile apps. Moving from Nextcloud: maintenance guide, "Migrate the files from Nextcloud".

For Paperless you need `paperless` in `traefik_networks` (run `--tags traefik` once after adding it), a host override `document.greyroom.net` → services address in Unbound, and in the vault `vault_paperless_db_password` (letters and digits: `openssl rand -hex 24`), `vault_paperless_secret_key` (`python3 -c "import secrets; print(secrets.token_urlsafe(64))"`) and `vault_paperless_admin_password`. The first start takes a few minutes (database setup). Log in at `https://document.greyroom.net` as `admin`, then create your own user under *Settings → Users & Groups* if you want one for every day. Uploads: drag files onto the web page, or the mobile app (e.g. "Paperless Mobile" on Android, "Swift Paperless" on iOS) with the server `https://document.greyroom.net`.

For Uptime Kuma you need `uptime-kuma` in `traefik_networks` and its aliases in `traefik_network_aliases` (already in `main.yml`; run `--tags traefik` once after adding them) and a host override `health.greyroom.net` → services address in Unbound. Then, right after the first run (the first visitor creates the admin account):

1. Open `https://health.greyroom.net` and create the admin account (a long password in Vaultwarden).
2. *Settings → Notifications → Setup Notification*: type Telegram, the bot token and chat ID from the vault (`vault_telegram_bot_token`, `vault_telegram_chat_id`), *Default enabled* and *Apply on all existing monitors*; *Test*.
3. *Settings → Reverse Proxy → Trusted Proxies*: Yes (the logins are logged with your address, not Traefik's).
4. *Add New Monitor*, type HTTP(s), interval 60 s, *Certificate Expiry Notification* on, one for each service: `https://vault.greyroom.net/alive`, `https://photo.greyroom.net/api/server/ping`, `https://cloud.greyroom.net/status.php`, `https://document.greyroom.net/accounts/login/`. A name not in `traefik_network_aliases` cannot be checked: add it there first.
5. *Add New Monitor*, type **Push**, one for each scheduled job, with *Retries* 0. *Heartbeat Interval*: 90000 s (25 h) for the daily jobs, 1800 s for the ones every 15 minutes. Copy the token (the part of the *Push URL* after `/api/push/`, before `?`) into `vault_uptime_kuma_push_tokens` under the job's name, then run `--tags base` (it carries the `notify` role, which writes the calls for every job):

   | Monitor | Job name | Interval |
   | --- | --- | --- |
   | Backup | `backup` | 90000 |
   | ClamAV scan | `clamav` | 90000 |
   | YARA scan | `yara` | 90000 |
   | Unattended upgrades | `unattended_upgrades` | 90000 |
   | Integrity check | `integrity` | 1800 |
   | Disk space check | `disk_space` | 1800 |

   Each job then calls its monitor when it ends: green if it succeeded, red with the reason if it failed, and red after the interval if it did not run at all. A scan that finds something still counts as a run that worked (its own Telegram message reports the finding).

For the backup you need, before the first run:

- **The restic password** in the vault (`vault_restic_password`, e.g. `openssl rand -base64 33`). Copy it to the emergency secrets key as well (maintenance guide): without it no backup can be read.
- **An S3 bucket** and a key limited to it (`vault_backup_s3_access_key`, `vault_backup_s3_secret_key`), with `backup_s3_endpoint` and `backup_s3_bucket` in `main.yml`. The server holds a key that can delete, so **lock the bucket against deletion** at the provider: that is what keeps a compromised server from erasing the history. With `backup_s3_append_only: true` restic never deletes from the bucket (no `forget`, no `prune`; the weekly `check` still runs). On Cloudflare R2, *bucket → Settings → Bucket lock rules → Add rule*, four rules with the retention **Indefinite**, prefixes:
  - `prod-srv-01/data/` (the data), `prod-srv-01/snapshots/` (one file per backup), `prod-srv-01/keys/` (the encrypted master key: without it nothing can be read), `prod-srv-01/config`;
  - not `prod-srv-01/locks/` (restic writes and deletes a lock file at every run) nor `prod-srv-01/index/` (restic can rebuild it from the data with `repair index`).

  Not an **Age** retention: it protects an object only until it reaches that age, so after 90 days `config`, `keys/` (written once, when the repository is created) and every older data file could be deleted with the server's key, and the repository with them.

  Turn `backup_s3_append_only` on and run `--tags backup` **before** adding the rules, or the nightly `forget` fails on locked snapshots. Allow the endpoint on OPNsense.
- **The USB disk**, formatted once with the label the server looks for. This erases the disk:
  ```bash
  lsblk                                   # find the disk, e.g. /dev/sdb
  sudo wipefs -a /dev/sdX
  sudo mkfs.ext4 -L backup-usb /dev/sdX
  ```
  Leave it plugged in: the backup mounts it at `/mnt/backup-usb` only while it runs. If the disk is missing at the first run, connect it later and run `sudo backup --init`.

### 3. Run it

```bash
ansible-playbook site.yml --ask-vault-pass -K
```

`-K` asks for the admin user's password, which sudo still needs on a new install; the run makes sudo passwordless for that user, so later runs need no `-K`.

The first run takes a few minutes: ClamAV downloads its signature database (a few hundred MB) before the daemon can start.

### 4. Move to VLANs

When the switch trunk is ready, fill in `network_links` and run:

```bash
ansible-playbook site.yml --tags network --ask-vault-pass
```

The role keeps the current configuration aside, installs the new one and reboots: with the encrypted disk, be at the console to type the passphrase. If Ansible reconnects and the new configuration is in place, it confirms it. If not, after `network_rollback_minutes` (5 by default) the server restores the previous configuration and reboots by itself (the passphrase again), and the play fails with a message saying so.

Once the services VLAN is up, set `services_address`, and `ssh_listen_address` to the management IP, then run `--tags security`.

### 5. AI server (ai-srv-01)

A mini PC (Intel N100, 32 GB) that runs Ollama for Paperless. It stores no documents (their text only passes through its memory) and has nothing to back up: the models can be downloaded again. So, unlike prod-srv-01, its disk is **not encrypted** and it may reboot by itself after an update.

1. **Firmware**: *Restore on AC power loss → Power On*, and check that it sees the 32 GB (one pass of memtest86+ is worth it).
2. **Debian 13** as in step 1, but with guided partitioning **without encryption**, and the static address `10.123.15.11/24` on the AI VLAN (gateway and DNS: OPNsense, `10.123.15.254`). Then `ssh-copy-id v@10.123.15.11`.
3. **Vault**: `cp inventory/group_vars/ai_servers/vault.yml.example inventory/group_vars/ai_servers/vault.yml`, put in the same Telegram token and chat ID as prod-srv-01, and `ansible-vault encrypt` it with the same vault password, so one `--ask-vault-pass` opens both.
4. **OPNsense**, on the AI VLAN:
   - from the laptop (or the management network) to `10.123.15.11` port 22;
   - from prod-srv-01 (`10.123.11.11`, its management address: its default route is on VLAN 11) to `10.123.15.11` port 11434;
   - DNS (53) and NTP (123) to the firewall itself;
   - outbound as in [Outbound access needed](#outbound-access-needed).
5. **Run it**:
   ```bash
   ansible-playbook site.yml --limit ai-srv-01 --ask-vault-pass -K
   ```
   The first run downloads the Ollama image (about 9 GB: it carries GPU libraries this host does not use).
6. **Models**: list them in `ollama_models` in `inventory/group_vars/ai_servers/main.yml` (e.g. `qwen3:4b`) and run `--limit ai-srv-01 --tags ollama`: the role pulls the missing ones. On an N100, models of 3–4B parameters are the practical size.

From prod-srv-01 the API answers at `http://10.123.15.11:11434` (checks in `verify.md`, section 20).

## Variables to know

Site-specific values are in `inventory/group_vars/prod_servers/main.yml` and `inventory/group_vars/ai_servers/main.yml`, with what both share in `inventory/group_vars/all/main.yml`; every other default is in `roles/<role>/defaults/main.yml`.

| Variable | Default | Notes |
| --- | --- | --- |
| `admin_user`, `admin_ssh_keys` | — | The playbook stops if the key list is empty or `ansible_user` differs from `admin_user`. |
| `ntp_servers`, `network_dns_servers` | — | OPNsense: egress to the Internet is blocked, so time and DNS come from the firewall. |
| `mgmt_address`, `services_address` | `ansible_host`, empty | Used by nftables. Empty means "any address". |
| `ssh_listen_address` | empty | Must equal `ansible_host` when set. |
| `ssh_log_level` | `VERBOSE` | `INFO` or `VERBOSE`; the playbook refuses anything lower. |
| `network_links` | — | One entry per network; exactly one with `default_route: true`; `vlan: null` means untagged. |
| `docker_user` | `svc-docker` | Owner of the rootless daemon and of the application data. |
| `docker_rootlesskit_cidr` | empty (`10.0.2.0/24`) | Change it if any network the server talks to uses `10.0.2.0/24`, or replies to those clients get lost. |
| `clamav_scan_paths` | admin home, `/etc`, `/srv`, `/tmp`, `/var/tmp` | Container data lives under `/srv/docker`. Missing paths are skipped. |
| `clamav_action_on_detect` | `quarantine` | Or `notify_only`, `remove`. |
| `disk_space_warn_percent` | `85` | |
| `integrity_lib_allowlist` | empty | Shell patterns of shared objects allowed outside the packages. Keep it empty unless you install a library by hand. |
| `yara_scan_paths`, `yara_exclude_paths` | see `roles/yara/defaults/main.yml` | `/etc/yara` (the rules) and the ClamAV quarantine are always left out. |
| `backup_paths` | `/srv`, `/etc` | Containers keep compose file, data and dumps under `/srv/docker/{system,app}/<name>/`. |
| `backup_exclude` | none; in `main.yml`: the `postgres/` directories of Immich and Paperless | Live database directories: their dump scripts save them instead. |
| `backup_s3_endpoint`, `backup_s3_bucket` | empty | Endpoint without `https://` (e.g. `s3.eu-central-003.backblazeb2.com`). The repository is `<bucket>/<host name>`. |
| `backup_s3_append_only` | `false`; in `main.yml`: `true` | Never delete from the S3 copy (no `forget`, no `prune`): for a bucket locked against deletion. |
| `backup_usb_label` | `backup-usb` | Filesystem label of the USB disk. |
| `traefik_domain` | — | Wildcard certificate for `<domain>` and `*.<domain>`; the dashboard is `proxy.<domain>`. |
| `traefik_networks` | empty | One name per service behind Traefik: the role creates the internal network `proxy-<name>` and attaches Traefik to it. |
| `traefik_acme_ca_server` | Let's Encrypt production | For tests, the staging CA avoids the rate limits (`https://acme-staging-v02.api.letsencrypt.org/directory`); browsers will not trust its certificate. |
| `vaultwarden_signups_allowed` | `false` | Turn on only to create an account (see "First setup"). |
| `traefik_network_aliases` | empty; in `main.yml`: `opencloud: [cloud.<domain>]` | Host names Traefik answers to on a service's own network, for a service that calls its own public URL. |
| `opencloud_admin_password` | — | From the vault (`vault_opencloud_admin_password`). Used only at the first start. |
| `paperless_db_password`, `paperless_secret_key`, `paperless_admin_password` | — | From the vault. The database password is used only when the database is created; the admin account is created at start if missing. |
| `immich_db_password` | — | From the vault (`vault_immich_db_password`). Used only when the database is created: changing it later does not change the database password. |
| `firewall_service_allowed_sources` | empty (any source) | Sources allowed to reach `firewall_service_ports`. On ai-srv-01: prod-srv-01 only. |
| `ollama_models` | empty | Models pulled when missing (e.g. `qwen3:4b`). Never removed by the role. |
| `ollama_keep_alive`, `ollama_max_loaded_models` | `30m`, `2` | How long a model stays in memory after a request, and how many at once (a chat model and an embedding model). |
| `update_os_allow_reboot` | `true`; in `main.yml`: `false` | With `false`, the job only reports that a reboot is needed, in its output and on Telegram. False on prod-srv-01: the disk is encrypted and its passphrase is typed at the console. |

## Working with Docker

Every container service has its own directory, with its compose file, its data and, if it has a database, its dumps:

```text
/srv/docker/
├── system/        # infrastructure: traefik
│   └── <name>/
└── app/           # applications: vaultwarden, immich, opencloud, paperless, uptime-kuma
    └── <name>/
```

The admin user has no access to the Docker socket. The `docker-svc` wrapper runs the CLI as `svc-docker`:

```bash
docker-svc ps
docker-svc compose -f /srv/docker/app/<name>/compose.yml restart
```

Each service behind Traefik has its own internal network, `proxy-<name>`, shared only with Traefik: services cannot reach each other. The full guide, with what to do by hand and what to change through Ansible, is [docs/containers.md](docs/containers.md).

## Image updates (Renovate)

Renovate runs every Saturday morning on a GitHub runner (`.github/workflows/renovate.yml`), not on the server, with no third-party action: the workflow starts the Renovate container itself. It reads the images pinned in `roles/*/defaults/main.yml` and opens one PR per update, with the release notes; a Telegram message lists the new PRs and the updates to do by hand, or reports a run that did not finish. Nothing is merged automatically. After merging a PR, apply it:

```bash
ansible-playbook site.yml --tags update-containers --ask-vault-pass
```

Setup, once, in the GitHub repository settings:

1. *Settings → Actions → General → Actions permissions*: **Allow Gu35t09 actions and reusable workflows** (the workflow uses no external action).
1. *Settings → Actions → General → Workflow permissions*: **Read repository contents and packages permissions** as the default, and tick **Allow GitHub Actions to create and approve pull requests**. Renovate uses the job's own `GITHUB_TOKEN`, so no personal token is needed.
1. *Settings → Rules → Rulesets → New branch ruleset*, so that only you can change `main` (merges included): name `protect main`, enforcement **Active**, bypass list **Repository admin**, target **default branch**, rules **Restrict updates**, **Restrict deletions**, **Block force pushes**. The workflow token can push branches (`contents: write`), which would technically be enough to merge; with this ruleset GitHub refuses it. When you merge, tick "Merge without waiting for requirements to be met (bypass rules)".
1. *Settings → Secrets and variables → Actions*: add `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (the same values as in the vault). Without them the run works but sends nothing.
1. *Actions → Renovate → Run workflow* to try it without waiting for Saturday.

## Outbound access needed

The server reaches only the destinations allowed on OPNsense. For the roles in this repository:

| Destination | Used by |
| --- | --- |
| `deb.debian.org`, `security.debian.org` | apt, unattended-upgrades |
| `download.docker.com` | Docker packages |
| `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com`, `production.cloudfront.docker.com`, `ghcr.io`, `pkg-containers.githubusercontent.com` | image pulls |
| `database.clamav.net` | freshclam |
| `api.telegram.org` | notifications |
| `api.cloudflare.com`, `acme-v02.api.letsencrypt.org` | Traefik certificates (DNS challenge) |
| the S3 endpoint (`backup_s3_endpoint`) | backup |

On OPNsense, the server's VLANs also need **DNS (53) and NTP (123) to the firewall itself**: the server resolves names through Unbound and takes the time from OPNsense. Without the NTP rule the integrity check reports an unsynchronized clock.

Use aliases of type **Host(s)**, one host name per line (not "URL (IPs)", which downloads IP lists from web pages). CDNs such as CloudFront change addresses every minute: set *Firewall → Settings → Advanced → Aliases Resolve Interval* to 30 seconds, or pulls fail now and then when the server gets an address the alias does not have yet.

ai-srv-01 needs the Debian, Docker, image pull and Telegram destinations above, plus `registry.ollama.ai` and the storage host it redirects the model files to (read it in the OPNsense log at the first pull) while models are downloaded. Nothing else: Ollama's cloud features are off.

The YARA rules need no outbound access: they are copied from the repository. Refresh them on the laptop with `scripts/update-yara-rules.sh` (see the maintenance guide).

## Documentation

[docs/walkthrough.md](docs/walkthrough.md) explains every role task by task: what it does, why, and how to check it.

[docs/containers.md](docs/containers.md) explains how to operate the containers with `docker-svc`.

[docs/maintenance.md](docs/maintenance.md) is the maintenance guide: calendar, what to do for each notification, routine procedures, troubleshooting and recovery.

## Checks

[verify.md](verify.md) lists the commands to check each part on the server, including a ClamAV test with the EICAR file.
