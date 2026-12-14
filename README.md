# ansible

## building two ubuntu images with python3

  docker build -t ubuntu-py1 .

  docker build -t ubuntu-py2 .

## then running the two containers in background

  docker run -dit --name ubuntu-py1 ubuntu-py1
  
  docker run -dit --name ubuntu-py2 ubuntu-py2

# Verify both containers are running

  docker ps

  or

  docker ps -a


# Installing Ansible in Codespace with community.docker collection
  
  sudo apt-get update && sudo apt-get install -y ansible

  ansible-galaxy collection install community.docker


# Test Ansible connecitivity to both containers

  ansible all -m ping

    This should output the following.

    "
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

    "

## Added the chmod 755 . fix so anyone cloning the repo in GitHub Codespaces does not the word-writable warning.

