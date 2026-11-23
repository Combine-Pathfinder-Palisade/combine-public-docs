---
title: Multiple VPCs
---

# Multiple VPCs

The pages in this section cover a Combine Deployment that serves more than one VPC or more than one AWS Account. This page covers several VPCs in **one** AWS Account, and explains how that differs from several AWS Accounts.

This guide is only for customers who have access to the Combine automation tool and perform their own build and deployment operations.

## Choosing a Layout

| Layout | What each additional VPC or AWS Account needs | Where users and TAP live |
| --- | --- | --- |
| **Multiple VPCs** (this page) | Another Combine VPC CloudFormation Stack in the same Combine Deployment, or a network connection and DNS to a shared Combine VPC. | One TAP Dashboard and one set of users, in the one AWS Account. |
| **[Multiple Accounts](2-multiple-accounts.md)** | A complete, additional Combine Deployment in each Follower Account, with its own `clients.json` profile, servers, and CloudFormation Stacks. | Users, Groups, TAP Role Mappings, and the Certificate Authority live in the User Management Account. Each Follower Account also has its own TAP Dashboard. |
| **[Multiple Accounts - Central Combine Account](3-multiple-accounts-central-combine-account.md)** | Only the Combine Policy CloudFormation Stack and DNS in each Remote Account, plus a network connection to the Central Combine Account. | One TAP Dashboard and one set of users, in the Central Combine Account. |

The difference between multiple VPCs and multiple AWS Accounts is IAM. All VPCs in one AWS Account share one Combine Deployment: one Combine CloudFormation Stack, one Combine Policy CloudFormation Stack with its IAM Roles, one Certificate Authority chain, and one set of users. Adding a VPC adds networking and DNS, not another Combine Deployment.

Combine's IAM Roles, including the `WLDEVELOPER` Default Roles that the Endpoint Server uses to sign requests, exist per AWS Account. Every additional AWS Account therefore needs a Combine deployment of its own: either a complete Combine Deployment as a [Follower Account](2-multiple-accounts.md), or the Combine Policy CloudFormation Stack and DNS as a [Remote Account](3-multiple-accounts-central-combine-account.md).

## Option A: A Combine VPC in Each VPC

Each VPC gets its own Combine VPC CloudFormation Stack, with its own TAP and Endpoint Servers, Load Balancers, Combine Firewalls, and Route 53 Private Hosted Zones. The Private Hosted Zones are associated only with that stack's own VPC. For the architecture, see [Topology - Multiple VPC](../../../start-here/7-network-architecture/2-network-topology/2-topology-multiple-vpc.md).

1. **Add an entry to `combineVPCStacks`** in the Combine Deployment's existing `clients.json` profile for each Combine VPC. The key is the stack name. Give each stack a different `VpcName` Parameter (maximum 13 characters), because it names the VPC's resources, and non-overlapping CIDR Blocks.

   ```json
   "combineVPCStacks": {
     "Combine-Dev-VPC": {},
     "Combine-Dev-VPC-B": {
       "VpcName": "CombineB",
       "VpcCidrBlock": "10.1.0.0/16",
       "VpcCidrBlockCombine": "10.1.255.0/24",
       "VpcCidrBlockCombineFirewall": "10.1.254.0/24",
       "VpcCidrBlockCustomer": "10.1.0.0/18"
     }
   }
   ```

2. **Create the stacks.** For a new Combine Deployment, `build` creates every listed stack. For an existing Combine Deployment, run `build_vpc_only`, which creates each listed stack that does not already exist.
3. **Keep every stack listed.** `upgrade` and `destroy` act only on the stacks listed in `combineVPCStacks`.

To put Combine into VPCs that already hold your workload, see [VPC Wrapping](../../../start-here/10-advanced-features/vpc-wrapping.md).

Each Combine VPC runs its own servers, NAT Gateways, and Network Firewalls, so AWS spend and Service Quota use grow with each VPC. `build` and `build_vpc_only` check that at least two Elastic IP Addresses, two NAT Gateways, and two Network Firewalls are still available.

## Option B: One Combine VPC Shared by Several VPCs

Your workload VPCs connect to one Combine VPC over a Transit Gateway or VPC Peering, and their emulated endpoint names resolve to that Combine VPC's internal Load Balancers. For the architecture, see [Topology - Multiple VPC - Central Combine VPC](../../../start-here/7-network-architecture/2-network-topology/3-topology-multiple-vpc-central-combine-vpc.md).

The procedure is the same as for a Central Combine Account, without the steps for another AWS Account's IAM Roles:

1. Connect the networks. (See [Step 1: Connect the Networks](3-multiple-accounts-central-combine-account.md#step-1-connect-the-networks).)
2. Configure DNS for each workload VPC. (See [Step 3: Configure DNS](3-multiple-accounts-central-combine-account.md#step-3-configure-dns).) In one AWS Account, a Route 53 Profile needs no AWS RAM share; associate each workload VPC with it directly.

Skip the Combine Policy and TAP Role Mapping steps. The workload VPCs are in the Combine Deployment's own AWS Account, where the Combine IAM Roles and TAP Role Mappings already exist.

Use the DNS Only template or a Route 53 Profile rather than associating more VPCs with the Combine VPC Stack's own Private Hosted Zones by hand, because CloudFormation manages those zones.

This layout cannot proxy EKS Cluster traffic unless each EKS Cluster has a public API Endpoint.

## Multiple Regions

A Combine Deployment can also have Combine VPCs in more than one host Region. See [Multi-Region Deployment](../how-to-deploy-multiple-regions.md).
