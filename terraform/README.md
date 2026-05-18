<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.4.2 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 4.67.0 |

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 4.67.0 |

## Modules

| Name | Source | Version |
| ---- | ------ | ------- |
| <a name="module_eks"></a> [eks](#module\_eks) | terraform-aws-modules/eks/aws | ~> 21.0 |
| <a name="module_vpc"></a> [vpc](#module\_vpc) | terraform-aws-modules/vpc/aws | ~> 6.0 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_availability_zones.available](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/availability_zones) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | Name of the EKS cluster | `string` | `"eks-workshop"` | no |
| <a name="input_cluster_version"></a> [cluster\_version](#input\_cluster\_version) | EKS cluster version. | `string` | `"1.33"` | no |
| <a name="input_remote_network_cidr"></a> [remote\_network\_cidr](#input\_remote\_network\_cidr) | Defines the remote CIDR blocks used on Amazon VPC created for Amazon EKS Hybrid Nodes. | `string` | `"10.52.0.0/16"` | no |
| <a name="input_remote_pod_cidr"></a> [remote\_pod\_cidr](#input\_remote\_pod\_cidr) | Defines the remote CIDR blocks used on Amazon VPC created for Amazon EKS Hybrid Nodes. | `string` | `"10.53.0.0/16"` | no |
| <a name="input_vpc_cidr"></a> [vpc\_cidr](#input\_vpc\_cidr) | Defines the CIDR block used on Amazon VPC created for Amazon EKS. | `string` | `"10.42.0.0/16"` | no |

## Outputs

No outputs.
<!-- END_TF_DOCS -->