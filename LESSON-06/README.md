# Lesson 06: Template Accounts in Active Directory

## Overview

This lesson focuses on creating and managing template user accounts in Active Directory Domain Services (AD DS).

In an organization, IT administrators frequently create user accounts for employees who belong to the same department or have similar job responsibilities.

Instead of configuring every new account manually, administrators can use template accounts to standardize user properties, group memberships, and organizational placement.

This lab demonstrates how to create a template account, configure its properties, and use it as a reference when creating new domain users.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | `corp.lab` |
| Domain Controller | Windows Server 2022 |
| Administration Tool | Active Directory Users and Computers (ADUC) |
| IT Department | IT OU |
| HR Department | HR OU |
| Finance Department | Finance OU |

## Objectives

By the end of this lesson, you should be able to:

- Understand the purpose of template accounts.
- Create a dedicated template user account.
- Configure standard user properties.
- Configure department-specific group memberships.
- Create new users using an existing template account.
- Verify inherited account properties.
- Understand security considerations when using template accounts.

---

## Task 1: Create a Template User Account

### Objective

Create a dedicated user account that will serve as a template for new IT department employees.

### Steps

1. Open **Server Manager** on the Domain Controller.
2. Navigate to **Tools > Active Directory Users and Computers**.
3. Locate the IT Organizational Unit.
4. Right-click the IT OU and select **New > User**.
5. Enter the following information:

| Field | Value |
|---|---|
| First Name | IT |
| Last Name | Template |
| User Logon Name | `IT.Template` |
| Description | Template account for IT department users |

6. Complete the account creation wizard.
7. Open the account properties.
8. Configure the appropriate user attributes.

**Important:** The template account should not be used as a normal employee account.

### Evidence

![Template User Account Created](screenshots/01-template-account-created.png)

---

## Task 2: Configure Template Account Properties

### Objective

Configure standard account properties that can be reused when creating new IT users.

### Steps

1. Open the template account properties.
2. Configure the appropriate information under the **General** tab.
3. Open the **Organization** tab.
4. Configure the department and job-related information.
5. Open the **Member Of** tab.
6. Add the appropriate security groups for the IT department.
7. Review the account configuration.

### Example Properties

| Attribute | Value |
|---|---|
| Department | Information Technology |
| Description | IT Department User Template |
| Group Membership | IT department security groups |

### Evidence

![Template Account Properties](screenshots/01-template-account-properties.png)

---

## Task 3: Configure the Template Account Security

### Objective

Ensure the template account cannot be used as a normal interactive user account.

### Steps

1. Open the template account properties.
2. Navigate to the **Account** tab.
3. Review the account settings.
4. Disable the template account.
5. Confirm that the account is disabled.

**Security Consideration:** A template account should remain disabled and should not have a reusable employee password. Never use an active template account for normal authentication.

### Evidence

![Template Account Disabled](screenshots/04-template-account-disabled.png)

---

## Task 4: Create a New User Using the Template

### Objective

Create a new IT department user based on the existing template account.

### Steps

1. Open **Active Directory Users and Computers**.
2. Locate the `IT.Template` account.
3. Right-click the template account.
4. Select **Copy**.
5. Enter the new employee's information.
6. Configure the new username and password.
7. Complete the account creation wizard.
8. Open the new user account properties.
9. Verify the copied account properties and group memberships.

### Expected Result

The new user account should inherit the applicable properties and group memberships copied from the template account.

### Evidence

![New User Created from Template](screenshots/02-template-account-properties-copy.png)

---

## Task 5: Verify the New User Account

### Objective

Verify that the new user account has the expected properties.

### Steps

1. Open the new user's properties.
2. Review the **General** tab.
3. Review the **Organization** tab.
4. Open the **Member Of** tab.
5. Confirm that the expected group memberships were copied.
6. Verify that the new account is enabled.
7. Confirm that the new user has an individual password.

### Expected Result

The new user should have the standard properties and group memberships copied from the template account, while retaining unique identity and authentication credentials.

### Evidence

![New User Account Verification](screenshots/01-template-account-properties.png)

---

## Key Concepts

| Concept | Description |
|---|---|
| Template Account | A reference account used to standardize new user account creation. |
| Copy User | Active Directory functionality that creates a new user based on an existing account. |
| Group Membership | Defines the security groups to which a user belongs. |
| Disabled Account | An account that cannot be used for normal interactive authentication. |
| User Properties | Attributes such as department, description, job title, and contact information. |

## Security Best Practices

- Keep template accounts disabled.
- Never share template account passwords with employees.
- Avoid assigning unnecessary administrative privileges.
- Review group memberships before creating new accounts.
- Ensure that every employee has a unique username and password.
- Verify the new account's permissions after copying.

## Expected Results

After completing this lesson, you should be able to:

- Create and configure template user accounts.
- Use Active Directory's Copy User functionality.
- Standardize user properties and group memberships.
- Create new domain users more efficiently.
- Apply basic security practices when managing template accounts.

## Lab Structure

```text
LESSON-06/
├── README.md
└── screenshots/
    ├── .gitkeep
    ├── 01-template-account-created.png
    ├── 02-template-account-properties.png
    ├── 03-template-account-disabled.png
    ├── 04-new-user-from-template.png
    └── 05-new-user-verification.png
```

---

**Lab Status:** Planned

**Next Lesson:** Group Management in Active Directory
