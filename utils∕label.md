# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "utils_label" {
  source = "git::https://github.com/danwiltshire/tofu-modules.git?ref=utils/label/v1.0.3"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_application"></a> [application](#input\_application) | The stable application identifier used as the first segment of organisation-wide resource names, for example payment-processor. | `string` | n/a | yes |
| <a name="input_component"></a> [component](#input\_component) | The stable workload or subsystem identifier used as the third segment of organisation-wide resource names, for example api. | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | The deployment environment identifier used as the second segment of organisation-wide resource names, for example prod or staging. | `string` | n/a | yes |
| <a name="input_repo_url"></a> [repo\_url](#input\_repo\_url) | The repository URL, for example https://github.com/my-org/my-repo. | `string` | n/a | yes |
| <a name="input_resource_purpose"></a> [resource\_purpose](#input\_resource\_purpose) | The optional identifier describing the resource's purpose, for example logs or artifacts. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_context"></a> [context](#output\_context) | The standard naming context for passing to other modules. It contains application, environment, component, and optional resource\_purpose, which consumers use to derive deterministic resource names. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.3` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/danwiltshire/tofu-modules/pull/10)** - chore: Change key contract.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#10 -->

## `v1.0.2` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #7](https://github.com/danwiltshire/tofu-modules/pull/7)** - chore: Adds the repo url property to the label module.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#7 -->

## `v1.0.1` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #4](https://github.com/danwiltshire/tofu-modules/pull/4)** - chore: Add S3 Bucket module.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#4 -->

## `v1.0.0` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #3](https://github.com/danwiltshire/tofu-modules/pull/3)** - chore: Add label module.

<!-- techpivot/terraform-module-releaser:release-pr:1:danwiltshire/tofu-modules#3 -->