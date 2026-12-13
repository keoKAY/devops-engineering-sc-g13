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


When working with variables, if you want to encrypt your variable, 
you will need to use the ansible-vault commands

```bash 
ansible-vault create your-file-name.yaml 
ansible-vault encrypt basic.yaml 
# enter password (vault password )
ansible-vault view basic.yaml 
ansible-vault decrypt basic.yaml 


ansible-playboook playbook.yaml --ask-vault-pass
# you will need to enter the password
ansible-playbook playbooks/demo-vault.yaml
 --vault-password-file vault-pass.txt 

# password will be read from the vault-pass.txt file 
```


### Workign with GOogle cloud modules 
- To get the adc file 
```bash
gcloud auth application-default login 
~/.config/gcloud/application-default-credential.json
```