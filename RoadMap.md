# RoadMap
The roadmap is a collection of tasks and milestones that need to be completed in order to reach the final goal of the project.  
Roadmap milestones can be tracked via the issues on the [GitHub repository](https://github.com/declercklouis/eindwerk/issues).  

## Actual TODO's
- [ ] Add a secret (HMAC) to the webhook for added integrity of the received webhook data. [See EDA Rulebooks](https://github.com/DeclerckLouis/eindwerk/tree/main/ansible/eda_rulebooks/netbox_catcher/README.md)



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