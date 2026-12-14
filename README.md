# Ansible

## Building two Ubuntu images with Python 3

```bash
docker build -t ubuntu-py1 .
docker build -t ubuntu-py2 .
```

## Running the two containers in the background

```bash
docker run -dit --name ubuntu-py1 ubuntu-py1
docker run -dit --name ubuntu-py2 ubuntu-py2
```

## Verify both containers are running

```bash
docker ps
```

or:

```bash
docker ps -a
```

## Installing Ansible in Codespace with `community.docker` collection

```bash
sudo apt-get update && sudo apt-get install -y ansible
ansible-galaxy collection install community.docker
```

## Fix GitHub Codespaces folder permissions

Run `chmod 755 .` so anyone cloning the repo in GitHub Codespaces does not hit the world-writable warning (which causes Ansible to ignore `ansible.cfg`):

```bash
chmod 755 .
```

## Test Ansible connectivity to both containers

```bash
ansible all -m ping
```

This should output the following:

```text
ubuntu-py1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
ubuntu-py2 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

## Run the playbook to install PHP

```bash
ansible-playbook playbooks/install-php.yml
```

Verify PHP is installed in both containers:

```bash
docker exec ubuntu-py1 php -v
docker exec ubuntu-py2 php -v
```