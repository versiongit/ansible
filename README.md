# ansible

## building to ubuntu images with python3

  docker build -t ubuntu-py1 .

  docker build -t ubuntu-py2 .

## then running the two containers in background

  docker run -dit --name ubuntu-py1 ubuntu-py1
  
  docker run -dit --name ubuntu-py2 ubuntu-py2

# Verify both containers are running

  docker ps

  or

  docker ps --all


# Installing Ansible in Codespace with community.docker collection
  
  sudo apt-get update && sudo apt-get install -y ansible

  ansible-galaxy collection install community.docker


# Test Ansible rach to both containers

  ansible -i inventory.ini all -m ping