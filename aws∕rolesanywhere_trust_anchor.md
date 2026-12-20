# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_rolesanywhere_trust_anchor" {
  source = "git::https://github.com/danwiltshire/tofu-modules.git?ref=aws/rolesanywhere_trust_anchor/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_rolesanywhere_trust_anchor.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/rolesanywhere_trust_anchor) | resource |
| [aws_ssm_parameter.trust_anchor_arn](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_parameter) | resource |
| [aws_secretsmanager_secret.trust_anchor_private_key](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/secretsmanager_secret) | data source |
| [aws_secretsmanager_secret_version.trust_anchor_certificate](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/secretsmanager_secret_version) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_enabled"></a> [enabled](#input\_enabled) | Whether the trust anchor is enabled, defaults to true. | `bool` | `true` | no |
| <a name="input_name"></a> [name](#input\_name) | Name of the IAM Roles Anywhere trust anchor. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_certificate_secret_arn"></a> [certificate\_secret\_arn](#output\_certificate\_secret\_arn) | n/a |
| <a name="output_private_key_secret_arn"></a> [private\_key\_secret\_arn](#output\_private\_key\_secret\_arn) | n/a |
| <a name="output_trust_anchor_arn"></a> [trust\_anchor\_arn](#output\_trust\_anchor\_arn) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-20)

- :twisted_rightwards_arrows:**[PR #13](https://github.com/danwiltshire/tofu-modules/pull/13)** - feat: Add IAM Roles Anywhere modules.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#13 -->