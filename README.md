# terraform-aws-cognito-userpool-clients

Terraform module to create Amazon Cognito user pool clients from one map, with
shared defaults, login page branding and a Secrets Manager secret per client.

## Features

- Many clients from one map, with shared defaults each client can override
- Defaults to the code flow with a client secret and token revocation
- Short token lifetimes by default: 10-minute access and 60-minute ID tokens
- Each client's ID, secret and OAuth endpoints saved in Secrets Manager
- Managed login branding or classic hosted UI customization per client

## Usage

```hcl
module "cognito_userpool_clients" {
  source = "github.com/cruxstack/terraform-aws-cognito-userpool-clients?ref=v0.x.x"

  userpool_id = "us-east-1_EXAMPLE"

  client_defaults = {
    callback_urls = ["https://example.com/auth/"]
  }

  clients = {
    web_app    = {}
    mobile_app = {}
  }
}
```

Each key in `clients` is a client, and its settings override
`client_defaults`. See [`examples/complete`](examples/complete) for a pool and
its clients.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `userpool_id` | Cognito user pool ID. | `string` | `null` | no |
| `clients` | Map of client-specific configurations. The key is the client name. | `map(object)` | `{}` | no |
| `client_defaults` | Default configurations for each client. | `object` | `{}` | no |
| `secrets_enabled` | Toggle to create Secrets Manager secrets for each client. | `bool` | `true` | no |
| `aws_kv_namespace` | The namespace or prefix for AWS SSM parameters and similar resources. | `string` | `""` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/cognito-userpool-clients/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `client_secret_names` | Map of the names of Secrets Manager secrets for the Cognito user pool clients, keyed by client name. |
| `clients` | Map of Cognito user pool clients created by the module. |
| `managed_login_brandings` | Map of managed login branding resources for the Cognito user pool clients, keyed by client name. |
| `userpool_discovery_data` | Decoded OpenID Connect discovery document for the Cognito user pool. |
| `userpool_id` | ID of the Cognito user pool the module is configured against. |

## Client secrets

With `secrets_enabled`, each client gets a Secrets Manager secret named
`<aws_kv_namespace>/clients/<key>`. The namespace defaults to
`cognito-userpool-clients/<userpool_id>`. The secret is JSON with the pool ID,
client ID and secret, scopes, callback and logout URLs, and the authorize,
token and userinfo endpoints. Secrets are deleted without a recovery window.

## Managed login branding

Set `managed_login_branding.enabled` on a client, or in `client_defaults`, to
brand its managed login pages. Add `use_cognito_provided_values = true` for the
Cognito defaults, or pass your own `settings` JSON and `assets`. The
`managed-login-branding-settings` submodule holds every setting with its
default, so you set only the ones you change:

```hcl
module "branding_settings" {
  source = "github.com/cruxstack/terraform-aws-cognito-userpool-clients//modules/managed-login-branding-settings?ref=v0.x.x"

  settings = {
    components = {
      primaryButton = {
        lightMode = {
          defaults = { backgroundColor = "ff0000ff" }
        }
      }
    }
  }
}

module "cognito_userpool_clients" {
  source = "github.com/cruxstack/terraform-aws-cognito-userpool-clients?ref=v0.x.x"

  userpool_id = "us-east-1_EXAMPLE"

  clients = {
    web_app = {
      managed_login_branding = {
        enabled  = true
        settings = module.branding_settings.settings_json
      }
    }
  }
}
```

For the classic hosted UI, set `ui_customization.enabled` and a `css_path` or
`image_path` instead.

## License

Apache-2.0. See [LICENSE](LICENSE).
