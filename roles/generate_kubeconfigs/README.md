# generate_kubeconfigs

Creates ServiceAccounts, (Cluster)RoleBindings and token based kubeconfigs for users and uploads them to 1Password
(personal kubeconfigs are encrypted with age using the user's SSH public key). Resources and 1Password items of absent users are removed.
On AWX the admin kubeconfig is fetched first via the Ansible role `get_ionos_kubeconfig`.
Regenerating a user's token recreates the ServiceAccount and deletes its token Secret, invalidating previously issued
ServiceAccount tokens. Other workloads using that ServiceAccount will also be affected.
For present users, resources with the user's service account name are reconciled on every targeted cluster:
obsolete bindings, ServiceAccounts and their token Secrets are removed. Do not reuse these names for unrelated resources.
Permissions with a non-empty `namespaces` list use Kyverno policies to generate RoleBindings, including for future
matching namespaces; `namespace_excludes` excludes matches. The optional `namespace` selects the ServiceAccount's
namespace, not the permission scope. Kyverno must be installed when namespace-scoped permissions are used.

## Variables

See `defaults/main.yml` and `meta/argument_specs.yml` for role inputs. Existing inventory variables such as
`kubeconfig`, `present_users` and `cluster_name` must be explicitly mapped to their `generate_kubeconfigs_*` counterparts.

| Variable | Required | Description |
|---|---|---|
| `generate_kubeconfigs_kubeconfig` | yes | Admin kubeconfig |
| `generate_kubeconfigs_cluster_name` | yes | Cluster name |
| `generate_kubeconfigs_op_service_account_token` | yes | 1Password service account token |
| `generate_kubeconfigs_kubeconfigs_vault` | yes | Vault for personal kubeconfigs |
| `generate_kubeconfigs_present_users` / `_absent_users` / `_regenerate_users` | no | User lists |
| `generate_kubeconfigs_kubernetes_roles` | no | ClusterRoles to create |
| `generate_kubeconfigs_proxy_url`, `_proxy_headers` | no | Proxy for API calls |
| `generate_kubeconfigs_proxy_domain`, `_proxy_port` | no | Proxy written into the kubeconfigs |
| `generate_kubeconfigs_proxy_vault`, `_infra_vault` | no | Further 1Password vaults |
| `generate_kubeconfigs_sshkeys_dir` | no | Default `{{ playbook_dir }}/files/sshkeys` |

## Permissions

Each entry in `permissions.kubernetes` of a user needs `hosts` and `role` (a ClusterRole).
`namespace` is optional and can be a string or a list:

- not set: a `ClusterRoleBinding` is created (cluster-wide access)
- `namespace: dev` or `namespace: [dev, test]`: a `RoleBinding` is created in every listed namespace.
  The ServiceAccount (and its token) lives in the first namespace, so each user still gets one kubeconfig per cluster.

```yaml
permissions:
  developer:
    kubernetes:
      - hosts: "stage-dev"
        role: developer
        namespace:
          - dev
          - test
```

## Example

```yaml
- name: Generate personalized Kubeconfigs
  hosts: stages
  gather_facts: false
  any_errors_fatal: true
  pre_tasks:
    - name: Load vault secrets in case of local rollout
      ansible.builtin.include_vars:
        file: "/localhome/ansible_vault_secrets.yml"
      when: "'/localhome/ansible_vault_secrets.yml' is file"
  roles:
    - role: dbildungscloud.infra.generate_kubeconfigs
```

Requires the collections `kubernetes.core`, `community.general` and `dbildungscloud.onepwd`.
Personal uploads also require `age` and an `ssh-ed25519` or `ssh-rsa` public key. Decrypt the downloaded
`<user>-kubeconfigs` document with `age -d -i /path/to/ssh_private_key -o kubeconfigs.zip <downloaded-file>`.
Existing OpenSSL-encrypted uploads are replaced on the next run; their old `<user>-kubeconfigs.pass` documents are no
longer needed.
