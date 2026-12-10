# gitlab_ci_variables

Fills GitLab project CI variables with secrets from 1Password, including a multi-registry `DOCKER_AUTH_CONFIG`.

Requires: `community.general` collection, the 1Password `op` CLI (signed in), and a GitLab API token with write access.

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
          REGION: {value: eu, masked: false}
      group-b:
        docker_registries: [ghcr.io]
  roles:
    - gitlab_ci_variables
```

To each listed GitLab project, the environment variable is set as: `DOCKER_AUTH_CONFIG` = `{"auths": {"<registry>": {"auth": base64(user:token)}}}`
containing only its listed registries. Referencing an undefined registry fails the play.

Extra variables default to `masked: true`, `hidden: true`, `protected: false`, `env_var`, scope `*`.
Set `hidden: false` to keep a masked variable visible, or `masked: false` to disable both masking and hiding.
Hidden variables require GitLab 17.4 or later and community.general 11.3.0 or later.
GitLab only allows hiding variables when they are created, and hidden variables are updated on every run.
See `defaults/main.yml` for all options (`gitlab_purge_variables`, `gitlab_docker_auth_protected`, ...).
Note: JSON auth configs cannot be masked by GitLab; secret tasks use `no_log`.
