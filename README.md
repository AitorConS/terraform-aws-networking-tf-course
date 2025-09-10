# terraform-aws-networking-tf-course
Networking module created during Aitor Conesa Terraform course.

This module manages the creation of VPCs and SUbnets, allowing for the creation of both provate and public subnets.

Example usage:

```
module "vpc" {
  source = "./modules/networking"

  vpc_config = {
    cidr_block = "10.0.0.0/16"
    name       = "your_vpc"
  }

  subnet_config = {
    subnet_1 = {
      cidr_block = "10.0.0.0/24"
      az         = "eu-west-1a"
    }
    subnet_2 = {
      cidr_block = "10.0.2.0/24"
      public     = true
      az         = "eu-west-1b"
    }
  }
}
```
