Ansible does NOT require an agent on managed nodes. It connects using key based SSH authentication Using IPaddress

```hcl
                    +-----------------------+
                    |      Master Node      |
                    |   (Control Node)      |
                    |-----------------------|
                    |  Ansible Installed    |
                    |  Inventory File       |
                    |  Playbooks            |
                    |                       |
                    |  Public IP: 172.30.196.174/20
                    +-----------+-----------+
                                |
                                |  SSH (Port 22)
                                |
        ---------------------------------------------------
        |                         |                        |
+-------------------+   +-------------------+   +-------------------+
|    Target Node 1  |   |    Target Node 2  |   |    Target Node 3  |
|   (Managed Node)  |   |   (Managed Node)  |   |   (Managed Node)  |
|-------------------|   |-------------------|   |-------------------|
| Python Installed  |   | Python Installed  |   | Python Installed  |
| SSH Access        |   | SSH Access        |   | SSH Access        |
|                   |   |                   |   |                   |
| Public IP:        |   | Public IP:        |   | Public IP:        |
|172.30.196.174/20      |172.30.196.174/20  |   | 172.30.196.174/20 |
+-------------------+   +-------------------+   +-------------------+
```
NOTE: When you need to connect the one computer shell or terminal to the other computer shell or terminal then we use SSH , and for authentication the SSH connectivity we need to use the key(pair of public key and private key)

After installing the Ansible wee need to update our host file.

/etc/ansible/hosts

and run : cat /etc/ansible/hosts 
sometime during the installation your  host file may be not created so you need to creat the host file
sudo mkdir /etc/ansible

Then enter the target machine public ip in the master machine like:
 ansible all --list-hosts
  hosts (3):
    target-ansible-1
    target-ansible-2
    target-ansible-3



For checking the SSH connectivity between Control Node to the Managed node 
ansible -m ping webserver 