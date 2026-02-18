<!--
SPDX-FileCopyrightText: 2020 - 2024 MDAD project contributors
SPDX-FileCopyrightText: 2020 - 2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 - 2025 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Cap Standalone

This is an [Ansible](https://www.ansible.com/) role which installs [Cap Standalone](https://capjs.js.org/guide/standalone/) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Cap Standalone is a self-hosted version of Cap's backend.

See the project's [documentation](https://capjs.js.org/guide/standalone/) to learn what Cap Standalone does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Cap Standalone with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# cap                                                                  #
#                                                                      #
########################################################################

cap_enabled: true

########################################################################
#                                                                      #
# /cap                                                                 #
#                                                                      #
########################################################################
```

### Set the hostname

To enable Cap Standalone you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
cap_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

### Set a password for the admin dashboard

You also need to set a password for the admin dashboard by adding the following configuration to your `vars.yml` file:

```yaml
cap_environment_variables_admin_key: YOUR_ADMIN_PASSWORD_HERE
```

Replace `YOUR_ADMIN_PASSWORD_HERE` with your own value.

### Configuring header for rate-limit

The role sets `x-forwarded-for` to the `RATELIMIT_IP_HEADER` environment variable. You might want to change it if the instance is hosted behind CloudFlare. See [this section](https://capjs.js.org/guide/standalone/options.html#rate-limiting) on the documentation for details.

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `cap_environment_variables_additional_variables` variable

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Cap Standalone becomes available at the specified hostname like `https://example.com`.

To get started, open the URL on the browser, log in to the Cap Standalone dashboard with the administrator's password, and create keys for your service to interact with its API.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu cap` (or how you/your playbook named the service, e.g. `mash-cap`).
