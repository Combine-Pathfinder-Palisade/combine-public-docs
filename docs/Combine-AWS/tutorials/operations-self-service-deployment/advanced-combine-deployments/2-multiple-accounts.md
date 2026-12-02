---
title: Multiple Accounts
---

# Multiple Accounts

This page covers a Combine Deployment in more than one AWS Account, where each AWS Account has its own complete Combine Deployment and one of them, the **User Management Account**, holds the users for all of them. Each other Combine Deployment is a **Follower Account**.

This guide is only for customers who have access to the Combine automation tool and perform their own build and deployment operations.

## How This Differs From Other Layouts

- **[Multiple VPCs](1-multiple-vpcs.md)** in one AWS Account share one Combine Deployment. Adding a VPC adds a Combine VPC CloudFormation Stack, or a network connection and DNS. It does not add a Combine Deployment.
- **Multiple Accounts** (this page) needs a complete, additional Combine Deployment in each Follower Account: its own Combine, Combine Policy, and Combine VPC CloudFormation Stacks, its own TAP and Endpoint Servers, and its own `clients.json` profile. Each AWS Account emulates its own Region with its own servers.
- **[Multiple Accounts - Central Combine Account](3-multiple-accounts-central-combine-account.md)** deploys Combine servers in one AWS Account only. Each additional AWS Account (a Remote Account) gets only the Combine Policy CloudFormation Stack and DNS, and sends its traffic to the Central Combine Account over a network connection.

For the architecture of this layout, see [Topology - Multiple VPC](../../../start-here/7-network-architecture/2-network-topology/2-topology-multiple-vpc.md).

## How It Works

By default, a Combine Deployment is self contained. TAP keeps its Users, Groups, Servers, and TAP Role Mappings in the Combine DynamoDB Tables in its own AWS Account, and keeps its own Certificate Authority chain.

A Follower Account is still a complete Combine Deployment, but it uses the User Management Account's DynamoDB Tables for its Users, Groups, Servers, and TAP Role Mappings, and the User Management Account's Certificate Authority chain. As a result:

- You create a user and issue its certificate once, in the User Management Account. The user signs in to the TAP Dashboard of the User Management Account and of every Follower Account with the same certificate.
- The Users and Groups pages of a Follower Account's TAP Dashboard are disabled and display "User Management is disabled". Manage users in the User Management Account's TAP Dashboard. TAP Role Mappings can be edited from either TAP Dashboard, and are always stored in the User Management Account.
- The `create_admin_user` and `reissue_admin_certificate` Combine Commands refuse to run with a Follower Account's profile. Run them with the User Management Account's profile.
- Before Combine 3.15, Alert Events are displayed only on the TAP Dashboard of the AWS Account that raised them.

:::info[Combine 3.15 and later]

A Follower Account also stores its Alert Events in the User Management Account, so the TAP Dashboard of the User Management Account and of every Follower Account shows the same Alert Events. Each Alert Event records the **Combine Account** that raised it: the AWS Account ID and Shard ID that Combine runs in.

- To show a User Group only the Alert Events of some Combine Accounts, select them in the User Group's **Combine Accounts** filter in the User Management Account's TAP Dashboard. The filter appears when more than one Combine Account shares the User Management Account, and lists each one by its Customer Name. (See [Operating Notes](#operating-notes).)
- **Delete Alert Events** in TAP Settings deletes the Alert Events of every Combine Account, from whichever TAP Dashboard you use.

:::

A Follower Account's TAP and Endpoint Servers reach the User Management Account through a **Follower principal**, an IAM Role or IAM User in the User Management Account. They also make their cross account Role assumptions through it, so the AWS Accounts your workloads use need to trust only the User Management Account. (See [Cross Account Role Assumption](#cross-account-role-assumption).)

_NOTE: The automation tool's `clients.json` fields and some of its messages call the User Management Account the "leader" (for example, `leaderAccountRoleArn`)._

## Requirements

- **The same host partition.** The User Management Account and every Follower Account must be in the same host partition. Combine builds the User Management Account's ARNs with the Follower Account's own partition, so a User Management Account in AWS Commercial and a Follower Account in AWS GovCloud (or the reverse) cannot work.
- **Any Master Region.** A Follower Account's Master Region does not need to match the User Management Account's. You give the User Management Account's Master Region separately (`userManagementMasterRegion`).
- **Separate Shards are allowed.** The User Management Account and a Follower Account may be separate Shards in the same AWS Account. In that case the User Management Account's AWS Account ID is also the Follower Account's.
- **Not also a Remote Account.** An AWS Account cannot be both a Follower Account and a Remote Account of a [Central Combine Account](3-multiple-accounts-central-combine-account.md). The Combine Policy CloudFormation Template refuses to set both. A Follower Account also cannot serve as a Central Combine Account.

## Configure the User Management Account

### Step 1: Build the User Management Account

The User Management Account is an ordinary Combine Deployment. Build it with the `build` command as described in the [Combine Deployment Process](../how-to-combine-deployment.md#performing-deployment-new-account), with `hasUserManagementAccount` set to `false` in its `clients.json` profile. Nothing in its profile changes when you add Follower Accounts.

The User Management Account must be fully built before you add a Follower Account:

- A Follower Account's build reads the User Management Account's Certificate Authority chain.
- The User Management Account's Combine CloudFormation Stack creates the Managed Policy that the Follower principal needs.
- The User Management Account's build creates the Admin User. A Follower Account's build does not create an Admin User, so you use a User Management Account administrator to give users access to the Follower Account.

Record these values from the User Management Account's `clients.json` profile:

- Its AWS Account ID (`clientAccountId`).
- Its Shard ID (`shardId`), if it has one.
- Its Master Region (`masterRegion`).

### Step 2: Create the Follower Principal

The Follower Account's TAP and Endpoint Servers reach the User Management Account's DynamoDB Tables and Secrets, and make Role assumptions, through a principal in the User Management Account. The Combine CloudFormation Templates do not create this principal. They create only the Managed Policy to attach to it:

- `CombinePolicyFollowerAccount` in a User Management Account with no Shard ID.
- `CombinePolicy<ShardId>FollowerAccount` in a User Management Account with a Shard ID (use the User Management Account's Shard ID, for example `CombinePolicyMainFollowerAccount`).

The Policy allows `sts:AssumeRole` on any Role, `dynamodb:*` on the User Management Account's `combine-*` Tables in its Master Region, and `secretsmanager:*` on its `combine/*` Secrets.

Create the principal before you build a Follower Account, because the Follower Account's servers start using it as soon as the build launches them. Use an IAM Role where your environment allows it. Every Follower Account can share one Role or IAM User, as long as the Role's Trust Policy trusts each Follower Account.

#### Option A: IAM Role

Create an IAM Role in the User Management Account:

- Choose any name, for example `Combine-I-Follower-Role`. You enter this **name** (not the ARN) as `followerConfigRole`. Combine builds the Role ARN as `arn:<partition>:iam::<user management account id>:role/<followerConfigRole>`, so if you create the Role with a path, include the path in `followerConfigRole` (for example, `combine/Combine-I-Follower-Role`).
- Attach the `CombinePolicy[<ShardId>]FollowerAccount` Managed Policy.
- Give it a Trust Policy that trusts the Follower Account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<follower account id>:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

(Use `arn:aws-us-gov:` instead of `arn:aws:` if your Combine Deployments are hosted in AWS GovCloud.)

The Follower Account's servers assume this Role with their Instance Profile credentials and the Role Session Name `CombineUserManagementAccount`. TAP Servers run as the `Combine-TAP` Role and Endpoint Servers run as the `Combine-Endpoints` Role (`Combine-<ShardId>-TAP` and `Combine-<ShardId>-Endpoints` if the Follower Account has a Shard ID). Both already have permission to call `sts:AssumeRole`.

:::info[Combine 3.15 and later]

The Follower Account's Alerts Event Ingest Lambda Function also assumes this Role, to store Alert Events in the User Management Account. It runs as the `Combine-I-Alerts-Event-Ingest` Role (`Combine-<ShardId>-I-Alerts-Event-Ingest` if the Follower Account has a Shard ID) and uses the same Role Session Name.

:::

To trust only the Roles that need it, add a condition:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<follower account id>:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "ArnEquals": {
          "aws:PrincipalArn": [
            "arn:aws:iam::<follower account id>:role/Combine-<ShardId>-TAP",
            "arn:aws:iam::<follower account id>:role/Combine-<ShardId>-Endpoints",
            "arn:aws:iam::<follower account id>:role/Combine-<ShardId>-I-Alerts-Event-Ingest"
          ]
        }
      }
    }
  ]
}
```

:::warning

In Combine 3.15 and later, if the condition leaves out the Alerts Event Ingest Lambda Function's Role, every Alert Event that the Follower Account raises is dropped. Listing that Role is harmless on earlier releases, so add it before you upgrade a Follower Account to Combine 3.15 or later.

:::

Use the condition rather than listing the Role ARNs as the `Principal`. The Follower Account's Roles do not exist until its build creates them, and IAM does not accept a Role ARN as a `Principal` if that Role does not exist.

_NOTE: With a Role, the credentials that the Follower Account's TAP issues to users come from a chained Role session, which AWS limits to one hour. Keep the Follower Account's `combine.tap.users.session.duration.limit`, `combine.tap.users.session.duration.default`, and `combine.tap.users.session.dashboard.duration.default` Configuration Values at their default of `3600` or less._

#### Option B: IAM User

Create an IAM User in the User Management Account (for example, `combine-follower`), attach the `CombinePolicy[<ShardId>]FollowerAccount` Managed Policy, and create an Access Key for it. You enter the Access Key ID as `followerConfigKey` and the Secret Access Key as `followerConfigKeySecret`.

An Access Key is a long lived credential. The build stores it in the Follower Account's Secrets Manager, and you must rotate it. (See [Rotating the Follower Credentials](#rotating-the-follower-credentials).)

:::info[Combine 3.15 and later]

The Follower Account's Combine Policy CloudFormation Stack trusts the Follower principal by its ARN. Record the ARN of the Role or IAM User you created here. You enter it as `userManagementFollowerPrincipal` in the Follower Account's profile.

:::

### Step 3: Give the Automation Tool Access to the User Management Account

While it runs a command with a Follower Account's profile, the tool also needs credentials in the User Management Account. These are separate from the Follower principal in Step 2. Set one of these in the Follower Account's profile:

- `leaderAccountRoleArn` - ARN of a Role in the User Management Account. This is typically the User Management Account's own `Combine-Provisioning-Role`.
- `leaderAccountKey`, `leaderAccountKeySecret`, and optionally `leaderAccountSessionToken` - AWS Credentials for the User Management Account.

The tool assumes `leaderAccountRoleArn` with its **local** credentials (the `localAwsProfile` profile if set, otherwise the standard AWS credential chain), which are the same credentials it uses to assume `clientRoleArn`. It does not use the Follower Account's `clientRoleArn` credentials for this. The Role's Trust Policy must therefore allow the principal that runs the tool. For a `Combine-Provisioning-Role` deployed from `combine-provisioning.yaml`, the trusted Account is set by the `PrincipalAccount` and `PrincipalAccountNumberOverride` Parameters. (See [Shared Role](../../../start-here/3-before-deployment-shared-role.md).)

During a Follower Account build the tool does the following in the User Management Account, all in its Master Region. The `<shard id>` elements are the User Management Account's Shard ID, in lower case, and are present only when it has one.

| Service | Action | Resource |
| --- | --- | --- |
| S3 | `GetObject` | `ca.key.pem`, `ca.cert.pem`, `signer.key.pem`, and `signer.cert.pem` under `certificates/` in the `combine-[<shard id>-]devops-<account id>-<master region>` bucket |
| Secrets Manager | `GetSecretValue` | `combine/[<shard id>/]configuration/certificates/ca/root/password` and `combine/[<shard id>/]configuration/certificates/ca/signer/password` |
| DynamoDB | `UpdateItem` | The `combine-[<shard id>-]configuration-sequences` Table |
| DynamoDB | `PutItem` | The `combine-[<shard id>-]aws-roles` Table |

The User Management Account's `Combine-Provisioning-Role` already has these permissions, unless its Combine Provisioning CloudFormation Stack sets `ReadOnlyMode` to `true`. In that case use a different Role or set `ReadOnlyMode` to `false` while you add a Follower Account.

Every command, not only `build`, obtains User Management Account credentials when `hasUserManagementAccount` is `true`, so keep these fields in the Follower Account's profile for later `upgrade` and `instance_refresh` runs.

## Add a Follower Account

### Step 1: Add a Profile for the Follower Account to `clients.json`

**A Follower Account needs its own entry in `clients.json`.** Each top-level key in `clients.json` is a separate profile, and you run every Combine Command against one profile with `--config-store-profile`. Add a new profile for the Follower Account next to the User Management Account's existing profile. Do not add the Follower Account's fields to the User Management Account's profile, and do not change the User Management Account's profile.

The Follower Account's profile is a complete profile, with its own `clientAccountId`, `clientRoleArn`, `shardId`, `combineVPCStacks`, and the other fields of the [`clients.json` Schema](../how-to-combine-deployment.md#clientsjson-schema), plus the Follower fields below. The following example shows the User Management Account's existing profile next to a new Follower Account's profile, so you can see which User Management Account values the Follower Account refers to:

```json
{
  "myUserManagementEnvironment": {
    "region": "us-east-1",
    "masterRegion": "us-east-1",
    "clientAccountId": "111122223333",
    "clientRoleArn": "arn:aws:iam::111122223333:role/Combine-Provisioning-Role",
    "shardId": "Main",
    "hasUserManagementAccount": "false",
    "emulatedPartitionId": "AWS_C2S",
    "certificateName": "Main",
    "bucketEncryptionKey": "",
    "bucketSetBlockPublicAccess": "true",
    "combineStackParameters": {},
    "combinePolicyStackParameters": {},
    "combineVPCStacks": {
      "Combine-Main-VPC": {}
    },
    "configuration": []
  },
  "myFollowerEnvironment": {
    "region": "us-east-1",
    "masterRegion": "us-east-1",
    "clientAccountId": "444455556666",
    "clientRoleArn": "arn:aws:iam::444455556666:role/Combine-Provisioning-Role",
    "shardId": "DMZ",
    "hasUserManagementAccount": "true",
    "userManagementAccountId": "111122223333",
    "userManagementShardId": "Main",
    "userManagementMasterRegion": "us-east-1",
    "leaderAccountRoleArn": "arn:aws:iam::111122223333:role/Combine-Provisioning-Role",
    "followerConfigRole": "Combine-I-Follower-Role",
    "tapMissionName": "AWS-TS-DMZ",
    "emulatedPartitionId": "AWS_C2S",
    "certificateName": "DMZ",
    "bucketEncryptionKey": "",
    "bucketSetBlockPublicAccess": "true",
    "combineStackParameters": {},
    "combinePolicyStackParameters": {},
    "combineVPCStacks": {
      "Combine-DMZ-VPC": {}
    },
    "configuration": []
  }
}
```

The Follower-specific fields are:

| Field | Required | Value |
| --- | --- | --- |
| `hasUserManagementAccount` | Yes | `true` |
| `userManagementAccountId` | Yes | The User Management Account's AWS Account ID. |
| `userManagementShardId` | Yes, may be blank | The User Management Account's Shard ID, or `""` if it has none. If the field is left out the tool prompts for it. |
| `userManagementMasterRegion` | Yes | The User Management Account's Master Region. |
| `leaderAccountRoleArn` | One of these two | See [Step 3](#step-3-give-the-automation-tool-access-to-the-user-management-account). |
| `leaderAccountKey` / `leaderAccountKeySecret` / `leaderAccountSessionToken` | One of these two | See [Step 3](#step-3-give-the-automation-tool-access-to-the-user-management-account). Include `leaderAccountSessionToken` as `""` if you have no Session Token, or the tool prompts for it. |
| `tapMissionName` | Yes | A short name for this Follower Account. |
| `followerConfigRole` | One of these two | The Role **name** from [Option A](#option-a-iam-role). |
| `followerConfigKey` / `followerConfigKeySecret` | One of these two | The Access Key from [Option B](#option-b-iam-user). |

`tapMissionName` becomes the Account Label of every TAP Role Mapping the build creates for this Follower Account. It is how users and administrators tell this Follower Account's Roles apart in TAP, and the CAP API looks up a Role by partition, agency, Account Label, and Role Label. Use a value that no other Follower Account uses, and do not use `CCustomer`, which is the Account Label that the User Management Account's own build gives its TAP Role Mappings. The TAP Dashboard groups Roles by Account Label, so a duplicate value can hide one Follower Account's Roles behind another's.

For `tapMissionName`, `leaderAccountRoleArn`, and the `followerConfig...` fields a blank value counts as missing, and the tool prompts for what it needs. If you set both `followerConfigRole` and the Access Key pair, the build stores both and the Access Key pair is the one used at runtime.

If the Follower Account is deployed in more than one Region, each Region has its own profile, and each of those profiles needs the same Follower fields. (See [Multi-Region Deployment](../how-to-deploy-multiple-regions.md).)

:::info[Combine 3.15 and later]

Also set `userManagementFollowerPrincipal` to the ARN of the Follower principal from [Step 2](#step-2-create-the-follower-principal) (for example, `arn:aws:iam::111122223333:role/Combine-I-Follower-Role`). It is required. The tool passes it to the Follower Account's Combine Policy CloudFormation Stack as the `UserManagementAccountPrincipal` Parameter, and every IAM Role that stack creates trusts that principal (and the Follower Account's own `Combine-[<ShardId>-]Endpoints` and `Combine-[<ShardId>-]TAP` Roles) instead of the User Management Account's root principal.

:::

### Step 2: Run the Build

Run the `build` command with the Follower Account's profile:

```bash
java -classpath "deployment/lib/*:deployment/combine-aws-account-automation.jar" -Dcombine.configuration.partitions.localFile=deployment/release/configuration/cloud-partitions.json com.sequoia.combine.accounts.CombineCommandExecutor build --config-store-profile myFollowerEnvironment --bricks-release-version bricks_v_x_x_x
```

The build performs the normal steps (see [Performing Deployment (New Account)](../how-to-combine-deployment.md#performing-deployment-new-account)) with these differences:

- **User Management Account access.** At startup the tool assumes `leaderAccountRoleArn` (Role Session Name `CombineProvisioning`) or uses the User Management Account Access Key.
- **Certificate Authority.** Instead of generating a new Certificate Authority chain, the tool loads the User Management Account's root and signer certificates and keys (`Loading certificates from user management account...`), copies them into the Follower Account's Combine DevOps bucket, and issues the Follower Account's TAP and Endpoint Server certificates with the User Management Account's signer. It does not write Certificate Authority password Secrets in the Follower Account; the Follower Account's servers read them from the User Management Account.
- **Follower credential Secrets.** It writes the Step 2 values to Secrets Manager in the Follower Account's Master Region as `combine/[<shard id>/]configuration/integrations/userManagementAccount/role`, or `.../credentials/key` and `.../credentials/key/secret` for an Access Key (`<shard id>` is the Follower Account's, in lower case).
- **Combine CloudFormation Stack.** It passes the `UserManagementAccount`, `UserManagementAccountMasterRegion`, `UserManagementShardId`, and `UserManagementShardIdLowerCase` Parameters. The stack writes them as the `combine.account.userManagement`, `combine.account.userManagement.region.master`, and `combine.account.userManagement.shardId` Configuration Values. The Follower Account's TAP and Endpoint Servers use these to find the User Management Account and the names of its Tables.
- **Combine Policy CloudFormation Stack.** It passes the `UserManagementAccount` Parameter. Every IAM Role the stack creates, such as the `WLDEVELOPER` Roles and `Combine-[<ShardId>-]Read-Only`, then also trusts `arn:<partition>:iam::<user management account id>:root`.
- **TAP Role Mappings.** `Generating TAP Role Mappings...` writes the emulated partition's default TAP Role Mappings to the User Management Account's `combine-[<shard id>-]aws-roles` Table. Each has the Follower Account's AWS Account ID, `tapMissionName` as the Account Label, the Follower Account's IAM Role Name (for example `Combine-DMZ-TS-WLDEVELOPER` for C2S), and the Follower Account's `emulatedPartitionId` as the Environment. They are not assigned to any user.
- **No Admin User.** The build does not create an Admin User or download an `admin.zip` bundle.

### Step 3: Verify and Give Users Access

1. **Check the build output.** Look for `Loading certificates from user management account...` and `Generating TAP Role Mappings...`, and check that neither `Was not able to assume role` nor `Could not create default AWS Role mappings for CAP/SCAP!` appears.
2. **Check the Secrets.** In the Follower Account, confirm that the credential Secret exists in the Follower Account's Master Region:

   ```bash
   aws secretsmanager describe-secret --region us-east-1 --secret-id combine/dmz/configuration/integrations/userManagementAccount/role
   ```

   (For an Access Key, check `.../credentials/key` and `.../credentials/key/secret`.) Combine 3.14.10.3 and later stop the build with `Could not write Secret` if they cannot write a Secret. Earlier releases continue without it, so this check matters. You can also confirm that the Follower Account's `combine.account.userManagement` Configuration Value is the User Management Account's AWS Account ID. (See [Edit Combine Configuration Values](../../operations/how-to-edit-combine-configuration.md).)
3. **Find the new TAP Role Mappings in the User Management Account's TAP.** Sign in to the User Management Account's TAP as an administrator, and choose **Admin Settings**, then **TAP Role Mapping**. On the **AWS Roles** page, search for the `tapMissionName` value. The Follower Account's Roles are listed with it as the Account Label. (See [Add TAP Role Mappings](../../administration/how-to-add-tap-role-mappings.md).)
4. **Assign the Roles to users.** In the User Management Account's TAP, open each user who needs the Follower Account. In the user's **AWS Roles** section, select the Follower Account's Roles (grouped by emulated partition, then by the `tapMissionName` Account Label and the Follower Account's AWS Account ID). Save the user.
5. **Sign in to the Follower Account's TAP** with that user's existing certificate. The user's AWS Roles include the Follower Account's. Opening AWS Console access for one of the Follower Account's Roles from the Follower Account's TAP exercises both trust relationships: the Follower Account's servers to the Follower principal, and the User Management Account to the Follower Account's Role.

## Upgrading

**Upgrade the User Management Account first, then each Follower Account.** Every Follower Account uses the User Management Account's DynamoDB Tables and Certificate Authority chain, so a Follower Account must never run a newer release than its User Management Account.

1. Run `upgrade` with the User Management Account's profile, and wait for it to complete.
2. Run `upgrade` with each Follower Account's profile. Each run uses the Follower Account's `leaderAccountRoleArn` (or User Management Account Access Key), so keep those fields in its profile.
3. For a Combine Deployment in more than one Region, upgrade each Region's profile in the same order. (See [Multi-Region Deployment](../how-to-deploy-multiple-regions.md).)

:::info[Combine 3.15 and later]

- **Before you upgrade a Follower Account** that uses a Role (Option A) with a Trust Policy condition, add the Alerts Event Ingest Lambda Function's Role to the condition. (See [Option A: IAM Role](#option-a-iam-role).)
- **Move the existing Alert Events.** Alert Events raised before the upgrade stay in each AWS Account's own Table until they are moved. An upgrade from Combine 3.14 with `upgrade_to_3_dot_15` moves them. After an upgrade from an earlier 3.15 release, run `upgrade_alert_events_to_3_dot_15_dot_3` with the Master Region profile of the User Management Account, then of each Follower Account. In a Follower Account, it moves the Alert Events to the User Management Account. In the User Management Account, it records the Combine Account of its own Alert Events. It skips Alert Events that were already moved, so you can run it again if it reports a failure.

:::

For the `upgrade` command itself, see [Performing Deployment Upgrade (Existing Account)](../how-to-combine-deployment.md#performing-deployment-upgrade-existing-account).

## Cross Account Role Assumption

When a Combine Deployment is a Follower Account, its TAP and Endpoint Servers make Role assumptions with the Follower principal's credentials: the credentials TAP issues to users, and the Roles the Endpoint Server assumes to sign requests (the Role of the EC2 Instance or Lambda Function that made a request, or the Default Role in the request's source Account). The target Account sees the caller as `arn:<partition>:sts::<user management account id>:assumed-role/<followerConfigRole>/CombineUserManagementAccount` (or as the IAM User for Option B).

The Roles that the Combine Policy CloudFormation Stack creates in the Follower Account already trust the User Management Account. Any other Role that a Follower Account's servers must assume needs to trust the User Management Account:

- An IAM Role you map in TAP yourself, in the Follower Account or in any other Account.
- The Default Role in any other Account whose requests reach the Follower Account's Endpoint Servers, and any Default Role override. (See [Change the Default Role](../how-to-change-default-role.md).)

Add `arn:<partition>:iam::<user management account id>:root` to the `Principal` of each such Role's Trust Policy. The Follower principal's `CombinePolicy[<ShardId>]FollowerAccount` Managed Policy already allows `sts:AssumeRole` on any Role. With this in place a new Follower Account does not require any change to the Accounts your workloads already use.

:::info[Combine 3.15 and later]

The Roles that the Combine Policy CloudFormation Stack creates trust the Follower principal's ARN (`userManagementFollowerPrincipal`) instead of the User Management Account's root principal. For your own Roles you can do the same: trust the Follower principal's ARN for a narrower trust, or the User Management Account's root principal for a broader one.

:::

## Rotating the Follower Credentials

The Follower Account's servers read the credential Secrets once and keep using those values until they are replaced, so after changing a Secret you must replace the TAP and Endpoint Servers. Perform an Instance Refresh on the `<VpcName>-ASG-Tap` and `<VpcName>-ASG-Endpoints` Auto Scaling Groups (`Combine-ASG-Tap` and `Combine-ASG-Endpoints` by default, prefixed with `<ShardId>-` if the Follower Account has a Shard ID), or run the `instance_refresh` command with the Follower Account's profile. A rebuild is not required. `instance_refresh` acts on one Region, so for a Follower Account in more than one Region, run it with each Region's profile.

To rotate an IAM User Access Key (Option B):

1. Create a second Access Key for the IAM User in the User Management Account.
2. In the Follower Account's Master Region, update the `combine/[<shard id>/]configuration/integrations/userManagementAccount/credentials/key` and `.../credentials/key/secret` Secrets with the new values.
3. Run the Instance Refresh and wait for it to complete.
4. Deactivate, then delete, the old Access Key.
5. Update `followerConfigKey` / `followerConfigKeySecret` in `clients.json` so a later build does not write the old values back.

A Role (Option A) has no long lived credential to rotate. To point the Follower Account at a different Role, update the `.../userManagementAccount/role` Secret and run the Instance Refresh.

In Combine 3.15 and later, the Follower Account's Alerts Event Ingest Lambda Function also reads these Secrets. It reads them again every five minutes, so it picks up a change without an Instance Refresh.

When you switch from an Access Key to a Role, delete both Access Key Secrets immediately, without a recovery window, because the Access Key pair is used whenever it is present, and a Secret that is only scheduled for deletion still stops the Follower Account's servers from reading the Role Secret:

```bash
aws secretsmanager delete-secret --force-delete-without-recovery --region <master region> --secret-id combine/[<shard id>/]configuration/integrations/userManagementAccount/credentials/key
aws secretsmanager delete-secret --force-delete-without-recovery --region <master region> --secret-id combine/[<shard id>/]configuration/integrations/userManagementAccount/credentials/key/secret
```

Then remove `followerConfigKey` and `followerConfigKeySecret` from the Follower Account's profile.

:::info[Combine 3.15 and later]

Switching to a different Role or IAM User also changes the Follower principal's ARN. Update `userManagementFollowerPrincipal` in the Follower Account's profile and the `UserManagementAccountPrincipal` Parameter of its Combine Policy CloudFormation Stack, and update the Trust Policy of any Role you created that trusts the old principal's ARN. Rotating an Access Key of the same IAM User does not change its ARN.

:::

## Removing a Follower Account

To remove a Follower Account completely:

1. Delete the Follower Account's Combine Deployment with its profile. (See [Delete/Uninstall a Combine Deployment](../how-to-delete-combine-deployment.md).) In Combine 3.14.10.3 and later, `destroy` run with the Follower Account's Master Region profile first lists the Follower Account's TAP Role Mappings in the User Management Account (those with the Follower Account's AWS Account ID and its `tapMissionName` as the Account Label). If you confirm, it removes them from every User and Server and deletes them. In Combine 3.15 and later, after it deletes the CloudFormation Stacks, it also deletes the Follower Account's Alert Events from the User Management Account and removes the Follower Account from the list of Combine Accounts that a User Group can filter on.
2. If you declined, or you use an earlier release, remove them in the User Management Account's TAP: remove the Follower Account's Roles from each user, then delete its TAP Role Mappings. Search the **AWS Roles** page for the Follower Account's `tapMissionName`.
3. Remove the Follower Account from the Trust Policy of the Follower principal, or delete the principal if no other Follower Account uses it.
4. Remove the Follower Account's profile from `clients.json`.

## Operating Notes

- **Running `build` again.** In Combine 3.14.10.3 and later, `build` and `rebuild_aws_roles` skip a default TAP Role Mapping that already exists for the same emulated partition, AWS Account, Account Label, and IAM Role. Earlier releases write a new set each time, so a second `build` with the same profile (for example, after a failed build) leaves duplicates in the User Management Account. Delete the duplicates in TAP. A second `build` also detects the existing Certificate Authority chain and asks you to confirm before it continues. For a Follower Account, confirming re-copies the User Management Account's Certificate Authority chain.
- **The User Management Account's Certificate Authority is shared.** Every Follower Account issues its server certificates with the User Management Account's signer and reads its passwords at runtime. Contact the Combine Support Team before you rebuild the User Management Account's Certificate Authority chain, because each Follower Account then needs its certificates rebuilt as well.
- **Converting an existing Combine Deployment into a Follower Account** is not covered by this procedure. Contact the Combine Support Team.
- **Name each Combine Account.** In Combine 3.15 and later, the **Combine Accounts** filter of a User Group lists the User Management Account and each Follower Account by the **Customer Name** set in its own TAP Dashboard (**Admin Settings > TAP Settings > Application Configuration**). Give each one a distinct Customer Name, or they can be told apart only by AWS Account ID and Shard ID. The filter shows the new name once you save it.

## Troubleshooting

- **The build prompts `Enter TAP Mission Name for this Follower Account`.** `tapMissionName` is missing or blank in the profile.
- **The build stops with `No User Management Account credentials found!`.** None of `followerConfigRole`, `followerConfigKey`, or `followerConfigKeySecret` was set and both interactive prompts were answered `false`. Set the Step 2 values in the profile.
- **The build prints `[ERROR] Was not able to assume role` and later fails with `Could not stage build!`.** The tool could not assume `leaderAccountRoleArn`. It continues after this error, so the failure appears later, when it reads the User Management Account's Certificate Authority. Check that the Role's Trust Policy allows the principal that runs the tool ([Step 3](#step-3-give-the-automation-tool-access-to-the-user-management-account)).
- **The build prints `Could not create default AWS Role mappings for CAP/SCAP!`.** The tool could not write to the User Management Account's Tables. Fix the User Management Account access, then run `rebuild_aws_roles` with the Follower Account's profile. In Combine 3.14.10.3 and later it skips mappings that already exist. Earlier releases add a new set each time it runs, so with those, run it only when the mappings are missing.
- **`AccessDenied` from STS for the Follower Role.** STS returns `AccessDenied`, not `NoSuchEntity`, for a Role that does not exist. First confirm the Role exists in the User Management Account with exactly the `followerConfigRole` name (and path), then check its Trust Policy, that the `CombinePolicy[<ShardId>]FollowerAccount` Managed Policy is attached, and any Permissions Boundary or Service Control Policy. In the Follower Account's server logs, look for `Could not assume Role` errors that name the Follower Role and the `CombineUserManagementAccount` Session Name. (See [View Combine Logs](../../operations/how-to-view-combine-logs.md).)
- **`Could not assume Default Role in AWS Account [<account id>]` in the Endpoint Server logs.** If the caller in the nested error is `assumed-role/<followerConfigRole>/CombineUserManagementAccount`, the Follower Role worked and the target Role is the problem. Confirm the target Role exists and trusts the User Management Account. (See [Cross Account Role Assumption](#cross-account-role-assumption).)
- **A Follower Account's Alert Events do not appear (Combine 3.15 and later).** Check the `Combine_Lambda_Alerts_Event_Ingest` Log Group (`Combine_<ShardId>_Lambda_Alerts_Event_Ingest` if the Follower Account has a Shard ID) in the Follower Account's Master Region. `AccessDenied` from `sts:AssumeRole` means the Follower Role's Trust Policy does not allow the Lambda Function's Role ([Option A: IAM Role](#option-a-iam-role)). `No User Management Account Credential was provided!` means neither credential Secret exists. A timeout means the Lambda Function cannot reach the AWS endpoints it needs. (See [Lambda Host VPC](../../../start-here/10-advanced-features/lambda-host-vpc.md).)
- **You created or fixed the Follower principal after the build.** Run an Instance Refresh (or `instance_refresh`) so the Follower Account's servers start with working access to the User Management Account.
