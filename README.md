This Ansible playbook is designed to implement persistence mechanisms in Cedarville
University's CCDC cyber range. 

It takes heavy inspiration from RedefiningReality's MWCCDC-Defender-Toolkit Ansible playbook.

The goal of this playbook is to give students an opportunity to practice threat hunting and incident response. 

Over time, I hope additional contributors will help make this playbook more comprehensive. My goal is to implement these persistence mechanisms: 
- reverse shells
- Tailscale
- rootkits
- fileless malware
- cron jobs
- startup scripts
- and more as I find the time to add to the list.
# Deployment
First, install Ansible like so: 
```
sudo apt install python3-pip
pipx ensurepath
pipx install ansible
pipx inject ansible pywinrm
```

Next, install Ansible collections and roles: 
```
ansible-galaxy collection install ansible.windows community.windows
ansible-galaxy role install netpenguins.ludus_sliver
```

Make sure the IP addresses in your host file are accurate.

If you would like to validate connectivity to the hosts, you can do this: 
```
ansible linux -m ping
ansible windows -m win_ping
```

Finally, run the playbook: 
```
ansible-playbook main.yml
```