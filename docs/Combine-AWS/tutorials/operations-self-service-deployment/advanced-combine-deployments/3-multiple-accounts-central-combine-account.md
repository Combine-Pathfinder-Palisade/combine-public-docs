---
title: Multiple Accounts - Central Combine Account
---

# Multiple Accounts - Central Combine Account

This page covers a single Combine Deployment, the **Central Combine Account**, that serves workloads in other AWS Accounts, the **Remote Accounts**. Combine servers run only in the Central Combine Account. Each Remote Account gets only two things: the Combine Policy CloudFormation Stack, and DNS that sends emulated endpoint traffic to the Central Combine Account over a network connection.

This guide is only for customers who have access to the Combine automation tool and perform their own build and deployment operations.

## How This Differs From Other Layouts

- **[Multiple VPCs](1-multiple-vpcs.md)** in one AWS Account share one Combine Deployment. If those VPCs share one Combine VPC, they use Step 1 and Step 3 of this page, and skip the steps for the Remote Account's IAM Roles.
- **[Multiple Accounts](2-multiple-accounts.md)** (User Management / Follower Accounts) deploys a complete, additional Combine Deployment, with its own servers, in each Follower Account.
- **Multiple Accounts - Central Combine Account** (this page) adds no Combine Deployment. Each Remote Account gets only the Combine Policy CloudFormation Stack and DNS. This scales to many AWS Accounts at a lower cost, but every Remote Account depends on the network connection to the Central Combine Account.

For the architecture of this layout, see [Topology - Multiple VPC - Central Combine VPC](../../../start-here/7-network-architecture/2-network-topology/3-topology-multiple-vpc-central-combine-vpc.md).

## How It Works

1. **DNS.** In each Remote VPC, the emulated endpoint names (for example, the C2S endpoints) resolve to the internal Load Balancers of the Central Combine VPC. (See [Step 3](#step-3-configure-dns).)
2. **Network.** The Remote VPC reaches those internal Load Balancers over a Transit Gateway or VPC Peering connection. (See [Step 1](#step-1-connect-the-networks).)
3. **IAM.** The Central Combine Account's Endpoint Server signs each emulated request with an IAM Role in the Remote Account: the Role of the EC2 Instance or Lambda Function that made the request, or else the Default Role, which it assumes **by name** in the Remote Account. The Combine Policy CloudFormation Stack in the Remote Account creates the `WLDEVELOPER` Default Roles and the other Combine Roles, and makes them trust the Central Combine Account. (See [Step 2](#step-2-deploy-the-combine-policy-in-each-remote-account).)
4. **Users.** TAP runs only in the Central Combine Account. Users reach the Remote Account's Roles through TAP Role Mappings that you add. (See [Step 4](#step-4-map-the-remote-accounts-roles-in-tap).)
5. **Alert Events.** The Central Combine Account's TAP Dashboard shows the Alert Events of every Remote Account. Each Alert Event records the AWS Account ID of the workload that made the request. To show a User Group only the Alert Events of some Remote Accounts, add their AWS Account IDs to the User Group's **Workload AWS Account IDs** filter (**AWS Account IDs** before Combine 3.15).

Limitations:

- This layout cannot proxy EKS Cluster traffic unless each EKS Cluster has a public API Endpoint.
- A Remote VPC's internet-bound traffic passes through the Combine AirGap Layer only when a Transit Gateway sends it through the Central Combine VPC. VPC Peering and PrivateLink cannot do this.
- An AWS Account cannot be both a Remote Account and a Follower Account. The Combine Policy CloudFormation Template refuses to set both.
- A Central Combine Account cannot be a Follower Account.

## Prerequisites

- **The Central Combine Account is fully built**, with the `build` command, as an ordinary Combine Deployment. (See the [Combine Deployment Process](../how-to-combine-deployment.md).)
- **The same host partition.** Every Remote Account is in the same host partition (for example, AWS Commercial) as the Central Combine Account.
- **The same Region.** Place each Remote VPC in the Region of the Central Combine VPC. A Combine VPC emulates the Region it is hosted in, and a Route 53 Profile serves only VPCs in its own Region.
- **Non-overlapping CIDR Blocks.** The CIDR Blocks of each Remote VPC must not overlap the Central Combine VPC's CIDR Blocks or each other.
- **Permissions in each Remote Account** to create a CloudFormation Stack that creates IAM Roles and Managed Policies (`CAPABILITY_NAMED_IAM`), and to create Route 53 Private Hosted Zones or associate a Route 53 Profile.

Record these values from the Central Combine Account:

- Its AWS Account ID and Shard ID (`clientAccountId` and `shardId` in its `clients.json` profile).
- The Parameters of its Combine Policy CloudFormation Stack (`Combine-Policy`, or `Combine-<ShardId>-Policy`).
- The Parameters and Outputs of its Combine VPC CloudFormation Stack.

## Step 1: Connect the Networks

Each Remote VPC must be able to reach the internal TAP and Endpoints Load Balancers in the Central Combine VPC, and the Central Combine VPC must be able to route replies back. Choose the interconnect that fits your network:

| Interconnect | Use it when | AirGap Layer for Remote workloads |
| --- | --- | --- |
| [Transit Gateway, Combine-managed routes](#option-a-transit-gateway-with-combine-managed-routes) | One Transit Gateway, up to three Remote CIDR Blocks, and a Combine VPC whose subnets Combine builds | Yes |
| [Transit Gateway, your own routing](#option-b-transit-gateway-with-your-own-routing) | More than one Transit Gateway, more than three CIDR Blocks, a shared networking account, or any arrangement Option A does not fit | Yes, if you route it |
| [VPC Peering](#option-c-vpc-peering) | A few Remote VPCs and no Transit Gateway | No |
| PrivateLink | You cannot route between the VPCs. (See [Supported VPC Interconnects](../../../start-here/7-network-architecture/2-network-topology/3-topology-multiple-vpc-central-combine-vpc.md#supported-vpc-interconnects).) | No |

### Security Groups

Whichever interconnect you use, allow the Remote CIDR Blocks through the Central Combine VPC's Security Groups. Set these Parameters on the Central Combine VPC Stack:

| Parameter | What it does |
| --- | --- |
| `AttachedVpcsTransitGatewayCidrBlockA`, `AttachedVpcsTransitGatewayCidrBlockB`, `AttachedVpcsTransitGatewayCidrBlockC` | Combine adds each CIDR Block to the Security Groups of the internal Endpoints Load Balancer and the TAP Servers. It does this whether or not you also set `AttachedVpcsTransitGatewayId`, so set them for every interconnect. |
| `EndpointsInternalAccessSecurityGroupId` | A Security Group of your own that Combine attaches to the internal Endpoints Load Balancer and the Endpoint Servers, in addition to its own. Use it to allow more networks than the three CIDR Blocks above. Allow TCP `80` and `443` from your Remote CIDR Blocks. |

The TAP Servers' Security Group has no override Parameter. Unless TAP's default external access is enabled, it accepts only the Combine VPC's own CIDR Blocks and the three `AttachedVpcsTransitGatewayCidrBlock` values, so if you have more than three Remote networks, summarize them into three or fewer CIDR Blocks.

To change a Parameter of an existing Combine VPC CloudFormation Stack, update the stack in the AWS CloudFormation Console and keep its current template. Also add the Parameter to the stack's entry in `combineVPCStacks` in `clients.json`, so a later rebuild of the stack uses the same value.

### Option A: Transit Gateway With Combine-Managed Routes

Set `AttachedVpcsTransitGatewayId` to your Transit Gateway ID, and `AttachedVpcsTransitGatewayCidrBlockA` through `C` to the Remote CIDR Blocks. Combine then adds these routes to its own Route Tables (each name is prefixed with `<ShardId>-` if you set a Shard ID):

| Route Table | Subnets | Route Combine adds for each CIDR Block | Purpose |
| --- | --- | --- | --- |
| `<VpcName>-I-Private` | Combine Private Subnets (TAP and Endpoint Servers, internal Load Balancers) | Transit Gateway | Replies to Remote workloads. |
| `<VpcName>-I-Public` | Combine Public Subnets (Combine NAT Gateway, external Load Balancers) | Transit Gateway | Replies to Remote traffic that leaves through the Combine NAT Gateway. |
| `<VpcName>-I-Firewall-Private` | Private Combine Firewall Subnet | Transit Gateway | Replies after inspection by the Private Combine Firewall. |
| `<VpcName>-I-Firewall` | Private Combine Firewall NAT Subnet | Private Combine Firewall VPC Endpoint | Sends replies from the internet back through the Private Combine Firewall. |

Combine adds these routes only to Route Tables it builds, in a VPC with public internet access. If the Central Combine VPC has no Internet Gateway, or is a [wrapped VPC](../../../start-here/10-advanced-features/vpc-wrapping.md) whose subnets you build yourself (`VpcCombineNetworkingBuild` set to `false`), use [Option B](#option-b-transit-gateway-with-your-own-routing).

You create and maintain everything else:

1. **Attach the Central Combine VPC to the Transit Gateway.** Place the attachment in subnets of your choosing in the Central Combine VPC. If the attachment spans more than one Availability Zone, enable appliance mode on it, as AWS recommends for a VPC that holds a stateful firewall.
2. **Route the attachment subnets.** Traffic from a Remote VPC to the Combine Load Balancers needs only the VPC's `local` route. To also place Remote workloads behind the Combine AirGap Layer, route `0.0.0.0/0` from the attachment subnets to the Private Combine Firewall, for example by associating them with the `<VpcName>-Customer-Airgap-Private` Route Table.
3. **Attach each Remote VPC to the Transit Gateway**, sharing the Transit Gateway through AWS RAM if it is in a different AWS Account.
4. **Configure the Transit Gateway Route Tables.** Route each Remote CIDR Block to its Remote VPC's attachment, and route the Central Combine VPC's CIDR Block (or `0.0.0.0/0`, to send Remote internet-bound traffic through the AirGap Layer) to the Central Combine VPC's attachment.
5. **Route the Remote VPCs.** In each Remote VPC's Route Tables, route the Central Combine VPC's CIDR Block (or `0.0.0.0/0`) to the Transit Gateway.

### Option B: Transit Gateway With Your Own Routing

Use this option for arrangements that Option A does not fit, for example Remote networks behind a pair of Transit Gateways, an inspection VPC, a Transit Gateway owned by a shared networking account, or more than three Remote CIDR Blocks.

Leave `AttachedVpcsTransitGatewayId` blank, so Combine adds no Transit Gateway routes, and still set the [Security Groups](#security-groups). Then give the Central Combine VPC the routes from the Option A table yourself, with the Transit Gateway that leads to each Remote network as the target. For example, with two Transit Gateways, route each Remote CIDR Block to whichever Transit Gateway leads to it. Also complete steps 1 to 5 of Option A.

To control these routes completely, give Combine your own Route Tables with the Route Table Override Parameters. Combine then associates its subnets with your Route Table instead of its own, so your Route Table must also carry the default route that Combine would have created:

| Parameter | Subnets | Default route you must provide | Remote routes to add |
| --- | --- | --- | --- |
| `VpcCombineSubnetsPrivateRouteTable` | Combine Private Subnets | `0.0.0.0/0` to the Combine NAT Gateway (Stack Output `CombineSubnetPrivateNatGateway`) | Each Remote CIDR Block to its Transit Gateway |
| `VpcCombineSubnetsPublicRouteTable` | Combine Public Subnets | `0.0.0.0/0` to the Internet Gateway | Each Remote CIDR Block to its Transit Gateway |
| `CombineFirewallPrivateRouteTablePrivate` | Private Combine Firewall Subnet | `0.0.0.0/0` to the Private Combine Firewall NAT Gateway (Stack Output `CombineFirewallPrivateNatGateway`) | Each Remote CIDR Block to its Transit Gateway |
| `CombineFirewallPrivateRouteTablePublic` | Private Combine Firewall NAT Subnet | `0.0.0.0/0` to the Internet Gateway | Each Remote CIDR Block to the Private Combine Firewall VPC Endpoint |
| `CombineFirewallPublicRouteTable` | Public Combine Firewall Subnet | `0.0.0.0/0` to the Internet Gateway | None |
| `IngressRouteTableOverride` | The VPC's Ingress Route Table | One route per public subnet to the Public Combine Firewall VPC Endpoint. (See [Configure AirGap Layer](../../operations/firewall-airgap/how-to-configure-airgap-layer.md#public-firewall-configuration).) | None |

The NAT Gateways and the Private Combine Firewall VPC Endpoint exist only after the Combine VPC Stack is created. Create the stack first, then build your Route Tables from its Outputs (the VPC Endpoint ID is the part after the `:` in `CombineFirewallPrivateEndpointIds`), then update the stack with the override Parameters. If the Central Combine VPC is a wrapped VPC, see also [Private Combine Firewall Routing](../../../start-here/10-advanced-features/vpc-wrapping.md#private-combine-firewall-routing).

If you instead add routes by hand to Combine's own Route Tables, CloudFormation leaves them in place, but check them after each upgrade.

### Option C: VPC Peering

1. **Create a VPC Peering connection** between each Remote VPC and the Central Combine VPC, and accept it in the other AWS Account. VPC Peering is not transitive, so each Remote VPC needs its own connection.
2. **Route the Central Combine VPC.** Add a route for each Remote CIDR Block to its Peering connection in the `<VpcName>-I-Private` Route Table, or in your own Route Table set as `VpcCombineSubnetsPrivateRouteTable`. The TAP and Endpoint Servers and the internal Load Balancers are in these subnets.
3. **Route each Remote VPC.** Route the Central Combine VPC's CIDR Block to the Peering connection.
4. **Set the [Security Groups](#security-groups)**, and leave `AttachedVpcsTransitGatewayId` blank.

VPC Peering carries traffic between the two VPCs only. AWS does not route a Remote VPC's internet-bound traffic through the Central Combine VPC's NAT Gateways or Firewalls over a Peering connection, so Remote workloads are not behind the Combine AirGap Layer. Control their egress in the Remote VPC.

## Step 2: Deploy the Combine Policy in Each Remote Account

The Combine Policy CloudFormation Stack creates the Combine IAM Roles and Managed Policies, including the `WLDEVELOPER` Default Roles and `Combine-[<ShardId>-]Read-Only`. In a Remote Account, it makes them trust the Central Combine Account.

1. **Get the template.** Use `combine-policy.yaml` from the same release as the Central Combine Account. It is in the `deployment/release/templates/` directory of the release package, and at `releases/<bricks-release-version>/templates/combine-policy.yaml` in the Central Combine Account's Combine DevOps bucket.
2. **Create the stack in the Remote Account.** Name it like the Central Combine Account's stack (`Combine-Policy`, or `Combine-<ShardId>-Policy`), and acknowledge `CAPABILITY_NAMED_IAM`.
3. **Set the Parameters.** Copy every Parameter value from the Central Combine Account's Combine Policy CloudFormation Stack, then change these:

| Parameter | Value |
| --- | --- |
| `RemoteAccount` | The **Central Combine Account's** AWS Account ID. Despite the Parameter's name, it identifies the Combine Deployment that serves this Remote Account, not the Remote Account itself. |
| `ShardId` | The Central Combine Account's Shard ID, unchanged. |
| `UserManagementAccount` | Blank. |
| `CombineServiceAugment`, `CombineServiceAugmentReadOnly`, `CombineOverlay`, `CombinePermissionsBoundary` | Blank, unless you created the same IAM Policy in the Remote Account. These name IAM Policies, and the automation tool creates its IAM Augment Policy and IAM Overlays only in the Central Combine Account. |

Keep `ShardId` and the emulated partition Parameters (`EnableTS`, `EnableS`, `EnableGovCloud`, and the `MappedRegion` Parameters) identical to the Central Combine Account's. The Endpoint Server assumes the Default Role by name, for example `Combine-<ShardId>-TS-WLDEVELOPER` for C2S, so the Role must have exactly the same name in the Remote Account. If the Central Combine Account overrides the Default Role (`DefaultSigningRoleTS`, `DefaultSigningRoleS`, or `DefaultSigningRoleGovCloud`), create that Role in each Remote Account too. (See [Change the Default Role](../how-to-change-default-role.md).)

When `RemoteAccount` is set, every IAM Role the stack creates trusts `arn:<partition>:iam::<central combine account id>:root`, and the stack writes no Combine Configuration Values. A Remote Account has no Combine Configuration Store.

:::info[Combine 3.15 and later]

Also set `RemoteAccountShardId` to the Central Combine Account's Shard ID. The IAM Roles then trust the Central Combine Account's `Combine-[<ShardId>-]Endpoints` and `Combine-[<ShardId>-]TAP` Roles instead of its root principal.

:::

## Step 3: Configure DNS

Each Remote VPC needs Route 53 Private Hosted Zones that resolve the emulated TAP and endpoint names to the Central Combine VPC's internal Load Balancers:

| Zone | C2S | SC2S | Points to |
| --- | --- | --- | --- |
| TAP (CAP / SCAP) | `cia.ic.gov` (`cap.cia.ic.gov`) | `nga.smil.mil` (`geoaxis.nga.smil.mil`) | The internal TAP Load Balancer |
| Endpoints | `c2s.ic.gov` | `sc2s.sgov.gov` | The internal Endpoints Load Balancer (the `ocsp` record points to the internal TAP Load Balancer) |

Both options below provide these two zones. Choose one option for each Remote VPC.

For AWS GovCloud emulation, the Combine VPC CloudFormation Stack builds neither zone. The emulated GovCloud endpoints are under `amazonaws.com` and `api.aws`, so Combine builds narrower zones (such as `us-gov-west-1.amazonaws.com`) in a separate `<VPC stack name>-DNS-GovCloud` CloudFormation Stack instead. The DNS Only template does not provide those zones, so for AWS GovCloud emulation use the Route 53 Profile of that stack ([Option B](#option-b-route-53-profile)).

### Option A: Combine VPC DNS Only Template

Deploy `combine-vpc-dns.yaml` once for each Remote VPC, in the Remote Account and in the VPC's Region. It is in the same places as `combine-policy.yaml` ([Step 2](#step-2-deploy-the-combine-policy-in-each-remote-account)). It creates the TAP and Endpoints Private Hosted Zones and associates them with that VPC.

| Parameter | Value |
| --- | --- |
| `VpcId` | The Remote VPC's ID. |
| `VpcName` | A name for the Remote VPC. It is used only in the Private Hosted Zone comments. |
| `TAPLoadBalancerDNS` | The Central Combine VPC Stack Output `CombineLoadBalancerTAPInternalDNS`. |
| `EndpointsLoadBalancerDNS` | The Central Combine VPC Stack Output `CombineLoadBalancerEndpointsInternalDNS`. |
| `DnsTapDomain`, `DnsTapAPI`, `DnsEndpointsDomain`, `DnsEndpointsServicesRegionA`, `DnsEndpointsServicesRegionB`, `DnsEndpointsServicesGlobal`, `DnsEndpointsEKS`, `DnsEndpointsOpenSearch`, `DnsEndpointsOCSP`, `DnsEndpointsNTP0` through `DnsEndpointsNTP3` | The values of the Central Combine VPC Stack Parameters of the same names. |

If the Central Combine Account's Load Balancers are replaced, update these stacks with the new Load Balancer DNS names.

### Option B: Route 53 Profile

:::info[Combine 3.14.10.3 and later]

This option requires Combine 3.14.10.3 or later in the Central Combine Account.

:::

A Route 53 Profile holds the Central Combine VPC's TAP and Endpoints Private Hosted Zones. You share it once with each Remote Account through AWS RAM, and each Remote VPC uses it after a single association. When the Central Combine VPC's DNS changes, every associated VPC sees the change. There is no stack to update in the Remote Account.

1. **Build the Profile.** Set `DnsRoute53ProfileBuild` to `true` on the Central Combine VPC Stack. The Profile is named `[<ShardId>-]<VpcName>-DNS-Partition`, and its ID is the Stack Output `CombineRoute53Profile`. It does not include the internal `combine.io` zone.

   For AWS GovCloud emulation, set `GovCloudDNSRoute53ProfileBuild` to `true` on the `<VPC stack name>-DNS-GovCloud` Stack instead (its Mode must be `Private Hosted Zone`). That Profile is named `[<ShardId>-]<VpcName>-DNS-GovCloud`, holds the GovCloud zones, and its ID is the Stack Output `CombineRoute53ProfileGovCloud`.
2. **Share the Profile.** In the Central Combine Account, open the AWS RAM Console, choose **Create resource share**, choose the **Route 53 Profiles** resource type, select the Profile, and add each Remote Account ID as a principal. To get the Profile's ARN for the AWS CLI, run `aws route53profiles get-profile --profile-id <profile id>`.
3. **Accept the share.** If the Remote Account is outside your AWS Organization, or your Organization does not have RAM sharing enabled, accept the invitation in the Remote Account's AWS RAM Console under **Shared with me**.
4. **Associate each Remote VPC.** In the Remote Account, in the Route 53 Console under **Profiles**, select the Profile and associate the VPC, or run:

   ```bash
   aws route53profiles associate-profile --profile-id <profile id> --resource-id <remote vpc id> --name <association name>
   ```

Before you choose this option, consider:

| Consideration | Details |
| --- | --- |
| Cost | AWS charges the Central Combine Account about USD 0.75 per hour (about USD 540 per month) in each Region once a Profile has a VPC association. That covers up to 100 associations, including those in Remote Accounts. The DNS Only template costs about USD 0.50 per Hosted Zone per month. See [Amazon Route 53 Pricing](https://aws.amazon.com/route53/pricing/). |
| Region | A Profile serves only VPCs in its own Region. |
| Precedence | When a VPC has its own Private Hosted Zone for the same name, the VPC's zone wins. Delete any DNS Only stack from a Remote VPC before you associate the Profile. |
| Limit | A VPC can be associated with at most two Profiles. |
| AWS GovCloud emulation | Use the Profile of the `<VPC stack name>-DNS-GovCloud` Stack (step 1). The Combine VPC Stack's Profile is empty for AWS GovCloud emulation. |

## Step 4: Map the Remote Account's Roles in TAP

TAP runs only in the Central Combine Account, and the automation tool does not create TAP Role Mappings for a Remote Account. In the Central Combine Account's TAP, add a TAP Role Mapping for each Remote Account Role that users need, for example `Combine-<ShardId>-TS-WLDEVELOPER` in the Remote Account. Give each Remote Account a distinct Account Label, then assign the Roles to users. (See [Add TAP Role Mappings](../../administration/how-to-add-tap-role-mappings.md).)

## Step 5: Verify

From an EC2 Instance in a Remote VPC whose clients trust the Combine Certificate Authority:

1. **DNS.** Look up an emulated endpoint name, for example `nslookup sts.<emulated region>.<DnsEndpointsDomain>`. It must return private IP Addresses in the Central Combine VPC.
2. **Network.** Run `curl -sv https://sts.<emulated region>.<DnsEndpointsDomain>/` (or the equivalent for your client). A TLS handshake with the Combine Endpoint Server certificate shows the route and Security Groups work.
3. **IAM.** Run `aws sts get-caller-identity --region <emulated region>`. The returned ARN must name a Role in the Remote Account. The Central Combine Account's Endpoint Server logs record `Request Authorization: Authorized by Role [<role name>] in AWS Account [<remote account id>].` (See [View Combine Logs](../../operations/how-to-view-combine-logs.md#endpoint-logs).)
4. **TAP.** Sign in to the Central Combine Account's TAP and open AWS Console access for one of the Remote Account's Roles.

## Upgrading

The automation tool upgrades only the Central Combine Account. After you upgrade it:

1. Update the Combine Policy CloudFormation Stack in each Remote Account with the new release's `combine-policy.yaml`, keeping its Parameter values. The Combine IAM Policies change between releases, and a Remote Account that keeps the old ones emulates the old release.
2. If you use the DNS Only template, check the release notes for changes to `combine-vpc-dns.yaml` and update each Remote VPC's stack if it changed. A Route 53 Profile needs no change.

## Removing a Remote Account

1. Remove its DNS: delete each `combine-vpc-dns.yaml` stack, or disassociate each Remote VPC from the Route 53 Profile and remove the Remote Account from the RAM resource share.
2. Delete its TAP Role Mappings in the Central Combine Account's TAP.
3. Delete the Combine Policy CloudFormation Stack in the Remote Account.
4. Remove its network connection, its routes, and its CIDR Blocks from the Central Combine VPC Stack's Parameters.

## Troubleshooting

- **Emulated names do not resolve, or resolve to public AWS addresses.** The Remote VPC has no DNS for the emulated domains. Check that the DNS Only stack exists in the VPC's Region, or that the VPC is associated with the Route 53 Profile. A Private Hosted Zone of the same name associated directly with the VPC takes precedence over the Profile.
- **Connections time out.** Check the routes in both directions (Remote VPC, Transit Gateway Route Tables, and the Central Combine VPC's Route Tables), the `AttachedVpcsTransitGatewayCidrBlock` Parameters or your `EndpointsInternalAccessSecurityGroupId`, and any Network ACLs.
- **TLS errors.** The client does not trust the Combine Certificate Authority.
- **`Could not assume Default Role in AWS Account [<remote account id>]` in the Endpoint Server logs.** The Remote Account has no Combine Policy CloudFormation Stack, its `ShardId` differs from the Central Combine Account's (so the Role name differs), or its `RemoteAccount` Parameter is not the Central Combine Account's AWS Account ID.
