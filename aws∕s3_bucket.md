# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_s3_bucket" {
  source = "git::https://github.com/danwiltshire/tofu-modules.git?ref=aws/s3_bucket/v1.0.6"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | ~> 6.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | ~> 6.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_s3_bucket.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket) | resource |
| [aws_s3_bucket_public_access_block.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_public_access_block) | resource |
| [aws_s3_bucket_server_side_encryption_configuration.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_server_side_encryption_configuration) | resource |
| [aws_s3_bucket_versioning.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_versioning) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_context"></a> [context](#input\_context) | The standard naming context used to derive deterministic resource names.<br/><br/>- application: The stable application identifier.<br/>- environment: The deployment environment identifier.<br/>- component: The stable workload or subsystem identifier.<br/>- resource\_purpose: The required identifier describing the resource's purpose for this module.<br/>- repo\_url: The full repository URL. | <pre>object({<br/>    application      = string<br/>    environment      = string<br/>    component        = string<br/>    resource_purpose = string<br/>    repo_url         = string<br/>  })</pre> | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_arn"></a> [arn](#output\_arn) | n/a |
| <a name="output_bucket_domain_name"></a> [bucket\_domain\_name](#output\_bucket\_domain\_name) | n/a |
| <a name="output_bucket_region"></a> [bucket\_region](#output\_bucket\_region) | n/a |
| <a name="output_bucket_regional_domain_name"></a> [bucket\_regional\_domain\_name](#output\_bucket\_regional\_domain\_name) | n/a |
| <a name="output_name"></a> [name](#output\_name) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.6` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/danwiltshire/tofu-modules/pull/11)** - chore: Remove label module, prefer vanilla objects.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#11 -->

## `v1.0.5` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/danwiltshire/tofu-modules/pull/10)** - chore: Change key contract.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#10 -->

## `v1.0.4` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/danwiltshire/tofu-modules/pull/9)** - fix: Pull out S3 Bucket ACL.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#9 -->

## `v1.0.3` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/danwiltshire/tofu-modules/pull/8)** - chore: Adds the repo url to the bucket context.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#8 -->

## `v1.0.2` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #6](https://github.com/danwiltshire/tofu-modules/pull/6)** - chore: Require purpose var on S3 Bucket.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#6 -->

## `v1.0.1` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #5](https://github.com/danwiltshire/tofu-modules/pull/5)** - chore: Add S3 Bucket provider.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#5 -->

## `v1.0.0` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #4](https://github.com/danwiltshire/tofu-modules/pull/4)** - chore: Add S3 Bucket module.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#4 -->