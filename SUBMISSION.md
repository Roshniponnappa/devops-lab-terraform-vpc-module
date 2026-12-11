# Submission

Fork URL: https://github.com/Roshniponnappa/devops-lab-terraform-vpc-module

## Files to commit

- [ ] `terraform/` with your root module and `modules/network/`

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the plan for adding the `qa` environment. How many resources, which addresses? Then paste the plan for removing it again. Why is `for_each` over a map safer than `count` for this?

**Your answer:**

qa = "10.30.0.0/16" ,terraform genrated this:Plan: 9 to add, 0 to change, 0 to destroy.
1. aws_vpc.this
2. aws_internet_gateway.this
3. aws_subnet.public["us-east-1a"]
4. aws_subnet.public["us-east-1b"]
5. aws_subnet.private["us-east-1a"]
6. aws_subnet.private["us-east-1b"]
7. aws_route_table.public
8. aws_route_table_association.public["us-east-1a"]
9. aws_route_table_association.public["us-east-1b"]

After removing the QA line from the environments map, Terraform generated:
Plan: 0 to add, 0 to change, 9 to destroy.

for_each identifies resources using stable map keys, such as:
module.network["dev"]
module.network["staging"]
module.network["qa"]


When I removed QA, Terraform identified the exact environment to destroy without affecting the others.

With count, Terraform uses numerical indexes:
module.network[0]
module.network[1]
module.network[2]
### Q2. You first wrote `count` for the subnets and then removed the first availability zone. What did the plan want to do to the other subnets, and why? How does `for_each` avoid it?

**Your answer:**

<!-- replace this line with your answer -->

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

PASS  terraform/modules/network has main.tf, variables.tf and outputs.tf
PASS  variable name has a type and a description
PASS  variable cidr has a type and a description
PASS  variable az_count has a type and a description
PASS  variable enable_nat has a type and a description
PASS  validation blocks on name, cidr and az_count (at least 3)
PASS  enable_nat defaults to false
PASS  subnets use for_each (not count) and cidrsubnet()
PASS  the NAT gateway is conditional (count = var.enable_nat ...)
PASS  outputs: vpc_id, public_subnet_ids and private_subnet_ids
== The root configuration ==
PASS  the module is called once, with for_each over var.environments
PASS  terraform fmt -check is clean
PASS  terraform validate passes
PASS  a CIDR outside /16-/20 is rejected by your validation (try /8)
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The networks in AWS ==
Your handle (from your IAM user name): roshni
PASS  exactly two VPCs, for dev and staging (qa was added and removed again)
PASS  dev is 10.10.0.0/16 and staging is 10.20.0.0/16
PASS  dev: 2 public and 2 private subnets in 2 availability zones, all /24 inside the VPC
PASS  dev: the public subnets route to the internet gateway, the private ones do not
PASS  staging: 2 public and 2 private subnets in 2 availability zones, all /24 inside the VPC
PASS  staging: the public subnets route to the internet gateway, the private ones do not
PASS  no NAT Gateway exists (enable_nat is off)
== Terraform state ==
PASS  the state tracks both environments, and only those
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (25/25)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Your handle: roshni
PASS  no VPC tagged lab=terraform-vpc-module and student=roshni
PASS  no NAT Gateway tagged lab=terraform-vpc-module and student=roshni (they bill every hour)
PASS  no Elastic IP tagged lab=terraform-vpc-module and student=roshni
PASS  no internet gateway tagged lab=terraform-vpc-module and student=roshni
PASS  no subnet tagged lab=terraform-vpc-module and student=roshni
PASS  no state file left in terraform/

TEARDOWN VERIFIED (6/6) in account 686699774218
