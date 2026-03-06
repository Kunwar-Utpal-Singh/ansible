1️⃣ Open Two WSL Ubuntu Terminals

Open two Ubuntu terminals.

Rename them so it is easy to understand.

Terminal 1 (Control Node)

export PS1="ControlNode $ "

Terminal 2 (Managed Node)

export PS1="ManagedNode $ "
2️⃣ Install Ansible on Control Node

Run this only in Control Node terminal.

sudo apt update
sudo apt install ansible -y

Check installation:

ansible --version
3️⃣ Install SSH Server on Managed Node

On the Managed Node terminal run:

sudo apt update
sudo apt install openssh-server -y

Start SSH service:

sudo service ssh start

Check status:

sudo service ssh status
4️⃣ Find Managed Node IP Address

On the Managed Node terminal run:

ip a

Look for something like:

inet 172.31.xx.xx

Example:

172.31.12.37

This will be the Target Machine IP.

⚠️ If both terminals show the same IP, don't worry — because they are the same WSL machine. We will use localhost.

5️⃣ Create SSH Key on Control Node

Run on Control Node:

ssh-keygen

Press Enter 3 times.

This will create:

~/.ssh/id_rsa
~/.ssh/id_rsa.pub
6️⃣ Copy SSH Key to Managed Node

Run from Control Node:

ssh-copy-id localhost

or

ssh-copy-id hp@localhost

Enter the password of the managed node user.

7️⃣ Test SSH Connection

From Control Node run:

ssh localhost

If login happens without password, SSH setup is successful.

Example:

ControlNode $ ssh localhost
ManagedNode $
8️⃣ Create Ansible Inventory File

On Control Node:

mkdir ansible-project
cd ansible-project

Create inventory file:

nano inventory

Add:

[servers]
localhost ansible_connection=ssh ansible_user=hp

Save file.

9️⃣ Test Ansible Connection

Run:

ansible -i inventory servers -m ping

Expected output:

localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

✅ This means Control Node successfully connected to Managed Node.


------------------------------------------------------------------------


Check if Key pair has been created or not.
✅ Step 1: Go to the .ssh directory

Run this on your Control Node terminal:

cd ~/.ssh
✅ Step 2: List the files

Now run:

ls

You should see something like:

id_rsa
id_rsa.pub
known_hosts
Meaning of these files
File	Meaning
id_rsa	Private key (keep secret)
id_rsa.pub	Public key (shared with managed nodes)
known_hosts	Stores SSH server fingerprints
✅ Step 3: Confirm the public key

Run:

cat ~/.ssh/id_rsa.pub

Example output:

ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDGzS/3sPZqoFI7vt4X5YcFlhL0OqHE... hp@DESKTOP

If you see something like this, the SSH key is successfully created.