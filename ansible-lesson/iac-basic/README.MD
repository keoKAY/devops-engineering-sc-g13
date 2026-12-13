## NOTE for working with GCP Instance 
Project structure 
```bash
.
├── README.MD
├── ansible.cfg
├── inventory.ini
├── playbooks
│   ├── create-gcp-instance.yaml
│   ├── destroy-gcp-instance.yaml
│   └── gcp_instance.json
└── vars
    └── credential.yaml

3 directories, 7 files

```
- Inside `vars/credential.yaml`
```yaml 
google_project_id: your-google-cloud-project-id
ssh_public_key_path: public-key-path(~/.ssh/filename.pub)
agent_user: kk # remote user 
adc_file: ~/.config/gcloud/application_default_credentials.json
```

* To request for the ADC(Application Default Credential ) file 
```bash 
gcloud auth application-default login 
```
> Machine that are not GCP instance , you will need to install gcloud first. 
- Copy the link to google account to get the code and paste the code in vscode terminal 
