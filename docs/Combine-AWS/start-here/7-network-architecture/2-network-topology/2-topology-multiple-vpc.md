---
sidebar_position: 3
title: Topology - Multiple VPC
---

# Topology - Multiple VPC

## Architecture

Use this topology when your workload must span multiple VPCs, and even multiple AWS Accounts.

In this topology, Combine is deployed to each VPC in your workload. Route 53 private DNS entries redirect all emulated endpoint traffic to the local Endpoint Servers.

To deploy it, see [Multiple VPCs](../../../tutorials/operations-self-service-deployment/advanced-combine-deployments/1-multiple-vpcs.md#option-a-a-combine-vpc-in-each-vpc) for VPCs in one AWS Account, and [Multiple Accounts](../../../tutorials/operations-self-service-deployment/advanced-combine-deployments/2-multiple-accounts.md) for VPCs in more than one AWS Account.

## Architecture Diagram

![Multiple VPC Architecture](/aws/combine_network_architecture_multiple_vpc.png)

_NOTE: This diagram is for Combine AWS, but from a networking perspective it is analogous to Combine Azure._

## Advantages

- This architecture is simple and predictable.
- Each AWS Account can be configured independently.

## Disadvantages

- At present, User Management can be performed only in a single designated AWS Account. Combine calls this account the "User Management Account" and calls the other AWS Accounts "Follower Accounts". (See [Multiple Accounts](../../../tutorials/operations-self-service-deployment/advanced-combine-deployments/2-multiple-accounts.md).)
- Before Combine 3.15, the Alert Events for an AWS Account are displayed only on the TAP Dashboard of that AWS Account. In Combine 3.15 and later, a Follower Account stores its Alert Events in the User Management Account, so the TAP Dashboard of every AWS Account that shares a User Management Account shows the same Alert Events. (See [Multiple Accounts](../../../tutorials/operations-self-service-deployment/advanced-combine-deployments/2-multiple-accounts.md).)
- AWS spend is higher because additional infrastructure is deployed to each VPC.

## Shared Responsibilities

- None.
