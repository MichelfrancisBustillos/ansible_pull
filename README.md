# ➤ ansible_pull

[![ansible-lint](https://github.com/MichelfrancisBustillos/ansible_pull/actions/workflows/ansible-lint.yml/badge.svg)](https://github.com/MichelfrancisBustillos/ansible_pull/actions/workflows/ansible-lint.yml)

## ➤ Overview

This Ansible playbook automates the setup and configuration of a Debian-based system with a variety of tools and services. It ensures that the system is consistently configured and up-to-date by pulling the latest changes from a Git repository and applying them at regular intervals.

## ➤ Functions

### Install Default Packages

Installs a set of essential packages to ensure the system has the necessary tools and utilities:

- `libsasl2-modules`: Provides SASL authentication modules.
- [mailutils](https://mailutils.org/): A collection of mail-related utilities.
- [micro](https://micro-editor.github.io/): A modern and intuitive terminal-based text editor.
- [cron](https://wiki.debian.org/cron): A time-based job scheduler.
- [sudo](https://www.sudo.ws/): Allows a permitted user to execute a command as the superuser or another user.
- [fastfetch](https://github.com/fastfetch-cli/fastfetch): A fast and aesthetic system information tool.
- [unattended-upgrades](https://wiki.debian.org/UnattendedUpgrades): Automatically installs security upgrades.
- [pipx](https://pipx.pypa.io/stable/): Installs and runs Python applications in isolated environments.
- [glances](https://github.com/nicolargo/glances): A cross-platform monitoring tool.
- [iperf3](https://iperf.fr/): A tool for active measurements of the maximum achievable bandwidth on IP networks.

### Create Default User

Creates a user named `michel` with a predefined password to ensure a consistent user environment.

### Configure Default Terminal Environment

Copies `.bashrc` and `.bash_aliases` files to the localhost to set up a customized terminal environment with useful aliases and configurations.

### Install and Configure [Tmux](https://github.com/tmux/tmux)

Installs Tmux, a terminal multiplexer, and configures it with a custom configuration file and plugins.

### Install and Configure Docker with Docker Compose

Installs Docker and Docker Compose, allowing for easy container management and orchestration.

### Set up Unattended Upgrades

Configures the system to automatically install OS updates, including ProxMox and Docker updates, ensuring the system remains secure and up-to-date without manual intervention.

### Set up Email Notifications via [Postfix](https://www.postfix.org/)

Configures Postfix to send notifications to Pushover via email, enabling real-time alerts for system events and issues.

### Enable Regular Ansible Syncs via Cron

Sets up a cron job to run the Ansible pull command every 6 hours. This ensures that the system configuration is regularly updated by pulling the latest changes from the Git repository.

### Install and Enable Tailscale with SSH

Installs Tailscale, a zero-config VPN, and configures it to allow SSH access, providing secure remote access to the system. Authentication uses a vaulted OAuth client secret and the `ansible` tag; configure that tag in the tailnet ACL and replace the vaulted value in `tasks/deploy_tailscale.yml` with the OAuth client secret.

Hosts run userspace networking by default. `tailscale_hosts` in the same file overrides this per host (lowercase hostname): `userspace: false` for kernel mode, `accept_routes`, `accept_dns`, and `routes` to advertise as a subnet router (approve them in the admin console). Tailscale DNS (`accept_dns`) and accepted routes are off on every host unless overridden, so internal name resolution and traffic stay on the local network and resolvers.

### Mount CIFS Share

Mounts a CIFS (SMB) share to the system, allowing access to network file shares.

### Install Glances with All Modules via Pipx

Installs Glances and all its modules using Pipx and enables the Glances webserver, providing a comprehensive monitoring solution accessible via a web interface.

### Install node_exporter

Installs the Debian `prometheus-node-exporter` package and allows tcp 9100 only from the Metrics server (192.168.99.4) so Prometheus can scrape every host.

### Install cAdvisor

Runs a cAdvisor container (port 9338) so Prometheus can scrape per-container CPU, memory and network metrics from every Docker host.

### Install Grafana Alloy

Runs an Alloy container (metrics on port 9340) that reads every container's logs through the Docker API, plus the host's journald logs, and ships them to Loki on the Metrics LXC (`metrics-backend.katoteros.org:3100`). Containers don't depend on Loki: if it is down, Alloy keeps retrying and the containers are unaffected.

## ➤ Requirements

- [Ansible Core 2.18 or newer](https://www.ansible.com/) (required by `artis3n.tailscale`)
- [Git](https://git-scm.com/)
- Ansible collections listed in `requirements.yml` are installed during playbook execution.

## ➤ Usage

Bootstrap a new host (as root). The collections must be installed **before** the first run: Ansible only
discovers collections at startup, so the `artis3n.tailscale` role is not found if it is installed mid-run.

```sh
apt-get update && apt-get install -y ansible git
curl -fsSL -o /tmp/requirements.yml https://raw.githubusercontent.com/MichelfrancisBustillos/ansible_pull/main/requirements.yml
ansible-galaxy collection install -r /tmp/requirements.yml
ansible-pull -U https://github.com/MichelfrancisBustillos/ansible_pull.git -C main --vault-password-file /path/to/.vault_pass.txt
```

After the first run, a cron job repeats the pull every 6 hours.

## ➤ Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your changes.

## ➤ License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
