<!-- BEGIN_TF_DOCS -->
# terraform-module-kubernetes-hashicorp-vault-configuration

This terraform module is to help you configure a vault cluster for use with OIDC Authentication and KV Secrets Engine Version 2. This module is part of the opionated GlueOps Platform. If you came here directly then you should probably visit https://github.com/glueops/admiral as that is the starting point.

## Prerequisites

- You need an unsealed vault cluster.
- You need an OIDC client secret that matches what you defined in your deployment of the Platform helm chart (`dex.vault.client_secret`)
- You need a connection to the vault cluster using `kubctl` port forwarding.
- You need to ignore self-signed SSL errors
- A json file called `../vault_access.json` needs to exist relative to the usage of this configuration module. If you ran the vault-initialization properly this file will have been created then.

For more details see: https://github.com/GlueOps/terraform-module-kubernetes-hashicorp-vault-configuration/wiki

### Example usage of module

```hcl
module "configure_vault_cluster" {
  source = "git::https://github.com/GlueOps/terraform-module-kubernetes-hashicorp-vault-configuration.git"
  oidc_client_secret       = "yuS5eWskhW1ifc8R1ffgU+RARS3XM4TCKLEVO9rcXAA="
  captain_domain           = "nonprod.antoniostacos.onglueops.rocks"
  org_team_policy_mappings = [
    {
      oidc_groups = ["GlueOps:vault_super_admins"]
      policy_name = "editor"
    },
    {
      oidc_groups = ["GlueOps:vault_super_admins", "glueops-rocks:developers"]
      policy_name = "reader"
    },
    {
      oidc_groups = ["GlueOps:vault_super_admins", "glueops-rocks:developers"]
      policy_name = "updater"
    }
  ]
}
```

### policy\_names

| policy\_name | description                          |
|-------------|--------------------------------------|
| reader      | read all secrets                     |
| editor      | read/write/delete/update all secrets |
| updater     | create/list/update all secrets       |

### CLI access (`auth/jwt`)

The module creates two auth mounts. The Vault web UI logs in through `auth/oidc`,
the browser redirect flow. CLIs use `auth/jwt`, which validates a Dex `id_token`
presented directly, so it needs no browser, no loopback listener and no redirect
URI — which is what makes it work from a remote machine, a container, or over
SSH. Both mounts carry the same role names and the same policies; only the way
the identity is presented differs.

Log in with [GlueOps/toolbox](https://github.com/GlueOps/toolbox), which runs the
Dex device flow and handles the authenticating proxy in front of OpenBao:

```sh
./toolbox up <captain-domain>          # prints a URL to approve with GitHub
./toolbox bao kv get secret/my-app
```

Two things make that the supported path rather than a convenience:

- **`bao login -method=jwt` does not exist.** The OpenBao CLI registers no `jwt`
  login method — only `oidc`, which is the browser redirect flow — so the command
  fails with `Unknown auth method` before any network call is made. `toolbox`
  posts to `/v1/auth/jwt/login` directly instead.
- **Every request needs a second credential.** `bao` carries its own token in
  `X-Vault-Token`, but oauth2-proxy at the edge needs an `Authorization: Bearer`
  header as well. `bao`'s `-header` flag has to sit after the subcommand and
  before any positional argument, so no shell wrapper can place it reliably;
  `toolbox` points `BAO_ADDR` at a loopback proxy that attaches it instead.

The roles accept a token minted for the `toolbox` audience with the scopes
`openid email groups`. `user_claim` reads `email` and `bound_claims` reads
`groups`, and OpenBao refuses the login if either claim is absent from the token
— requesting too few scopes fails with `claim "email" not found in token` rather
than anything naming the scope. The audience has to match the public Dex client
that [platform-helm-chart-platform](https://github.com/GlueOps/platform-helm-chart-platform)
creates on every cluster; the two names are not configurable independently.

Tokens issued through this mount last 24h and cannot be renewed past that, so a
CLI session outlives neither the working day nor the Dex token that attested it.
To revoke every CLI token at once, without touching web UI sessions:

```sh
bao token revoke -mode=path auth/jwt
```

## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | 6.53.0 |
| <a name="requirement_vault"></a> [vault](#requirement\_vault) | 3.24.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | 6.53.0 |
| <a name="provider_vault"></a> [vault](#provider\_vault) | 3.24.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [vault_auth_backend.kubernetes](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/auth_backend) | resource |
| [vault_jwt_auth_backend.cli](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/jwt_auth_backend) | resource |
| [vault_jwt_auth_backend.default](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/jwt_auth_backend) | resource |
| [vault_jwt_auth_backend_role.cli](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/jwt_auth_backend_role) | resource |
| [vault_jwt_auth_backend_role.default](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/jwt_auth_backend_role) | resource |
| [vault_kubernetes_auth_backend_config.config](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/kubernetes_auth_backend_config) | resource |
| [vault_kubernetes_auth_backend_role.env_roles](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/kubernetes_auth_backend_role) | resource |
| [vault_kubernetes_auth_backend_role.vault_backup](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/kubernetes_auth_backend_role) | resource |
| [vault_mount.secrets_kvv2](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/mount) | resource |
| [vault_policy.admin](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/policy) | resource |
| [vault_policy.editor](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/policy) | resource |
| [vault_policy.reader](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/policy) | resource |
| [vault_policy.super_admin](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/policy) | resource |
| [vault_policy.updater](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/policy) | resource |
| [vault_policy.vault_backup](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/policy) | resource |
| [vault_token_auth_backend_role.service_account](https://registry.terraform.io/providers/hashicorp/vault/3.24.0/docs/resources/token_auth_backend_role) | resource |
| [aws_s3_object.vault_access](https://registry.terraform.io/providers/hashicorp/aws/6.53.0/docs/data-sources/s3_object) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_aws_access_key"></a> [aws\_access\_key](#input\_aws\_access\_key) | n/a | `string` | n/a | yes |
| <a name="input_aws_region"></a> [aws\_region](#input\_aws\_region) | n/a | `string` | n/a | yes |
| <a name="input_aws_s3_bucket_name"></a> [aws\_s3\_bucket\_name](#input\_aws\_s3\_bucket\_name) | The name of the S3 bucket to create for the tenant. | `string` | n/a | yes |
| <a name="input_aws_s3_key_vault_secret_file"></a> [aws\_s3\_key\_vault\_secret\_file](#input\_aws\_s3\_key\_vault\_secret\_file) | The full key path to the s3 bucket file that contains the vault access information. Do not include S3://BUCKET\_NAME/ in the path. | `string` | n/a | yes |
| <a name="input_aws_secret_key"></a> [aws\_secret\_key](#input\_aws\_secret\_key) | n/a | `string` | n/a | yes |
| <a name="input_captain_domain"></a> [captain\_domain](#input\_captain\_domain) | Captain Domain for the cluster | `string` | n/a | yes |
| <a name="input_oidc_client_secret"></a> [oidc\_client\_secret](#input\_oidc\_client\_secret) | This is the dex client secret for the 'vault' ClientID | `string` | n/a | yes |
| <a name="input_org_team_policy_mappings"></a> [org\_team\_policy\_mappings](#input\_org\_team\_policy\_mappings) | Each OIDC group should be in the format of GITHUB\_ORG\_NAME:GITHUB\_TEAM\_NAME and the policy name should be either 'reader' or 'editor' | <pre>list(object({<br/>    policy_name = string<br/>    oidc_groups = list(string)<br/>  }))</pre> | <pre>[<br/>  {<br/>    "oidc_groups": [<br/>      "example-org:team1",<br/>      "example-org:team2"<br/>    ],<br/>    "policy_name": "reader"<br/>  },<br/>  {<br/>    "oidc_groups": [<br/>      "example-org:team1",<br/>      "example-org:team3"<br/>    ],<br/>    "policy_name": "editor"<br/>  }<br/>]</pre> | no |

## Outputs

No outputs.
<!-- END_TF_DOCS -->
