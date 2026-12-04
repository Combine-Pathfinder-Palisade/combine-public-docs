# Presigned URL IAM User

:::info[Combine 3.15 and later]
This page applies only to Combine 3.15 and later.
:::

Combine sends each User a link to download their Credential Package (see [User Account Credentials](../4-orientation-onboarding-guide.md#user-account-credentials)). The link is an S3 Presigned URL. The same kind of link backs the **Download Certificates Bundle** button, the **Resend Bundle URL** Certificate Action, and the download of a Server's Credential Package.

By default, Combine signs these links with temporary credentials from the `Combine-Presigned-URL` IAM Role, so a link lasts at most 12 hours. To give Users more time, for example when you send Credential Packages ahead of an onboarding date, have Combine create a dedicated IAM User to sign the links instead. A link signed by the IAM User lasts 3 days by default, and up to 7 days (the longest AWS allows for an S3 Presigned URL).

Names below gain a Shard ID element when you set a Shard ID: `Combine-<ShardId>-Presigned-URL`, `combine-<ShardId>-service-account-presigned-url`, and `combine/<shard id>/...` (with the Shard ID in lowercase).

## What Combine Creates

When you turn on the `PresignedUrlUser` Parameter, the Combine CloudFormation Stack in the Master Region creates:

| Resource | Name |
| --- | --- |
| IAM User | `combine-service-account-presigned-url` |
| Access Key | One Access Key for the IAM User |
| Secrets Manager Secrets | `combine/configuration/presignedUrl/credentials/<stack id>/key` (Access Key ID) and `.../key/secret` (Secret Access Key), where `<stack id>` is the first part of the Combine CloudFormation Stack's ID |
| Configuration Values | `combine.aws.s3.presignedUrl.user`, `combine.aws.s3.presignedUrl.user.credentials.key`, and `combine.aws.s3.presignedUrl.user.credentials.key.secret` |

The IAM User can only read the Credential Packages (`certificates/*`) in the public App Storage bucket, `combine-app-storage-<account id>-public`. The TAP Server reads the Access Key from the Secrets when it signs a link.

## Before You Start

### Combine Provisioning Role

When the Combine automation tool makes the change (the Combine Support Team does this, or you do in a self-service Deployment), it runs as the Combine Provisioning Role, so CloudFormation creates the IAM User with that Role's permissions. Check these Parameters on the Combine Provisioning CloudFormation Stack (see [Shared Role](../3-before-deployment-shared-role.md)):

| CloudFormation Parameter | Required value | Why |
| --- | --- | --- |
| `EnablePermissionsServiceAccountUserCredentials` | `true` (the default) | Attaches the IAM Policy that allows `iam:*User*` and `iam:*AccessKey*` on `arn:<partition>:iam::<account id>:user/combine-*`. |
| `ReadOnlyMode` | `false` (the default) | `true` restricts the Combine Provisioning Role to `ReadOnlyAccess`. |

The Combine Provisioning Role already has `secretsmanager:*` on `combine/*` Secrets, which covers the two Secrets.

The Combine Provisioning template before Combine 3.15 named the first Parameter `EnablePermissionsFollowerAccountCredentials`, and it was `false` by default. The `upgrade` command updates the Combine Provisioning CloudFormation Stack to the release's template before it updates the Combine CloudFormation Stack, and the new Parameter takes its default value, `true`. If the tool prints `Could not find Combine Provisioning Stack!`, it skipped that update. Update the Stack yourself with the [current template](../combine-provisioning.yaml).

If you update the Combine CloudFormation Stack in the AWS Console instead, CloudFormation uses your own credentials, so they need the same IAM and Secrets Manager permissions.

### Service Control Policies

Some AWS Organizations deny `iam:CreateUser` or `iam:CreateAccessKey`, or require a Permissions Boundary on every new IAM User. Combine does not set a Permissions Boundary on this IAM User, even when `InfrastructurePermissionBoundary` is set. If such a Service Control Policy applies to your AWS Account, the Stack update fails and rolls back. Keep the default IAM Role, or ask your AWS Organization administrator for an exception.

## Turn It On

Set the `PresignedUrlUser` Parameter to `true` on the Combine CloudFormation Stack in the Master Region. (The Combine CloudFormation Stacks in other Regions ignore it.)

- **Deployment managed by the Combine Support Team:** ask the Combine Support Team to turn on `PresignedUrlUser`.
- **Self-service Deployment:** add the Parameter to `combineStackParameters` in your `clients.json` profile (see [Reference - clients.json](../../tutorials/operations-self-service-deployment/reference-clients-json.md)), then run `upgrade` for the Master Region. In Combine 3.15 and later, `upgrade` applies `combineStackParameters` to the existing Stacks.

```json
"combineStackParameters": {
  "PresignedUrlUser": "true"
}
```

If you update the Stack in the AWS Console instead, acknowledge that CloudFormation creates IAM resources with custom names. If `clients.json` already sets `PresignedUrlUser`, change it there too, because `upgrade` replaces the Stack's value with the value in `clients.json`.

You do not need to restart the TAP Server. It starts signing links with the IAM User once its Configuration cache refreshes (60 seconds by default).

The setting applies only to the AWS Account of the Stack you change. If your Deployment has Follower Accounts (see [Multiple Accounts](../../tutorials/operations-self-service-deployment/advanced-combine-deployments/2-multiple-accounts.md)), each AWS Account signs its own links, so turn it on in each one where you want longer links.

## Set the Link Duration

Set these Configuration Values in the Combine Configuration table. See [Edit Combine Configuration Values](../../tutorials/operations/how-to-edit-combine-configuration.md) for instructions.

| Configuration Value | Default | Description |
| --- | --- | --- |
| `combine.aws.s3.presignedUrl.user.duration.seconds` | `259200` (3 days) | How long a link signed by the IAM User lasts, in seconds. The maximum is `604800` (7 days). |
| `combine.aws.s3.presignedUrl.role.duration.seconds` | `43200` (12 hours) | How long a link lasts when the IAM User is not turned on, in seconds. The maximum is `43200`, the `Combine-Presigned-URL` Role's maximum session duration. |

Combine cannot build a link for a value above the maximum. It logs `Could not build Presigned URL!` instead.

A new duration applies to links built after the change. Links already sent keep their original expiration. The email that Combine sends with a Credential Package states how long its link lasts.

## Turn It Off

Set `PresignedUrlUser` to `false` (in `clients.json` too, if you set it there) and update the Stack. CloudFormation deletes the IAM User, its Access Key, its Secrets, and its Configuration Values, and Combine goes back to signing links with the `Combine-Presigned-URL` Role.

Links that the IAM User already signed stop working as soon as its Access Key is deleted. Use **Resend Bundle URL** for any User who has not downloaded their Credential Package yet.

## Security Considerations

- Anyone who has a link can download the Credential Package, which includes the User's Personal Certificate and its password, until the link expires. A longer duration widens that window, so keep it as short as your onboarding allows.
- The IAM User's Access Key is a long lived credential. The Combine CloudFormation Stack does not rotate it.
