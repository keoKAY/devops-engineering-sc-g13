## NOTE FOR ANSIBLE 
Date: 5-Dec-2026 
![ansible-breakdown](image.png)


```bash 
ssh kk@34.87.19.250
ssh-keygen 
ssh-keygen -R 34.87.19.250

# ansible command 
# to test if we can use ansible to instruct the host machine 
# -m = module
cd basic 
# adhoc command
ansible -i inventory.ini worker1 -m ping
ansible -i inventory.ini worker1 -m command -a "uptime"
ansible -i inventory.ini worker1 -m apt -a "name=nginx state=present"

ansible-playbook -i inventory.ini playbooks/basic-playbook.yaml
``` 