# EntraID-RBAC-Lab
🔐 Azure Identity & Access Management Lab (Entra ID & RBAC)
📌 Project Overview

This project demonstrates the implementation of identity-based security in Microsoft Azure using Microsoft Entra ID (Azure AD) and Role-Based Access Control (RBAC). The lab focuses on applying the principle of least privilege through user, group, and role assignments.

No compute resources were deployed during this lab.

🎯 Objectives

Understand Azure identity management concepts

Create and manage Entra ID users and groups

Assign RBAC roles using group-based access

Enforce least privilege access

Reduce identity-related security risks

🏗 Services Used

Microsoft Entra ID (Azure Active Directory)

Azure RBAC

Azure Subscription IAM

👤 Identity Configuration
Users Created

cloud-admin-test

security-reader-test

📸 Screenshot:

![Entra ID Users](entra-users.png)

Groups Created

Cloud-Admins

Security-Readers

📸 Screenshot:

![Security Groups](entra-groups.png)

🔑 RBAC Role Assignments
Group	Role Assigned	Scope
Cloud-Admins	Contributor	Subscription
Security-Readers	Reader	Subscription

📸 Screenshot:

![RBAC Assignments](rbac-assignments.png)

⚠️ Security Risks Identified

Assigning roles directly to users increases misconfiguration risk

Over-privileged accounts increase blast radius

Lack of role separation can lead to privilege abuse

🔒 Security Controls Implemented

Group-based RBAC assignments

Least privilege role selection

Clear separation of administrative and read-only access

🧠 Key Learnings

Identity is the primary security perimeter in the cloud

Group-based RBAC simplifies access management

Reader vs Contributor roles provide effective access separation

Proper IAM design reduces insider threat risk

🔧 Recommended Improvements

Enable MFA for all users

Use Conditional Access policies

Implement Privileged Identity Management (PIM)

Audit sign-in logs regularly


Screenshots included show user creation, group assignments, and RBAC configuration.
All sensitive information has been redacted.

👤 Author

Name: Banele Ndlanzi
Focus Area: Cloud Security
Goal: Entry-level Cloud Security / SOC Analyst
