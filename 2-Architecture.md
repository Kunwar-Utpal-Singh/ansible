# Architecture of Ansible.
```hcl
                Control Node
              (Master Machine)  
             (Ansible Installed)
                     |
                     |
                SSH Connection
                     |
     -------------------------------------
     |              |                   |
 Managed Node 1  Managed Node 2   Managed Node 3
   (Server)         (Server)          (Server)
  (Traget or       (Target or       (Target or
    slave            slave             slave
  machine)          machine)          machine)

```   

In Target or Slave Machine you do not need to install anything. But you have to make sure the should be SSH connectivity between the master machine and Target machine.
Because Ansible itself use Python thats why in target machine Python is must.
***Controle node execute the task  by using Playbooks and Managed Nodes is the place where task is executed nad controle by the Controle Node.***
