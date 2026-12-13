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

# Define machine spec
machine_specs:
  large:
    machine_type: "e2-standard-2"
    zone: "asia-southeast1-a"
    disk_size: 45
    disk_type: "pd-standard" # we have hdd(pd-standard) , ssd( pd-ssd)
  medium:
    machine_type: "e2-medium"
    zone: "asia-southeast2-b"
    disk_size: 45
    disk_type: "pd-standard"

ubuntu_specs:
  v22:
    image: "projects/ubuntu-os-cloud/global/images/family/ubuntu-2204-lts"
  v24:
    image: "projects/ubuntu-os-cloud/global/images/family/ubuntu-2404-lts-amd64"
machines_info:
  - name: "master02"
    machine_type: "{{ machine_specs.large.machine_type }}"
    image: "{{ ubuntu_specs.v24.image }}"
    zone: "{{ machine_specs.large.zone }}"
    disk_size: "{{ machine_specs.large.disk_size }}"
    disk_type: "{{ machine_specs.large.disk_type }}"
  - name: "master03"
    machine_type: "{{ machine_specs.large.machine_type }}"
    image: "{{ ubuntu_specs.v24.image }}"
    zone: "{{ machine_specs.large.zone }}"
    #zone: "asia-east2-b"
    disk_size: "{{ machine_specs.large.disk_size }}"
    disk_type: "{{ machine_specs.large.disk_type }}"
  - name: "worker02"
    machine_type: "{{ machine_specs.medium.machine_type }}"
    image: "{{ ubuntu_specs.v24.image }}"
    #zone: "asia-east2-a" # Hongkon zone 
    zone: "{{ machine_specs.medium.zone }}"
    disk_size: "{{ machine_specs.medium.disk_size }}"
    disk_type: "{{ machine_specs.medium.disk_type }}"
  - name: "worker03"
    image: "{{ ubuntu_specs.v24.image }}"
    machine_type: "{{ machine_specs.medium.machine_type }}"
    zone: "{{ machine_specs.medium.zone }}"
    #zone: "asia-east2-a" # Hongkong instance
    disk_size: "{{ machine_specs.medium.disk_size }}"
    disk_type: "{{ machine_specs.medium.disk_type }}"
```

* To request for the ADC(Application Default Credential ) file 
```bash 
gcloud auth application-default login 
```
> Machine that are not GCP instance , you will need to install gcloud first. 
- Copy the link to google account to get the code and paste the code in vscode terminal 
