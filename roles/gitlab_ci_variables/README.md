# gitlab_ci_variables

Sets GitLab project CI variables from 1Password, including a multi-registry `DOCKER_AUTH_CONFIG`.

Requires: `community.general` collection, the 1Password `op` CLI (signed in), and a GitLab API token.

## Example

```yaml
- hosts: localhost
  vars:
    gitlab_api_url: https://gitlab.example.com
    gitlab_api_token: "{{ lookup('community.general.onepassword', 'GitLab API', field='token') }}"
    gitlab_registries:
      registry.example.com:
        token: token
      ghcr.io:
        token: token
    gitlab_projects:
      group/project-a:
        docker_registries: [registry.example.com, ghcr.io]
        variables:
          - name: SENTRY_TOKEN
            value: "{{ lookup('community.general.onepassword', 'Sentry', field='token') }}"
          - name: REGION
            value: eu
            masked: false
            hidden: false
      group/project-b:
        docker_registries: [ghcr.io]
    gitlab_groups:
      group-a:
        docker_registries: [registry.example.com, ghcr.io]
        variables:
          - name: SENTRY_TOKEN
            value: "{{ lookup('community.general.onepassword', 'Sentry', field='token') }}"
          - name: REGION
            value: eu
            masked: false
            hidden: false
      group-b:
        docker_registries: [ghcr.io]
  roles:
    - gitlab_ci_variables
```

Each project gets `DOCKER_AUTH_CONFIG` = `{"auths": {"<registry>": {"auth": "<pre-encoded credentials>"}}}` containing only its listed registries.
Each registry's `token` must already be `base64(username:password)`; the role copies it verbatim rather than encoding a raw registry token.
Referencing an undefined registry fails the play.

For both projects and groups, `variables` is a list of dictionaries, each requiring `name` and `value`. Values can be literals or explicit 1Password lookups as shown above; the role does not resolve `op_item` or `op_field`.
Extra variables default to `masked: true`, `hidden: true`, `protected: false`, `variable_type: env_var`, `environment_scope: *`.
See `defaults/main.yml` for all options (`gitlab_purge_variables`, `gitlab_docker_auth_protected`, ...).
Note: JSON auth configs cannot be masked by GitLab; secret tasks use `no_log`.
