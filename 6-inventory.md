Inventory file is like a map that tell Controle Node which machine it can manage.
What inventory file does:
- Define Manage Node(Also called host)
- Groups host into the category for easier task targeting.
- Provide connection details like IpAddress and SSH username.

With the help of Inventory ansible knows who all are the Target machine.


Command for open the inventory file is 
cd /etc//ansible/
cat hosts
cd /etc//ansible/hosts
[webservers]
alpha.example.org
beta.example.org
192.168.1.100
192.168.1.110

[dbservers]

db01.intranet.mydomain.net
db02.intranet.mydomain.net
10.25.1.56
10.25.1.57

[Debian]
alpha.example.org
beta.example.org

[openSUSE]
green.example.com
blue.example.com

Open the inventory file with commond "vi sudo /etc//ansible/hosts" and past the ip address of the managed node under a group with name webserver(you can choose any name)
save it then check if file updated or not with commond: cat /etc//ansible/hosts




