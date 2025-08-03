
# Azure Active Directory (AD) and RBAC Management Lab

## 📄 Description
This project demonstrates key identity and access management (IAM) capabilities in Microsoft Azure, focusing on Azure Active Directory (AD) and Role-Based Access Control (RBAC). The lab is divided into two parts:

- **Part I** focuses on user provisioning, dynamic groups, Azure AD tenants, guest user management, and Conditional Access Policies.
- **Part II** involves management group setup, custom RBAC role creation, and permission assignments for support ticket management and read-only access.

## 🚀 Objectives
- Create and manage Azure AD users and groups (dynamic and assigned)
- Provision an Azure AD tenant and invite guest users
- Define and test Conditional Access Policies
- Implement Azure Management Groups
- Create and assign custom RBAC roles with fine-grained permissions
- Practice secure and scalable identity management practices

## 🧰 Technologies Used
- Microsoft Azure
- Azure Active Directory (Azure AD)
- Azure Role-Based Access Control (RBAC)
- Conditional Access Policies
- Azure Management Groups

## ✅ Key Features
- User and group provisioning in Azure AD
- Dynamic group membership rules based on user attributes
- Creation of a separate Azure AD tenant
- Guest user management and role assignment
- Custom Conditional Access Policies (e.g., MFA, device/platform rules)
- Custom RBAC roles with scoped permissions
- Use of Management Groups to organize Azure subscriptions

## 📝 Tasks Overview

### Part I – Azure AD Identity Management
1. **Create and configure Azure AD users** (Canada Central region)
2. **Create Azure AD groups** with assigned and dynamic membership
3. **Create a test Azure AD tenant**
4. **Manage guest users** in Azure AD
5. **Create a custom Conditional Access Policy**
6. **Test the policy** against selected target users

### Part II – RBAC and Management Group Implementation
1. **Implement Management Groups** across subscriptions
2. **Create custom RBAC roles** (e.g., ticket submission, view-only)
3. **Assign custom roles** to designated Azure AD users
4. **Clean up** all created resources and policies

## 🖼️ Screenshots / Video Demonstration
📹 This lab was recorded via Zoom, demonstrating all steps and task completions in real time.

## 📁 Folder Structure
```
azure-ad-rbac-lab/
├── README.md
├── screenshots/       # (optional, if screenshots are captured)
└── recordings/        # (video of the lab demonstration)
```

## 🔐 Security Considerations
- Use dynamic group membership to automate identity-based policies
- Ensure Conditional Access Policies comply with least privilege principle
- Clean up unused policies, users, and RBAC roles to prevent over-permissioning

## 🧹 Cleanup Instructions
- Delete all Azure resources created during this lab, including:
  - Azure AD users, tenants, and groups
  - Management groups
  - Custom RBAC roles
  - Conditional Access Policies

## 📌 Status
✅ Completed  


## 💡 Next Steps
- Automate RBAC role assignment using Azure CLI or Bicep
- Extend Conditional Access policies with sign-in risk and compliance signals
- Integrate Microsoft Entra ID Governance for access lifecycle management
