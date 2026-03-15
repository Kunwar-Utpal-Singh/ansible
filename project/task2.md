# Assignment 2: Execute Custom Script on All Hosts
  Tasks:
  1.Create a script to add text to /tmp/1.txt
  2.Execute the script using Ansible on all hosts

# Steps:
## 1.Create Script:
```hcl
sudo nano script1.sh
echo "This text has been added by custom script" > /tmp/1.txt
```
## 2.Create Playbook:
```hcl
sudo nano play2.yaml
---
- name: Execute script on slaves
  hosts: slave-1, slave-2
  become: true
  tasks:
    - name: Running custom script
      script: script1.sh
```

## 3.Run Playbook:
```hcl
ansible-playbook play2.yaml --syntax-check
ansible-playbook play2.yaml
```
## Verify Output:
```hcl
cat /tmp/1.txt
```




