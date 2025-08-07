# Automate Node.js Application Deployment

## Project Overview

This project automates the deployment of a Node.js application to a remote server on DigitalOcean using Ansible. It demonstrates a complete configuration management workflow by provisioning the necessary dependencies, creating a dedicated Linux user, and launching the application in a streamlined, repeatable, and scalable fashion.

---

## Technologies Used

- **Ansible**: for configuration management and automation
- **Node.js & npm**: JavaScript runtime and package manager
- **Linux (Ubuntu)**: target OS environment on DigitalOcean
- **DigitalOcean**: infrastructure provider hosting the server

---

## Project Steps

### 1. Create a New Droplet on DigitalOcean

- **Authentication**: SSH Key was used
- **IP Address**: Example used: `157.230.217.74`

### 2. Write the Ansible Inventory File (`hosts`)

```ini
157.230.217.74 ansible_ssh_private_key_file=~/.ssh/id_ed25519 ansible_user=root
```

### 3. Configure `ansible.cfg`

```ini
[defaults]
host_key_checking = False
```

### 4. Create the Ansible Playbook (`deploy-node.yaml`)

```yaml
---
- name: Install node and npm
  hosts: 157.230.217.74
  tasks:
    - name: Update apt repo and cache
      apt: update_cache=yes force_apt_get=yes cache_valid_time=3600
    - name: Install node.js and npm
      apt:
        pkg:
          - nodejs
          - npm

- name: Create new linux user for node app
  hosts: 157.230.217.74
  tasks:
    - name: Create linux user
      user:
        name: nodejs
        comment: Node User
        group: admin

- name: Deploy nodejs app
  hosts: 157.230.217.74
  become: True
  become_user: nodejs
  tasks:
    - name: Unpack the nodejs file
      unarchive:
        src: /Users/stevenlaskin/ansible/nodejs-app/nodejs-app-1.0.0.tgz
        dest: /home/nodejs
    - name: Install dependencies
      npm:
        path: /home/nodejs/package
    - name: Start the application
      command:
        chdir: /home/nodejs/package/app
        cmd: node server
      async: 1000
      poll: 0
    - name: Ensure app is running
      shell: ps aux | grep node
      register: app_status
    - debug: msg={{app_status.stdout_lines}}
```

---

## Key Commands Executed

```bash
ansible-playbook -i hosts deploy-node.yaml
```

### Example Output

```
PLAY [Deploy nodejs app] ***********************************************************************************************
...
TASK [Start the application] ******************************************************************************************
changed: [157.230.217.74]

TASK [Ensure app is running] *******************************************************************************************
changed: [157.230.217.74]

TASK [debug] ***********************************************************************************************************
ok: [157.230.217.74] => {
    "msg": [
        "nodejs     43714 32.7  6.6 1055324 65548 ?       Sl   18:21   0:00 node server",
        ...
    ]
}
```

---

## Lesson Summary from Nana

- **Commands are executed on remote hosts defined in inventory**
- **Return values** of modules can be registered into variables
- `debug` is useful for printing output during playbook runs
- `command` and `shell` modules are **not idempotent**
- `become` and `become_user` allow privilege escalation (e.g., switching from root to app user)
- Always use **registered variables** to debug and validate execution results

---

## Final Notes

- This playbook demonstrates how to automate an entire Node.js deployment pipeline using Ansible.
- It can be adapted to work with other applications by changing the source archive and deployment paths.
- Node process was verified to be running as shown in the debug step using `ps aux | grep node`.

---

## Author

**Steven Laskin**
GitHub: [@shlaskin101](https://github.com/shlaskin101)
