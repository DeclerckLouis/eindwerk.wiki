# RoadMap
The roadmap is a collection of tasks and milestones that need to be completed in order to reach the final goal of the project.  
Roadmap milestones can be tracked via the issues on the [GitHub repository](https://github.com/declercklouis/eindwerk/issues).  
```mermaid
gantt
dateFormat  DD-MM-YYYY
title Roadmap

section Research
Research                    :active,  research,   17-03-2024, 27-05-2024

section NetBox
Installation Netbox         :done,    nb_inst,    19-03-2024, 1d 
Inventory NetBox            :active,  nb_inv,     19-03-2024, 27-05-2024
Dynamic Ansible Inventory   :done,    nb_dyn_inv, 20-03-2024, 2d
NetBox Webhook Triggers     :active,  nb_webhook, 27-03-2024, 30-05-2024
```


## Actual TODO's
- [ ] Add a secret (HMAC) to the webhook for added integrity of the received webhook data. [See EDA Rulebooks](https://github.com/DeclerckLouis/eindwerk/tree/main/ansible/eda_rulebooks/netbox_catcher/README.md)
- [ ] A little script to make IP config for VM's easier in NetBox
- [ ] Add a custom field to NetBox for a "secondary" cluster? (i.e. a kubernetes cluster on the proxmox cluster?)
- [ ] Lookup "chaos engineering" and write some scripts to test the self-healing capabilities of the infrastructure



## Current Goals
### NetBox  
- [x] NetBox installation  
- [ ] NetBox inventory (up to date)
- [x] Dynamic Ansible inventory
- [x] NetBox webhook triggers

### Event-Driven Ansible
- [x] Event-Driven Ansible setup
- [x] Event-driven Ansible triggers from NetBox
- [ ] Event-driven Ansible triggers from Zabbix 
- [ ] Event-driven Ansible triggers based on NetBox tags

### ProxMox
- [x] ProxMox cluster setup
- [x] ProxMox cluster monitoring -> zabbix
- [x] ProxMox VM templates -> packer
- [x] ProxMox VM deployment -> terraform
- [x] ProxMox VM configuration -> ansible
- [x]  Dynamic Node selection for ProxMox VM deployment -> done using a little python script

## Future Goals
- Implement a nice dashboard for the infrastructure monitoring ([Grafana](https://grafana.com/))
- Get some sort of dashboard for pipeline status (such as [homepage](https://gethomepage.dev/latest/)?)
- Implement a CI/CD pipeline for the infrastructure code
- Implement Event-Driven Ansible triggers that act as a "self-healing" mechanism for the infrastructure
- Implement kubernetes for the infrastructure
  - DNS, Loadbalancing, etc.
  - Implement a kubernetes dashboard
  - Argocd for kubernetes deployments