## NOTE 
Sample NFS Automation Ansible Project 

```yaml
    - name: Persist Mount even server restarted 
      mount: 
        src: "{{nfs_server.ip}}:{{nfs_server.mount_path}}"
        path: "{{nfs_client.mount_path}}"
        fstype: nfs 
        opts: defaults,_netdev #?
        state: present  
```
- What is `opts: defaults, _netdev`?
1. `defaults`
Tells Linux to use the default mount options.

For example, `default` options generally include:
- rw – Mount with read and write permissions.
- suid – Allow set-user-ID and set-group-ID bits.
- dev – Interpret character and block special devices.
- exec – Allow execution of binaries.
- auto – Mount automatically during boot.
- nouser – Only root can mount.
- async – Perform filesystem I/O asynchronously.
2. `_netdev`
This is particularly important for NFS.

It tells Linux:

"This filesystem requires network connectivity before it can be mounted."

For example, when your NFS client machine restarts:
1. Linux starts booting.
2. Network services initialize.
3. Linux recognizes that the NFS mount requires a network.
4. Linux attempts to mount the NFS shared directory after network initialization.
Without `_netdev`, the system might attempt to mount the NFS filesystem before network connectivity is ready, potentially causing boot delays or mount failures.


```
ansible-playbook playbooks/nfs-server.yaml 
ansible-playbook playbooks/nfs-client.yaml 
ansible-playbook playbooks/nfs-main.yaml # Both server , client 
-vvv
```


- Installing more module from galaxy 

```bash
ansible-galaxy collection install community.docker
```
