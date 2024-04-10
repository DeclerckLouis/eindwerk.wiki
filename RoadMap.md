# RoadMap
The roadmap is a collection of tasks and milestones that need to be completed in order to reach the final goal of the project.  
Roadmap milestones can be tracked via the issues on the [GitHub repository](https://github.com/declercklouis/eindwerk/issues).  
```mermaid
gantt
    title Roadmap
    dateFormat  YYYY-MM-DD
    section NetBox
    NetBox installation                                 :done, des1, 2024-03-17, 1d
    NetBox inventory                                    :done, des2, after des1, 3d
    <!-- Dynamic Ansible inventory                           :done, des3, after des2, 2021-03-01, 2021-03-01
    NetBox webhook triggers                             :done, des4, after des3, 2021-03-01, 2021-03-01
    section Event-Driven Ansible
    Event-Driven Ansible setup                          :done, des5, 2021-03-01, 2021-03-01
    Event-driven Ansible triggers from NetBox           :done, des6, after des5, 2021-03-01, 2021-03-01
    Event-driven Ansible triggers from Zabbix           :active, des7, after des6, 2021-03-01, 2021-03-01
    Event-driven Ansible triggers based on NetBox tags  :active, des8, after des7, 2021-03-01, 2021-03-01
    section ProxMox
    ProxMox cluster setup                               :done, des9, 2021-03-01, 2021-03-01
    ProxMox cluster monitoring -> zabbix                :done, des10, after des9, 2021-03-01, 2021-03-01
    ProxMox VM templates -> packer                      :done, des11, after des10, 2021-03-01, 2021-03-01
    ProxMox VM deployment -> terraform                  :done, des12, after des11, 2021-03-01, 2021-03-01
    ProxMox VM configuration -> ansible                 :done, des13, after des12, 2021-03-01, 2021-03-01
    Dynamic Node selection for ProxMox VM deployment    :done, des14, after des13, 2021-03-01, 2021-03-01 -->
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