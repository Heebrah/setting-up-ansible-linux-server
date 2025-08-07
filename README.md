Here’s a concise and practical guide on **"Setting Up Ansible on a Linux Server"**, tailored for real-world usage:

---

## 🛠️ Setting Up Ansible on a Linux Server

Ansible is a powerful open-source automation tool used for configuration management, application deployment, and orchestration. It's agentless and uses SSH to manage remote systems.

---

### ✅ **1. Prerequisites**

* A control node (where Ansible is installed) — typically a Linux server (e.g. Ubuntu or CentOS).
* One or more managed nodes (remote Linux machines).
* SSH access to all managed nodes.
* Python 3.x installed on the control node.

---

### 📦 **2. Installing Ansible on the Control Node**

#### **Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install ansible -y
```

#### **CentOS / RHEL / Fedora:**

```bash
sudo dnf install epel-release -y
sudo dnf install ansible -y
```

#### **Verify Installation:**

```bash
ansible --version
```

---

### 🔑 **3. Set Up SSH Access to Managed Nodes**

Ansible uses SSH to connect to remote servers. You need passwordless SSH access from the control node.

#### **Generate SSH Key (if not already):**

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

#### **Copy Public Key to Each Managed Node:**

```bash
ssh-copy-id user@managed_node_ip
```

Test it:

```bash
ssh user@managed_node_ip
```

You should connect without a password prompt.

---

### 📁 **4. Configure Ansible Inventory**

Create or edit the inventory file (default is `/etc/ansible/hosts` or a custom file).

#### **Example:**

```ini
[webservers]
192.168.1.10 ansible_user=ubuntu
192.168.1.11 ansible_user=ubuntu

[dbservers]
192.168.1.20 ansible_user=ubuntu
```

You can also use `ansible.cfg` to define a custom inventory location.

---

### 🚀 **5. Test Ansible Connectivity**

Run a ping test:

```bash
ansible all -m ping -i inventory_file
```

Output should show "pong" from each server.

---

### 📜 **6. Running Your First Playbook**

Create a playbook file (e.g., `setup.yml`):

```yaml
- name: Install NGINX on webservers
  hosts: webservers
  become: yes
  tasks:
    - name: Ensure NGINX is installed
      apt:
        name: nginx
        state: present
      when: ansible_os_family == "Debian"
```

Run the playbook:

```bash
ansible-playbook -i inventory_file setup.yml
```

---

### 🔐 **7. Tips for Security and Best Practice**

* Use an unprivileged user with `sudo` access for SSH.
* Protect your SSH private key with a passphrase.
* Use Ansible Vault to encrypt sensitive variables.
* Group hosts logically in your inventory.

---

## ✅ Summary

| Step | Action                            |
| ---- | --------------------------------- |
| 1    | Install Ansible on control node   |
| 2    | Set up SSH key authentication     |
| 3    | Define managed nodes in inventory |
| 4    | Test connectivity                 |
| 5    | Create and run playbooks          |

## Project on Setting Up Ansible on Ubuntu
1. First start by updating our terminal
![caption](/img/1.sudo-update.jpg)

2. Install ansible on the terminal using
```
sudo apt install ansible -y
```
![caption](/img/2.install-ansible.jpg)

3. check the version to confirm ansible is installed
```
ansible --version

```
![caption](/img/3.ansible-version.jpg)

4. configuring an ssh key-base authentication
- This allows an ssh login without requiring a password
### steps to create an SSh-key based authentication
- on the control node ie the server which is use to target other server
```
ssh-keygen -t rsa
```
![caption](/img/4.ssh-keygen.jpg)
- Go to id_rsa.pub located in our .ssh folder
```
cat ~/.ssh/id_rsa.pub
```
copy the 
![caption](/img/12.authorize-key.jpg)

- Go to the target server and past the copied id_rsa.pub into it's own authorized key and deleting it's own ssh authorized key
```
nano ~/.ssh/autorized_keys
```

![caption](/img/8.nano-authorize-key.jpg)

- use command 
```
chmod 700 ~/.ssh

```
to give full permission to the ssh

![caption](/img/9.chmod-ssh.jpg)

- and use command 
```
chmod 600 ~/.ssh/autorized_keys
```
to allow read and write permission for the authorized key on the target server

![caption](/img/10.chmod-public-key.jpg)

- Now you can connect to the target server passwordlessly

![caption](/img/13.connected-without-password.jpg)


## Creating an anisble file to target the target server
- make a directory and cd into it
```
mkdir ansible
cd ansible
```
![caption](/img/18.make-dir-ansible.jpg)
- create a file in ansible format
```
nano inventory.ini
```
![caption](/img/19nano-inventory.jpg)
- add this script below
```
[ansible server]
target1 ansible_host=<ip address of the target> ansible_user=<username>
```
![caption](/img/17.target-server-details.jpg)

## Test
- ping ansible with the command
```
ansible -i inventory.ini linu_server -m ping
```
if this shows successful like the image below. 
![caption](/img/14.ping-ansible.jpg)


- Run a command to check the uptime of the target machine
![caption](/img/15.uptime.jpg)
```
ansible -i inventory.ini linux_servers -m command -a "uptime"

```

- Run a command to check disk usage
```
ansible -i inventory.ini linux_servers -m shell -a "df -h"


```