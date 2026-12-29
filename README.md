
# These are our Ansible Roles 
They are used in the infra-schulcloud repo and installed over the Makefile


## Available automation

### Ansible playbooks

| Name | Functionality |
| --- | --- |
| `playbooks/rotate_gitlab_agents.yml` | Rotates GitLab agent tokens using the `gitlab_agent` role. |

### Ansible plugin modules

| Name | Functionality |
| --- | --- |
| `detect_pacemaker_cluster` | Collects facts about an installed Pacemaker cluster. |
| `pcs_auth` | Authenticates or deauthenticates Pacemaker cluster nodes. |
| `pcs_cluster` | Creates or destroys clusters and adds or removes nodes using PCS. |
| `pcs_constraint_colocation` | Creates or removes cluster colocation constraints. |
| `pcs_constraint_location` | Creates or removes cluster location constraints. |
| `pcs_constraint_order` | Creates or removes cluster ordering constraints. |
| `pcs_property` | Sets or unsets cluster and node properties. |
| `pcs_quorum_qdevice` | Configures or removes a cluster quorum device. |
| `pcs_resource` | Creates, updates, or deletes cluster resources. |
| `pcs_resource_defaults` | Sets or unsets resource and resource operation defaults. |
| `pcs_stonith_level` | Creates or removes STONITH fencing levels. |

### Ansible roles

| Name | Functionality |
| --- | --- |
| `add_partition` | Creates, formats, and mounts a disk partition. |
| `autossh_tunnel` | Configures persistent SSH port or socket forwarding with autossh. |
| `awx` | Deploys the AWX operator and AWX on Kubernetes. |
| `backend_ingress` | Deploys a Traefik or NGINX ingress controller for backend services. |
| `basic` | Configures basic server packages, time synchronization, system settings, and Fail2ban. |
| `before_rollout_checks` | Checks rollout scope and prevents unsafe local runs. |
| `bettermarks_proxy` | Deploys proxy instances for Bettermarks. |
| `blackbox_exporter` | Installs Prometheus Blackbox Exporter on Kubernetes. |
| `clamav` | Deploys ClamAV and schedules antivirus scans. |
| `cloudprober` | Deploys Cloudprober monitoring on Kubernetes. |
| `collabora_installation` | Deploys Collabora Online and its Kubernetes ingress. |
| `coturn` | Configures a containerized Coturn server, firewall, and logging. |
| `cronjob_s3_backup` | Deploys Kubernetes cron jobs for S3 backups. |
| `delete_nodepools` | Identifies and deletes Kubernetes node pools. |
| `freeswitch` | Installs and configures FreeSWITCH. |
| `get_ionos_kubeconfig` | Retrieves and configures an IONOS Kubernetes kubeconfig. |
| `gitlab_agent` | Configures GitLab Kubernetes agents, tokens, deployments, and RBAC. |
| `gitlab_ci_variables` | Manages GitLab project and group CI variables and registry credentials. |
| `haproxy` | Installs and configures HAProxy, firewall rules, and its Prometheus exporter. |
| `kubernetes_common` | Configures shared Kubernetes services such as ingress, DNS, storage, and logging. |
| `kubernetes_maintenance` | Enables or disables a Kubernetes ingress maintenance page. |
| `kubernetes_monitoring` | Sets up Kubernetes monitoring prerequisites and Metrics Server. |
| `kubernetes_prometheus` | Deploys Prometheus monitoring stacks and Grafana storage on Kubernetes. |
| `kubernetes_roles` | Manages Kubernetes cluster roles, service accounts, tokens, and role bindings. |
| `kyverno` | Installs Kyverno and a namespace-label policy. |
| `loki` | Deploys Loki log storage on Kubernetes. |
| `loki_load_tests` | Deploys a Loki load test. |
| `lvm` | Creates, formats, and mounts an LVM logical volume. |
| `monitoring_bbb` | Configures BigBlueButton monitoring scrape configurations and secrets. |
| `monitoring_bbb_liveness_probe` | Creates liveness probes for BigBlueButton-related services. |
| `monitoring_bbb_scrape_configs` | Creates scrape configurations and secrets for BigBlueButton and Scalelite monitoring. |
| `multi_instance_onepassword` | Deploys 1Password operators and access configuration for multiple namespaces. |
| `nfs` | Installs and configures an NFS server and exports. |
| `onepassword` | Deploys the 1Password Connect server and operator on Kubernetes. |
| `owasp` | Deploys and configures the OWASP proxy with certificates and logging. |
| `postgres_config` | Runs a Kubernetes job to configure PostgreSQL. |
| `privacyidea` | Installs and configures PrivacyIDEA authentication services. |
| `privacyidea_ha` | Configures a high-availability PrivacyIDEA cluster. |
| `privacyidea_mariadb` | Configures MariaDB for PrivacyIDEA, including backups and monitoring. |
| `resource_pool` | Runs Terraform to manage a resource pool. |
| `restore` | Configures Duply profiles and scripts for backup restoration. |
| `s3_create_bucket` | Creates and configures an S3 bucket and its credentials. |
| `scalelite` | Deploys and configures Scalelite and its database. |
| `scalelite_server_management` | Registers, enables, or removes BigBlueButton servers in Scalelite. |
| `server_monitoring` | Deploys server monitoring services and their access configuration. |
| `squid_proxy` | Installs and configures a Squid proxy with TLS and access controls. |
| `squid_proxy_ha` | Configures high availability for Squid using Pacemaker and Corosync. |
| `sshd` | Deploys an SSH server and user keys on Kubernetes. |
| `swap` | Creates and configures a swap file. |
| `syslog` | Configures rsyslog and optional external log storage. |
| `tls_auth_certificates` | Manages a certificate authority, client certificates, and revocation lists. |
| `trivy_operator` | Installs the Trivy Operator on Kubernetes. |
| `users` | Manages system users, groups, SSH keys, and access settings. |
| `victoriametrics` | Deploys a VictoriaMetrics cluster on Kubernetes. |
| `victoriametrics_l` | Deploys long-term VictoriaMetrics storage and vmagent. |
| `vmaas_basic` | Configures VM access, SSH hardening, and firewall rules. |
| `wazuh_agent` | Installs and configures the Wazuh security agent. |

## Testing via Molecule 
Roles should be tested beforehand with molecule
<br>
Note: Some tasks may throw an error when tested with molecule. This is because molecule tests the config in a docker image and the image may differ from the target system. 
-> use the "molecule-notest" tag so they get skipped when executed with molecule 