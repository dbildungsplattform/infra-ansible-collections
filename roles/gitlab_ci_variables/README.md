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
          SENTRY_TOKEN: {op_item: Sentry, op_field: token}
          REGION: {value: eu, masked: false}
      group/project-b:
        docker_registries: [ghcr.io]
    gitlab_groups:
      group-a:
        docker_registries: [registry.example.com, ghcr.io]
        variables:
          SENTRY_TOKEN: {op_item: Sentry, op_field: token}
          REGION: {value: eu, masked: false, hidden: false}
      group-b:
        docker_registries: [ghcr.io]
  roles:
    - gitlab_ci_variables
```

Each project gets `DOCKER_AUTH_CONFIG` = `{"auths": {"<registry>": {"auth": "<pre-encoded credentials>"}}}` containing only its listed registries.
Each registry's `token` must already be `base64(username:password)`; the role copies it verbatim rather than encoding a raw registry token.
Referencing an undefined registry fails the play.

Extra variables default to `masked: true`, `hidden: true`, `protected: false`, `variable_type: env_var`, `environment_scope: *`.
See `defaults/main.yml` for all options (`gitlab_purge_variables`, `gitlab_docker_auth_protected`, ...).
Note: JSON auth configs cannot be masked by GitLab; secret tasks use `no_log`.
