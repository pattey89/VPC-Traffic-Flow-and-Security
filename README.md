<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Traffic Flow and Security

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-security)

**Author:** PATRICK ADDAI  
**Email:** patrickaddai1689@gmail.com

---

## VPC Traffic Flow and Security

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-security_92b0b0b4)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon Virtual Private Cloud (Amazon VPC) is a service that lets you launch AWS resources within a logically isolated network you define. It's essentially your own private cloud within the AWS environment, allowing you to control your virtual networking environment, including resource placement, connectivity, and security. 

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create a private, isolated network within AWS. This involved defining IP address ranges, creating subnets, and configuring route tables to manage traffic flow.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is how to use EC2 Global View to see and manage your EC2 and VPC resources across all AWS Regions from a single dashboard. 

### This project took me...

This project took about 1.5 hours including demo time.

---

## Route tables

A route table is a table of rules, called routes, that decide where the data in your network should go.

Routes tables are needed to make a subnet public because the route table directs network traffic, including outbound traffic to the internet. Specifically, a public subnet's route table needs a route pointing to an Internet Gateway (IGW). This route allows instances within the public subnet to access the internet. 

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-security_0a07b191)

---

## Route destination and target

Routes are defined by their destination and target, which means ; Destination: The IP address range that traffic wants to reach
Target: The road or path that the traffic will have to take to get to its destination.
igw-xxxxxx: Means the traffic is routed to the internet via the Internet Gateway.
local: Means the traffic stays within the VPC, allowing internal communication between resources.

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0 and a target of the internet gateway.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-security_0a07b191)

---

## Security groups

Security groups are responsible for checking who comes in and out. They have strict rules about what kind of traffic can enter or leave the resource based on its IP address, protocols and port numbers.

### Inbound vs Outbound rules

Inbound rules control the data that can enter the resources in your security group. I configured an inbound rule that is important for allowing users to access your public website.

Outbound rules control that data that your resources can send out. By default, AWS security groups already allow all outbound traffic. So unless you specify otherwise, any resource associated with the security group can access and send data to any IP address - whether it's in your VPC, other VPCs (if you have the right permissions) and on the public internet!

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-security_92b0b0b4)

---

## Network ACLs

Network ACLs are used to set broad traffic rules that apply to an entire subnet. For example, blocking incoming traffic from a particular range of IP addresses or denying all outbound traffic to certain ports.

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that Network ACLs are used to set broad traffic rules that apply to an entire subnet. For example, blocking incoming traffic from a particular range of IP addresses or denying all outbound traffic to certain ports whiles Security groups allow for more granular control, managing access to individual resource. You can specify which ports and protocols are allowed for each connected resource.

---

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

By default, a network ACLs that AWS creates allow all inbound and outbound traffic. 

In contrast, a custom ACL’s inbound and outbound rules are automatically set to deny until you add rules about the kind of traffic you'll allow.


![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-security_4faeb056)

---

## Tracking VPC Resources

I created additional VPC from a different region. Instead of my usual region, I used us-east-02.  Teams would use multiple regions to get a taste of deploying resources to operate globally

The EC2 Global View is a feature that lets you see and manage your EC2 and VPC resources across all AWS Regions from a single dashboard. Instead of switching between Regions to track your resources, this view gives you a single view at everything you have running, which is super useful for multi-region deployments.

Now that I've learnt about EC2 Global View, I'd use it again to check all my resources across all region.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-security_b03ea6162)

---

---
