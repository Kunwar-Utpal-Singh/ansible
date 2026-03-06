Playbook is nothing but the YAML file that cintains the multiple file.
Playbooks are usable.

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



```hcl
DevOps Engineer
       │
       │ Run Playbook
       ▼
Control Node
 (Ansible)
       │
       │ SSH
       ▼
Target Servers
(Server1, Server2, Server3)
```


```hcl
- name : Install Nginx on Target Server
  hosts : webserver
  become : yes

  task:
    name : instal nginx
    apt:
      name: nginx
      state: present

   task:
     name: start nginx
     service:
       name : nginx 
       state: started  
```       

  





 

