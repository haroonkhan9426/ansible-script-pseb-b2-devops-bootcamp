# LEMP + Laravel with Ansible

A small Ansible project that turns a fresh **Ubuntu 24.04** VM into a working
**Laravel** app on **Nginx, MySQL and PHP 8.3** (the LEMP stack).

## What's inside

| File | Ansible concept | What it does |
| --- | --- | --- |
| `ansible.cfg` | Configuration | Project settings: which inventory to use, SSH options |
| `inventory.ini` | **Inventory** | The server(s) to manage, in the group `web` |
| `group_vars/all.yml` | **Variables** | PHP version, app folder, database name, user and password |
| `site.yml` | **Playbook** | The main playbook: runs the five playbooks below in order |
| `playbooks/01-common.yml` | Modules: `apt` | Updates the package list, installs curl, unzip, git |
| `playbooks/02-mysql.yml` | Modules: `apt`, `service`, `mysql_db`, `mysql_user` | Installs MySQL, creates the database and user |
| `playbooks/03-php.yml` | Modules: `apt`, `service` | Installs PHP-FPM, Laravel's PHP extensions and Composer |
| `playbooks/04-nginx.yml` | **Templates, handlers**, `file` | Installs Nginx, writes the site config, reloads Nginx only when it changes |
| `playbooks/templates/laravel.conf.j2` | **Jinja2 template** | The Nginx site config, filled in from the variables |
| `playbooks/05-laravel.yml` | `command` + `creates`, `lineinfile` + **loop**, `register`, `uri` | Creates the Laravel app, connects it to MySQL, runs migrations, checks the home page |
| `requirements.yml` | Collections | The extra collection for the MySQL modules |

## Before you start

1. A control node (your Ubuntu VM or laptop) with Ansible installed:
   `pipx install --include-deps ansible`
2. An Ubuntu 24.04 EC2 instance (`t3.small` or bigger is more comfortable; Composer
   needs memory). Security group: port 22 and port 80 open to **your IP**.
3. The instance's `.pem` key on the control node, with `chmod 400`.

## Run it

```bash
cd ansible-lemp-laravel

# 1. put your server's public IP and key path in inventory.ini
nano inventory.ini

# 2. install the MySQL collection
ansible-galaxy collection install -r requirements.yml

# 3. check Ansible can reach the server
ansible web -m ansible.builtin.ping

# 4. preview, then run
ansible-playbook site.yml --check     # dry run: later steps may report errors, because nothing is installed yet
ansible-playbook site.yml
```

Open `http://YOUR_SERVER_IP/` in a browser: you'll see the Laravel welcome page.

## Try this

- Run `ansible-playbook site.yml` again. Almost every task reports `ok`: that's **idempotency**.
- Change `php_version` or `app_dir` in `group_vars/all.yml` and read where each one is used.
- Run one step only: `ansible-playbook playbooks/04-nginx.yml`.
- Edit `playbooks/templates/laravel.conf.j2` (for example, add `client_max_body_size 10m;`), run again,
  and watch the **Reload Nginx** handler run. Run once more: the handler doesn't run.

## Notes

- `db_password` is plain text to keep the lab simple. In a real project, encrypt it with
  `ansible-vault encrypt_string`.
- The `composer create-project` step downloads Laravel from the internet and takes a few minutes the first time.
