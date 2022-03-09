# The Building Blocks of AWS: Availability Zones and Regions

## Regions

* A **Region** is a location. A geographical area, each Region consists of 2 or more AZ's
* An **Availability Zone** is similar to a Data Center.

* An **Edge Location** are endpoints that AWS uses for caching content. 

    `Typically this consists of Cloud Front, Amazon's content delivery network (CDN)`

     > Much more edge locations than there are regions.

### Summary

#### ✅ **A Region** is a physical location in the world that consists of two or more Availability Zones (AZ)

#### ✅ **An AZ** is one or more discrete data centers - each with redundant power, networking, and connectivity - housed in separate facilities.

#### ✅ **Edge Locations** are endpoints that AWS uses for caching content. Typically consists of CloudFront, Amazon's CDN.

# Who Owns What in the Cloud?

## The Shared Responsibility Model

<details open>
<summary>AWS?</summary>
<br>

* Responsibility for Security OF the Cloud
* Hardware/Infrastructure
* Software, Compute, Networking, Storage

</details>

<details open>
<summary>You?</summary>
<br>

* Customer Data
* Platform, IAM, Applications
* Operating System, Client Side Encryption, Server Side Encryption, Firewall Configuration

</details>

### ㊙️ **Hint:** Can you do this yourself in the AWS Management Console?

* If yes, you are likely responsible. `Security groups, IAM users, Patching EC2 Operating Systems`

# Compute, Storage, Databases and Networking

## Compute

You wouldn't be able to build an application without compute power.

✔️ EC2

✔️ Lambda

✔️ Elastic Beanstalk

## Storage

Think of storage similar to a giant disk in the cloud, a safe place to save your information.

✔️ S3

✔️ EBS

✔️ EFS

✔️ EFS

