Viết TERRAFORM HOÀN CHỈNH deploy WordPress trên AWS cho LAB:
- VPC 2 AZs, CIDR 10.0.0.0/16
- 2 Public Subnets
- 1 Private Subnet
- EC2 t3.micro (Amazon Linux 2 + WordPress)
- RDS MySQL t3.micro
- ALB + Security Group
- User data script auto-install WordPress
- OUTPUT: main.tf + variables.tf + outputs.tf
- DÙNG MODULES OFFICIAL, cost < $15/tháng