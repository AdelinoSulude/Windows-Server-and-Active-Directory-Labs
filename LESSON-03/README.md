# LESSON 03 – User Account Management

## 1. Overview

This lab focuses on managing Active Directory user accounts using Active Directory Users and Computers (ADUC).

User account management is a fundamental responsibility of IT Support and Windows Server administrators. It involves maintaining user access, managing passwords, controlling account status and updating user information.

The practical exercises simulate common IT Support scenarios encountered in enterprise environments.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2022 |
| Domain Name | corp.lab |
| Domain Controller | Windows Server 2022 |
| Client 1 | DESKTOP-WIN10-1 |
| Client 2 | DESKTOP-WIN10-2 |
| User Management Tool | Active Directory Users and Computers (ADUC) |
| User OU | Company/Users/Department |
| Departments | HR, IT, Finance |

## 3. Objectives

- Create and manage Active Directory user accounts.
- Reset forgotten user passwords.
- Disable user accounts.
- Enable previously disabled accounts.
- Configure user account expiration.
- Modify user account properties.
- Understand the difference between disabling, enabling, expiring and deleting accounts.
- Perform basic user account lifecycle management.

## 4. Active Directory Organizational Structure

The practical exercises use the existing OU hierarchy established in Lesson 02.

```text
corp.lab
└── Company
    └── Users
        └── Department
            ├── HR
            ├── IT
            └── Finance
```

## 5. Practical Implementation

### Task 1 – Create Test User Accounts

Three test user accounts were created in their respective departmental Organizational Units.

| Full Name | Username | Department |
|---|---|---|
| Adelino Sulude | asulude | IT |

**Procedure:**

1. Open Active Directory Users and Computers.
2. Navigate to the appropriate departmental OU.
3. Right-click the OU.
4. Select New → User.
5. Enter the user's first name and last name.
6. Configure the User Logon Name.
7. Set an initial password.
8. Configure the appropriate password options.
9. Complete the account creation process.

### Task 2 – Reset a User Password

**Scenario:** An HR employee forgets their password and cannot access their domain account.

**User:** Adelino Sulude (`asulude`).

**Procedure:**

1. Open Active Directory Users and Computers.
2. Navigate to the HR OU.
3. Locate the `jsmith` account.
4. Right-click the account.
5. Select Reset Password.
6. Enter and confirm a new temporary password.
7. Select User must change password at next logon.
8. Confirm the operation.

**Expected outcome:**

The user's password is reset, and the user is required to establish a new password during the next logon.

### Task 3 – Disable a User Account

**Scenario:** An employee temporarily leaves the organization or their access must be suspended.

**User:** Adelino Sulude (`asulude`).

**Procedure:**

1. Navigate to the HR OU.
2. Locate the `jsmith` account.
3. Right-click the account.
4. Select Disable Account.
5. Confirm the operation.

**Expected outcome:**

The user account becomes disabled and can no longer be used for normal domain authentication.

### Task 4 – Enable a Disabled User Account

**Scenario:** An employee returns to work and their account access must be restored.

**User:** Adelino Sulude (`asulude`).

**Procedure:**

1. Locate the previously disabled account.
2. Right-click the account.
3. Select Enable Account.
4. Confirm the operation.

**Expected outcome:**

The account is enabled again, restoring its ability to authenticate, subject to other account restrictions and policies.

### Task 5 – Configure Account Expiration

**Scenario:** A temporary employee has a contract with a defined expiration date.

**User:** Adelino Sulude (`asulude`).

**Procedure:**

1. Open Active Directory Users and Computers.
2. Navigate to the Finance OU.
3. Open the properties of `dbrown`.
4. Select the Account tab.
5. Locate the Account expires section.
6. Select End of.
7. Specify the expiration date.
8. Apply and confirm the changes.

**Expected outcome:**

The account is configured to expire on the specified date.

**Important:** Account expiration does not delete the user object. The account remains in Active Directory, but authentication is restricted after expiration.

### Task 6 – Modify User Account Properties

**Scenario:** An employee's job title and departmental information need to be updated.

**User:** Adelino Sulude (`asulude`).

**Procedure:**

1. Open Active Directory Users and Computers.
2. Navigate to the IT OU.
3. Open the properties of `mjohnson`.
4. Select the appropriate properties tab.
5. Update the relevant user information.

Example information:

| Attribute | Value |
|---|---|
| Job Title | IT Support Technician |
| Department | Information Technology |
| Description | IT Support Department |

6. Apply the changes.

**Expected outcome:**

The user's Active Directory properties reflect the updated organizational information.

## 6. Understanding User Account Management Operations

| Operation | Description |
|---|---|
| Reset Password | Assigns a new password to an existing account |
| Disable Account | Prevents normal authentication using the account |
| Enable Account | Restores the enabled status of an account |
| Account Expiration | Restricts authentication after a configured expiration date |
| Change Properties | Updates user information and account attributes |
| Delete Account | Removes the user object from Active Directory |

### Important Administrative Consideration

Disabling an account is generally preferable to immediately deleting it when an employee leaves an organization.

This preserves the account object and its attributes for administrative review and offboarding procedures.

Account disabling alone does not complete a secure employee offboarding process. Existing sessions, active tokens, group memberships and access to other systems may require separate attention.

## 7. Screenshots and Evidence

Screenshots documenting the practical implementation are stored in the `screenshots` directory.

| Screenshot | Description |
|---|---|
| 01-user-accounts-created.png | Test user accounts created |
| 02-password-reset.png | User password reset |
| 03-password-change-required.png | Password change at next logon configured |
| 04-user-account-disabled.png | User account disabled |
| 05-user-account-enabled.png | User account enabled |
| 06-account-expiration.png | Account expiration configured |
| 07-user-properties-updated.png | User account properties modified |
| 08-user-account-verification.png | Final user account verification |

## 8. Skills Demonstrated

- Active Directory user account administration.
- Password reset and account recovery.
- User account activation and deactivation.
- Account expiration management.
- User attribute administration.
- Basic identity and access management.
- Windows Server administration.
- IT Support N1/N2 operational procedures.

## 9. Lab Status

**Status: COMPLETED**

The practical exercise covered the creation and management of Active Directory user accounts, including password resets, account disabling and enabling, account expiration and modification of user properties.

All practical activities were performed using Active Directory Users and Computers (ADUC).

---

**Repository:** Windows-Server-and-Active-Directory-Labs

**Domain:** corp.lab

**Next Lesson:** LESSON 04 – Creating and Managing Active Directory Security Groups.
