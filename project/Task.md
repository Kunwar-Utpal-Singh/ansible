# Assignment 1: Setup Ansible Cluster and Install Packages
## Tasks:
1.Setup Ansible cluster with 3 nodes (Master, Slave1, Slave2)
2.Install Java on Slave1
3.Install MySQL Server on Slave2

## Steps:
### 1.Create and rename instances:
```hcl
m, s1, s2
```
## 2.Update system and install Ansible:
```hcl
sudo apt update
sudo nano a.sh
# Add Ansible installation script from documentation
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible-y
bash a.sh
```
## 3.Setup SSH connection:
```hcl
cd ~/.ssh
ssh-keygen
cat id_rsa.
```
Copy the key and paste into ~/.ssh/authorized_keys on each slave node.

## 4.Add Slave IPs to inventory file:
```hcl
cd /etc/ansible
sudo nano hosts
[slave-1]
<private_ip_slave1>

[slave-2]
<private_ip_slave2>
```
## 5.Ping all nodes:
ansible -m ping all

## 6.Create Playbook:
sudo nano play1.yaml
```hcl
---
- name: Install Java on Slave 1
  hosts: slave-1
  become: true
  tasks:
    - name: Installing Java
      apt: name=openjdk-17-jdk state=latest

- name: Install MySQL on Slave 2
  hosts: slave-2
  become: true
  tasks:
    - name: Installing MySQL
      apt: name=mysql-server state=latest

```
## 7.Run Playbook:
```hcl
ansible-playbook play1.yaml --syntax-check  
ansible-playbook play1.yaml
```
## 8.Verify Installation:
java --version
mysql --version












