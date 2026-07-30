# IKB42603 Cloud Computing Security Lab 1
## Environment Setup and Lab Session A Report

**Student:** Surya  
**Lab:** Cloud Computing Security - IAM Identity Governance  
**Environment:** LocalStack (AWS Simulator) on Windows with PowerShell  
**Date:** July 29, 2026

---

## Table of Contents

1. [One-Time Environment Setup](#one-time-environment-setup)
2. [Lab Session A - Week 1](#lab-session-a---week-1)
3. [Security Best Practices Summary](#security-best-practices-summary)

---

## One-Time Environment Setup

### 1.1 Docker Installation Verification

**Objective:** Verify Docker is installed and operational on the Windows system.

**Command Executed:**
```powershell
docker version
```

**Result:** *(Reference: `docker version.png`)*
- Docker version 29.6.2, build dfccefb successfully running
- Confirms Docker Engine is installed and accessible from PowerShell

**What This Demonstrates:**
Docker is the container runtime required to run LocalStack, which simulates AWS services locally. This verification ensures the foundational infrastructure is in place before deploying LocalStack.

---

### 1.2 LocalStack Container Deployment

**Objective:** Deploy LocalStack container to simulate AWS environment locally.

**Command Executed:**
```powershell
docker run -d --name localstack -p 4566:4566 localstack/localstack
```

**Result:** *(Reference: `start localstack.png`)*
- Container name conflict detected, indicating LocalStack was already deployed
- Existing container ID: `3b9f9e4033e7afdbce2048f86c78185b91a86d358c6327bc739b9110b78d94c`
- Container running on port mapping 4566:4566

**What This Demonstrates:**
The LocalStack container is successfully deployed and persisting across sessions. The port 4566 is the unified endpoint for all AWS service APIs in LocalStack.

**Note:** If starting fresh, the container was initially created with the command shown. Subsequent attempts show the container already exists, which is expected behavior.

---

### 1.3 LocalStack Health Verification

**Objective:** Verify all required AWS services are available and healthy in LocalStack.

**Command Executed:**
```bash
curl http://localhost:4566/_localstack/health
```

**Result:** *(Reference: `Localstack healthy.png`)*

All critical IAM services verified as "available":
- **iam**: Identity and Access Management service
- **sts**: Security Token Service (for temporary credentials)
- **cloudformation**: Infrastructure as Code support
- **s3**: Object storage (used in later tasks)
- Plus 20+ additional AWS services

**What This Demonstrates:**
LocalStack is fully operational with all necessary services running. The health check confirms we can interact with IAM APIs for user, group, policy, and access key management.

---

### 1.4 AWS CLI Configuration for LocalStack

**Objective:** Configure AWS CLI to communicate with LocalStack instead of real AWS.

**Commands Executed:**
```bash
aws configure set aws_access_key_id test
aws configure set aws_secret_access_key test
aws configure set region us-east-1
```

**Result:** *(Reference: `aws configure.png`)*
- Dummy credentials "test" configured (LocalStack doesn't validate these)
- Region set to `us-east-1` (standard for LocalStack)
- Creates a shell alias for convenience:

```bash
alias awslocal='aws --endpoint-url=http://localhost:4566'
```

**What This Demonstrates:**
The AWS CLI is now configured to interact with LocalStack at `localhost:4566` instead of real AWS infrastructure. The `awslocal` alias simplifies commands by automatically adding the LocalStack endpoint.

**Security Note:** These are dummy credentials because LocalStack runs locally and doesn't require authentication. In production AWS, these would be real, secured credentials.

---

## Lab Session A - Week 1

### Task 1: Map the Cloud Identity Landscape

**Objective:** Understand core IAM identity and access management concepts.

**Activity:** Conceptual mapping exercise (no commands required)

**Result:** *(Reference: `task 1 map the cloud identity landscape.png`)*

| **Concept** | **AWS Term** | **Purpose** |
|-------------|--------------|-------------|
| **All-powerful owner** | Root user | The original account owner with unrestricted access to everything. Should never be used for daily tasks because if compromised, there's no limit to the damage. |
| **Human/app identity** | IAM User | Represents a specific person or application that needs to interact with AWS resources, with its own credentials and permissions. |
| **Permission bundle** | IAM Policy | A JSON document that defines exactly what actions are allowed or denied on which resources—the actual rules of access. |
| **Collection of users** | IAM Group | A way to organize multiple IAM users together so permissions can be managed once (at the group level) instead of individually. |
| **Temporary identity** | IAM Role | An identity that can be assumed temporarily (by a user, service, or application) to gain a specific set of permissions for a limited time, without needing permanent credentials. |

**Key Learning:**
This mapping establishes the fundamental IAM vocabulary and the principle of **least privilege**—giving identities only the permissions they need, nothing more. The Root user should be locked away, and all daily operations should use scoped IAM identities.

---

### Task 2: Create Least-Privilege Admin User with Group-Based Permissions

**Objective:** Implement best practice of group-based permission management instead of attaching policies directly to users.

#### 2.1 Create the Admins Group

**Command Executed:**
```bash
awslocal iam create-group --group-name Admins
```

**Result:** *(Reference: `task 2 create a group and attach an admin policy to group.png`)*
```json
{
  "Group": {
    "Path": "/",
    "GroupName": "Admins",
    "GroupId": "hvSya4noolwz5v7ytjhl",
    "Arn": "arn:aws:iam::000000000000:group/Admins",
    "CreateDate": "2026-07-29T11:39:14.961000+00:00"
  }
}
```

**What This Demonstrates:**
Successfully created an IAM group named "Admins" with ARN (Amazon Resource Name) that uniquely identifies this group in the account.

---

#### 2.2 Attach Administrator Policy to Group

**Command Executed:**
```bash
awslocal iam attach-group-policy --group-name Admins \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

**Result:** *(Reference: `task 2 create a group and attach an admin policy to group.png`)*
Command executed successfully with no errors.

**What This Demonstrates:**
The AWS-managed `AdministratorAccess` policy is now attached to the Admins group. Any user added to this group will inherit full administrative permissions.

**Security Principle:** By attaching the policy to the group rather than individual users, we can manage admin permissions centrally. Adding or removing admin access is as simple as modifying group membership.

---

#### 2.3 Create Personal Admin User

**Command Executed:**
```bash
awslocal iam create-user --user-name CloudAdmin_surya
```

**Result:** *(Reference: `task 2 create your personal admin user.png`)*
```json
{
  "User": {
    "Path": "/",
    "UserName": "CloudAdmin_surya",
    "UserId": "b9urp6rjp6zd8zfeapkd",
    "Arn": "arn:aws:iam::000000000000:user/CloudAdmin_surya",
    "CreateDate": "2026-07-29T11:40:17.942000+00:00"
  }
}
```

**What This Demonstrates:**
Created a dedicated IAM user `CloudAdmin_surya` for administrative tasks. This user currently has no permissions—permissions will flow from group membership.

**Naming Convention:** The `CloudAdmin_` prefix clearly identifies this as an administrative account.

---

#### 2.4 Add User to Admins Group

**Command Executed:**
```bash
awslocal iam add-user-to-group --group-name Admins \
  --user-name CloudAdmin_surya
```

**Result:** *(Reference: `task 2 put the user in the group.png`)*
Command executed successfully with no errors.

**What This Demonstrates:**
The user `CloudAdmin_surya` is now a member of the Admins group and inherits all group permissions (AdministratorAccess).

**Security Principle:** This implements the **principle of group-based access control**. Instead of attaching policies to 10 different admin users, we attach once to the group and manage membership.

---

#### 2.5 Verify Group Membership

**Command Executed:**
```bash
awslocal iam get-group --group-name Admins
```

**Result:** *(Reference: `task 2 verify the membership.png`)*
```json
{
  "Users": [
    {
      "Path": "/",
      "UserName": "CloudAdmin_surya",
      "UserId": "b9urp6rjp6zd8zfeapkd",
      "Arn": "arn:aws:iam::000000000000:user/CloudAdmin_surya",
      "CreateDate": "2026-07-29T11:40:17.942000+00:00"
    }
  ],
  "Group": {
    "Path": "/",
    "GroupName": "Admins",
    "GroupId": "hvSya4noolwz5v7ytjhl",
    "Arn": "arn:aws:iam::000000000000:group/Admins",
    "CreateDate": "2026-07-29T11:39:14.961000+00:00"
  }
}
```

**What This Demonstrates:**
Verification confirms `CloudAdmin_surya` appears in the Users array of the Admins group. The group membership is active and the user now has full administrative privileges through group inheritance.

---

### Task 3: Create Scoped Read-Only User (Analyst)

**Objective:** Demonstrate the principle of least privilege by creating a user with limited, scoped permissions—only S3 read access.

#### 3.1 Create Read-Only User

**Command Executed:**
```bash
awslocal iam create-user --user-name Analyst_surya
```

**Result:** *(Reference: `task 3 create a read-only user.png`)*
```json
{
  "User": {
    "Path": "/",
    "UserName": "Analyst_surya",
    "UserId": "hj2vc9irs1swqxagye76",
    "Arn": "arn:aws:iam::000000000000:user/Analyst_surya",
    "CreateDate": "2026-07-29T11:43:47.419000+00:00"
  }
}
```

**What This Demonstrates:**
Created a new IAM user `Analyst_surya` with no permissions. This user represents a data analyst who only needs to read S3 data, not modify it or access other services.

**Naming Convention:** The `Analyst_` prefix identifies this as a limited-privilege analytical account.

---

#### 3.2 Attach Scoped Read-Only Policy

**Command Executed:**
```bash
awslocal iam attach-user-policy --user-name Analyst_surya \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

**Result:** *(Reference: `task 3 attach a scoped, read-only policy.png`)*
Command executed successfully with no errors.

**What This Demonstrates:**
The AWS-managed policy `AmazonS3ReadOnlyAccess` is now directly attached to the Analyst_surya user. This policy grants:
- **List** permissions on S3 buckets
- **Get** permissions to read S3 objects
- **NO** write, delete, or administrative permissions
- **NO** access to other AWS services (EC2, Lambda, IAM, etc.)

**Security Principle:** This is **least privilege** in action. The analyst can perform their job (reading data from S3) but cannot accidentally or maliciously delete data, modify configurations, or access sensitive services.

---

#### 3.3 Verify User Permissions

**Command Executed:**
```bash
awslocal iam list-attached-user-policies --user-name Analyst_surya
```

**Result:** *(Reference: `task 3 list what the user can do.png`)*
```json
{
  "AttachedPolicies": [
    {
      "PolicyName": "AmazonS3ReadOnlyAccess",
      "PolicyArn": "arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
    }
  ]
}
```

**What This Demonstrates:**
Verification confirms that `Analyst_surya` has exactly one policy attached: `AmazonS3ReadOnlyAccess`. This user has a narrow, well-defined scope of access—perfect for an analytical role that doesn't need full system access.

**Comparison to Admin User:**
- `CloudAdmin_surya`: Full administrative access via group membership
- `Analyst_surya`: Limited S3 read-only access via direct policy attachment

---

### Task 4: Access Key Management and Rotation

**Objective:** Understand programmatic access through access keys and implement key rotation for security.

#### 4.1 Create Initial Access Key for Analyst

**Command Executed:**
```bash
awslocal iam create-access-key --user-name Analyst_surya
```

**Result:** *(Reference: `task 4 create access key for analyst.png`)*
```json
{
  "AccessKey": {
    "UserName": "Analyst_surya",
    "AccessKeyId": "LKIAQAAAAAAAAAZ6MBCMI",
    "Status": "Active",
    "SecretAccessKey": "wKzSDj0XPngvtyjjG8ZMyQmgsWoBFwS+h+ObkJM",
    "CreateDate": "2026-07-29T11:51:38+00:00"
  }
}
```

**What This Demonstrates:**
Created programmatic credentials (access key pair) for `Analyst_surya`:
- **AccessKeyId:** `LKIAQAAAAAAAAAZ6MBCMI` (public identifier)
- **SecretAccessKey:** `wKzSDj0XPngvtyjjG8ZMyQmgsWoBFwS+h+ObkJM` (private secret)
- **Status:** Active

**Use Case:** These credentials allow the analyst to access AWS APIs programmatically (via CLI, SDK, or scripts) without using the AWS Console. The key inherits the S3 read-only permissions from the user.

**Security Warning:** The `SecretAccessKey` is only shown once at creation. In production, this must be stored securely (password manager, secrets vault) and never committed to code repositories.

---

#### 4.2 List Active Access Keys

**Command Executed:**
```bash
awslocal iam list-access-keys --user-name Analyst_surya
```

**Result:** *(Reference: `task 4 list access keys.png`)*
```json
{
  "AccessKeyMetadata": [
    {
      "UserName": "Analyst_surya",
      "AccessKeyId": "LKIAQAAAAAAAAAZ6MBCMI",
      "Status": "Active",
      "CreateDate": "2026-07-29T11:51:38+00:00"
    }
  ]
}
```

**What This Demonstrates:**
Shows all access keys associated with the `Analyst_surya` user. Currently, there is one active key created in step 4.1. This command is useful for:
- Auditing which keys exist
- Identifying old keys that should be rotated
- Verifying key status (Active vs Inactive)

---

#### 4.3 Deactivate Old Access Key (Key Rotation)

**Command Executed:**
```bash
awslocal iam update-access-key --user-name Analyst_surya \
  --access-key-id LKIAQAAAAAAAAAZ6MBCMI --status Inactive
```

**Result:** *(Reference: `task 4 deactivate the old key.png`)*
Command executed successfully with no errors.

**What This Demonstrates:**
The access key `LKIAQAAAAAAAAAZ6MBCMI` is now deactivated (Status: Inactive). Any applications or scripts using this key will no longer be able to authenticate.

**Security Best Practice - Key Rotation:**
Access keys should be rotated regularly (e.g., every 90 days) to minimize risk if a key is compromised. The rotation process is:

1. **Create** a new access key (user can have up to 2 keys)
2. **Update** applications to use the new key
3. **Test** that applications work with the new key
4. **Deactivate** the old key (as demonstrated here)
5. **Delete** the old key after confirming no issues

**Why Deactivate Before Delete?**
Deactivating first allows you to reactivate the old key if you discover an application still needs it. Once deleted, the key is gone permanently.

**Current State:** The `Analyst_surya` user now has one inactive access key. In a real rotation scenario, a new active key would be created before deactivating the old one to maintain continuous access.

---

## Security Best Practices Summary

Based on the lab exercises, here are the key security principles demonstrated:

### 1. Never Use Root User for Daily Operations
- **Why:** Root has unlimited access. If compromised, attackers have complete control.
- **Instead:** Create dedicated IAM users with scoped permissions.

### 2. Implement Least Privilege
- **CloudAdmin_surya:** Full admin access (required for infrastructure management)
- **Analyst_surya:** S3 read-only access (sufficient for analytical tasks)
- **Principle:** Grant only the permissions necessary to perform the job function.

### 3. Use Group-Based Permission Management
- **Benefit:** Centralized permission control through groups
- **Scalability:** Easy to manage permissions for multiple users
- **Auditability:** Clear permission inheritance model

### 4. Regular Access Key Rotation
- **Frequency:** Every 90 days minimum (industry standard)
- **Process:** Create new → Test → Deactivate old → Delete old
- **Risk Mitigation:** Limits exposure window if a key is compromised

### 5. Use Descriptive Naming Conventions
- `CloudAdmin_surya`: Identifies administrative account
- `Analyst_surya`: Identifies analytical account
- Clear naming improves auditability and reduces mistakes

### 6. Programmatic vs Console Access
- **Console Access:** Requires password (not configured in this lab)
- **Programmatic Access:** Requires access key pair (configured for Analyst)
- **Best Practice:** Only enable the access method(s) needed for each user

### 7. Audit and Verification
- After every permission change, verify using list/get commands
- Regularly review who has access to what
- Implement logging (CloudTrail in production AWS) to track all IAM changes

---

## Lab Environment Summary

| **Component** | **Configuration** | **Purpose** |
|---------------|-------------------|-------------|
| **Docker** | Version 29.6.2 | Container runtime for LocalStack |
| **LocalStack** | Container on port 4566 | AWS service simulator |
| **AWS CLI** | Configured with dummy creds | Command-line interface to LocalStack |
| **IAM Groups** | Admins (AdministratorAccess) | Centralized permission management |
| **IAM Users** | CloudAdmin_surya, Analyst_surya | Two users with different privilege levels |
| **IAM Policies** | AdministratorAccess, AmazonS3ReadOnlyAccess | Permission definitions |
| **Access Keys** | 1 inactive key for Analyst_surya | Programmatic access credentials |

---

## Next Steps for Lab Session B

Future lab sessions will likely cover:
- **IAM Roles:** Temporary credentials for applications and services
- **Policy Simulation:** Testing what actions a user can perform before granting access
- **Multi-Factor Authentication (MFA):** Adding second factor for sensitive operations
- **Service Control Policies (SCPs):** Organization-wide permission boundaries
- **Cross-Account Access:** Allowing users from one account to access resources in another

---

## Appendix: Command Reference

### Quick Reference - Common IAM Commands

```bash
# User Management
awslocal iam create-user --user-name <username>
awslocal iam list-users
awslocal iam delete-user --user-name <username>

# Group Management
awslocal iam create-group --group-name <groupname>
awslocal iam list-groups
awslocal iam add-user-to-group --group-name <group> --user-name <user>
awslocal iam get-group --group-name <groupname>

# Policy Management
awslocal iam attach-user-policy --user-name <user> --policy-arn <arn>
awslocal iam attach-group-policy --group-name <group> --policy-arn <arn>
awslocal iam list-attached-user-policies --user-name <user>
awslocal iam list-attached-group-policies --group-name <group>

# Access Key Management
awslocal iam create-access-key --user-name <user>
awslocal iam list-access-keys --user-name <user>
awslocal iam update-access-key --user-name <user> --access-key-id <keyid> --status <Active|Inactive>
awslocal iam delete-access-key --user-name <user> --access-key-id <keyid>
```

---

**End of Lab 1 Report**
