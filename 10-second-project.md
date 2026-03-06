
In Controle node
mkdir my-playbook
cd my-playbook
vi install apache.yaml
```hcl
- name: Install Apache on target servers
  hosts: webservers
  become: yes

  tasks:
    - name: Install Apache package
      apt:
        name: apache2
        state: present

    - name: Start Apache service
      service:
        name: apache2
        state: started

```        

Run :
ansible-playbook install_nginx.yaml
If above commond got error because it installing as a root use then run:
ansible-playbook -K install_nginx.yaml

Now go to the Target maachine and run commond:
systemctl status nginx

