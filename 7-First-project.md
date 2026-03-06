# Lets create a user with name Utpal and Pasword 1234 on Control node and check if the id is showing in managed note.
Open the inventory file with commond "vi sudo /etc//ansible/hosts" and past the ip address of the managed node under a group with name webserver(you can choose any name)
save it then check if file updated or not with commond: cat /etc//ansible/hosts

Run commond on Controle Node:
 ansible -m user -a "name=utpal password=1234" webserver

after running the commond it may be show some error related to user login.
Because for any changes you have to became the Root user so run this commond:
 ansible -m user -a "name=utpal password=1234" webserver --become
if you already logged in as a user then its fine otherwise it will again show error then run this commond:

 ansible -m user -a "name=utpal password=1234" webserver --become --ask-become-pass
Then enter your password and press enter. And you will be see something like this:
```hcl
172.30.196.174 | CHANGED => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": true,
    "comment": "",
    "create_home": true,
    "group": 1002,
    "home": "/home/utpal",
    "name": "utpal",
    "password": "NOT_LOGGING_PASSWORD",
    "shell": "/bin/sh",
    "state": "present",
    "system": false,
    "uid": 
```    

now go to the managed node and run:
id utpal
you will something like this:
uid=1001(utpal) gid=1002(utpal) groups=1002(utpal)

