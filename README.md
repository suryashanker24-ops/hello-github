# 🔐 IKB42603 Lab 1: Cloud Account Security and IAM

[![Lab](https://img.shields.io/badge/Lab-1-blue.svg)](https://github.com/syazreenkali)
[![AWS](https://img.shields.io/badge/AWS-IAM-orange.svg)](https://aws.amazon.com/iam/)
[![LocalStack](https://img.shields.io/badge/LocalStack-Enabled-green.svg)](https://localstack.cloud/)

A comprehensive hands-on lab exploring **AWS Identity and Access Management (IAM)** concepts including user creation, group management, policy attachment, and access key rotation using LocalStack for a local cloud environment.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Lab Objectives](#lab-objectives)
- [Environment Setup](#environment-setup)
- [Lab Tasks](#lab-tasks)
  - [Task 1: Map the Cloud Identity Landscape](#task-1-map-the-cloud-identity-landscape)
  - [Task 2: Create Least-Privilege Admin User](#task-2-create-least-privilege-admin-user)
  - [Task 3: Create Read-Only User (Analyst)](#task-3-create-read-only-user-analyst)
  - [Task 4: Access Key Management](#task-4-access-key-management)
- [Key Learnings](#key-learnings)
- [Security Best Practices](#security-best-practices)
- [Repository Structure](#repository-structure)
- [Author](#author)

---

## 🎯 Overview

This lab demonstrates essential **IAM security practices** in a local AWS environment. You'll learn to implement the **principle of least privilege** by creating users with specific permissions, managing groups, attaching policies, and practicing secure access key rotation.

**Lab Duration:** ~90 minutes  
**Difficulty Level:** Beginner to Intermediate  
**Course:** IKB42603 - Cloud Security

---

## ✅ Prerequisites

Before starting this lab, ensure you have the following installed:

- **Docker Desktop** (v20.10 or higher)
- **AWS CLI** (v2.x)
- **LocalStack** (Community Edition)
- **Terminal/Command Prompt** with administrative privileges
- **Basic knowledge** of AWS IAM concepts

> 💡 **Tip:** If you haven't completed Lab 0 (Environment Setup), refer to [Lab0-Environment-Setup](https://github.com/syazreenkali/Lab0-Environment-Setup) first.

---

## 🎓 Lab Objectives

By the end of this lab, you will be able to:

1. ✅ Configure AWS CLI for LocalStack
2. ✅ List and understand IAM resources (users, groups, policies)
3. ✅ Create IAM users with least-privilege access
4. ✅ Create groups and attach managed policies
5. ✅ Implement role-based access control (RBAC)
6. ✅ Manage access keys and implement rotation practices
7. ✅ Verify user permissions and group memberships

---

## 🛠️ Environment Setup

### Step 1: Verify Docker Installation

Ensure Docker is running on your system:

```bash
docker version
```

![Docker Version](screenshots/02-docker-version.png)

### Step 2: Start LocalStack

Launch LocalStack container to simulate AWS services locally:

```bash
docker run -d --name localstack -p 4566:4566 localstack/localstack
```

![Start LocalStack](screenshots/03-start-localstack.png)

### Step 3: Verify LocalStack Health

Check that LocalStack services are running:

```bash
curl http://localhost:4566/_localstack/health
```

![LocalStack Healthy](screenshots/04-localstack-healthy.png)

### Step 4: Configure AWS CLI

Configure the AWS CLI to point to LocalStack:

```bash
aws configure --profile localstack
```

**Configuration values:**
- AWS Access Key ID: `test`
- AWS Secret Access Key: `test`
- Default region: `us-east-1`
- Default output format: `json`

![AWS Configure](screenshots/01-aws-configure.png)

> 🔑 **Note:** These are dummy credentials for LocalStack only. Never use placeholder credentials in production!

---

## 📝 Lab Tasks

### Task 1: Map the Cloud Identity Landscape

**Objective:** Explore the initial IAM landscape and understand existing resources.

#### Commands Used:

```bash
# List all IAM users
aws --endpoint-url=http://localhost:4566 iam list-users

# List all IAM groups
aws --endpoint-url=http://localhost:4566 iam list-groups

# List all IAM policies
aws --endpoint-url=http://localhost:4566 iam list-policies
```

#### Result:

![Identity Landscape](screenshots/05-task1-identity-landscape.png)

**Key Observations:**
- Initial environment shows no users, groups, or custom policies
- Only AWS managed policies are available
- Clean slate ready for IAM configuration

---

### Task 2: Create Least-Privilege Admin User

**Objective:** Create an administrative user with full access through group membership, following AWS best practices.

#### Step 2.1: Create Admin Group and Attach Policy

Create a group for administrators and attach the `AdministratorAccess` managed policy:

```bash
# Create the admin group
aws --endpoint-url=http://localhost:4566 iam create-group --group-name Admins

# Attach administrator access policy
aws --endpoint-url=http://localhost:4566 iam attach-group-policy \
  --group-name Admins \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

![Create Admin Group](screenshots/06-task2-create-group-policy.png)

#### Step 2.2: Create Personal Admin User

Create your personal admin user:

```bash
aws --endpoint-url=http://localhost:4566 iam create-user --user-name surya-admin
```

![Create Admin User](screenshots/07-task2-create-admin-user.png)

#### Step 2.3: Add User to Admin Group

```bash
aws --endpoint-url=http://localhost:4566 iam add-user-to-group \
  --user-name surya-admin \
  --group-name Admins
```

![Add User to Group](screenshots/08-task2-add-user-to-group.png)

#### Step 2.4: Verify Group Membership

```bash
aws --endpoint-url=http://localhost:4566 iam get-group --group-name Admins
```

![Verify Membership](screenshots/09-task2-verify-membership.png)

**✅ Success Criteria:**
- Admin group created with AdministratorAccess policy
- User `surya-admin` successfully added to Admins group
- Group membership verified

---

### Task 3: Create Read-Only User (Analyst)

**Objective:** Create a user with limited, read-only access for security analysis purposes.

#### Step 3.1: Create Analyst User

```bash
aws --endpoint-url=http://localhost:4566 iam create-user --user-name analyst
```

![Create Analyst User](screenshots/10-task3-create-readonly-user.png)

#### Step 3.2: Attach ReadOnlyAccess Policy

Attach the AWS managed `ReadOnlyAccess` policy directly to the user:

```bash
aws --endpoint-url=http://localhost:4566 iam attach-user-policy \
  --user-name analyst \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

![Attach ReadOnly Policy](screenshots/11-task3-attach-readonly-policy.png)

#### Step 3.3: List User Permissions

Verify the attached policies:

```bash
aws --endpoint-url=http://localhost:4566 iam list-attached-user-policies \
  --user-name analyst
```

![List User Permissions](screenshots/12-task3-list-user-permissions.png)

**✅ Success Criteria:**
- User `analyst` created successfully
- `ReadOnlyAccess` policy attached
- User can read resources but cannot modify them

---

### Task 4: Access Key Management

**Objective:** Create, manage, and rotate access keys following security best practices.

#### Step 4.1: List Existing Access Keys

Check current access keys for the analyst user:

```bash
aws --endpoint-url=http://localhost:4566 iam list-access-keys --user-name analyst
```

![List Access Keys](screenshots/13-task4-list-access-keys.png)

#### Step 4.2: Create New Access Key

Generate a new access key for programmatic access:

```bash
aws --endpoint-url=http://localhost:4566 iam create-access-key --user-name analyst
```

![Create Access Key](screenshots/14-task4-create-access-key.png)

> ⚠️ **Security Warning:** In production, immediately save the secret access key securely. It's shown only once!

#### Step 4.3: Deactivate Old Key (Rotation)

Best practice: deactivate old keys after creating new ones:

```bash
aws --endpoint-url=http://localhost:4566 iam update-access-key \
  --user-name analyst \
  --access-key-id <OLD_KEY_ID> \
  --status Inactive
```

![Deactivate Key](screenshots/15-task4-deactivate-key.png)

**✅ Success Criteria:**
- New access key created for analyst user
- Old access key deactivated
- Key rotation process demonstrated

---

## 🎓 Key Learnings

### IAM Fundamentals
1. **Users** represent individual identities with unique credentials
2. **Groups** simplify permission management for multiple users
3. **Policies** define permissions using JSON documents
4. **Managed Policies** are reusable, AWS-maintained permission sets

### Security Principles
1. **Least Privilege**: Grant only the permissions required to perform a task
2. **Group-Based Access**: Manage permissions through groups, not individual users
3. **Separation of Duties**: Different users have different access levels (admin vs. analyst)
4. **Key Rotation**: Regularly rotate access keys to minimize exposure risk

### AWS CLI Skills
- Endpoint configuration for LocalStack
- IAM resource creation and management
- Policy attachment strategies
- Access key lifecycle management

---

## 🔒 Security Best Practices

Based on this lab, here are critical IAM security practices:

| Practice | Description | Implementation |
|----------|-------------|----------------|
| **No Root Account Usage** | Never use root credentials for daily tasks | Create admin users with groups |
| **MFA Enforcement** | Require multi-factor authentication | Enable MFA for all privileged users |
| **Regular Key Rotation** | Rotate access keys every 90 days | Automate key rotation policies |
| **Principle of Least Privilege** | Grant minimum necessary permissions | Use scoped policies like ReadOnlyAccess |
| **Group-Based Permissions** | Assign permissions through groups | Avoid attaching policies directly to users |
| **Audit Trail** | Monitor all IAM activities | Enable CloudTrail logging |
| **Policy Validation** | Test policies before deployment | Use IAM policy simulator |

---

## 📁 Repository Structure

```
Lab1-Cloud-Account-Security-IAM/
├── README.md                          # Main documentation (you are here)
├── screenshots/                       # Evidence of lab completion
│   ├── 01-aws-configure.png
│   ├── 02-docker-version.png
│   ├── 03-start-localstack.png
│   ├── 04-localstack-healthy.png
│   ├── 05-task1-identity-landscape.png
│   ├── 06-task2-create-group-policy.png
│   ├── 07-task2-create-admin-user.png
│   ├── 08-task2-add-user-to-group.png
│   ├── 09-task2-verify-membership.png
│   ├── 10-task3-create-readonly-user.png
│   ├── 11-task3-attach-readonly-policy.png
│   ├── 12-task3-list-user-permissions.png
│   ├── 13-task4-list-access-keys.png
│   ├── 14-task4-create-access-key.png
│   └── 15-task4-deactivate-key.png
└── docs/                              # Additional documentation
    └── iam-policy-examples.md         # Sample custom IAM policies
```

---

## 👤 Author

**Surya**  
**Course:** IKB42603 - Cloud Security  
**Institution:** [Your University Name]  
**Date:** January 2025

---

## 📚 Additional Resources

- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [LocalStack Documentation](https://docs.localstack.cloud/)
- [AWS CLI Command Reference](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/iam/index.html)
- [IAM Policy Simulator](https://policysim.aws.amazon.com/)

---

## 📄 License

This lab documentation is created for educational purposes as part of IKB42603 coursework.

---

**🌟 If you found this lab helpful, please star this repository!**

