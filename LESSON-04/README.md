# Lesson 04: User Account Management (Account and Time Restrictions)

## Overview

This lesson focuses on managing user account access restrictions in Active Directory Domain Services (AD DS).

In a business environment, administrators may need to restrict the computers from which users can sign in and define specific days and times when user accounts are allowed to access the domain.

Using **Active Directory Users and Computers (ADUC)**, this lab demonstrates how to configure workstation restrictions and logon hours for domain user accounts.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | `corp.lab` |
| Domain Controller | Windows Server 2022 |
| Client 01 | `DESKTOP-WIN10-1` |
| Client 02 | `DESKTOP-WIN10-2` |
| Administration Tool | Active Directory Users and Computers (ADUC) |

### Test User Accounts

The following accounts were created in Lesson 03 and will be reused in this lab.

| Username | Department | Exercise |
|---|---|---|
| `jsmith` | HR | Log On To restrictions |
| `mjohnson` | IT | Logon Hours restrictions |
| `dbrown` | Finance | Additional testing |

## Objectives

By the end of this lesson, you should be able to:

- Configure the computers from which a domain user can sign in.
- Restrict user logon access to specific days and times.
- Test account restrictions on domain-joined computers.
- Remove restrictions and restore normal account access.
- Understand the difference between workstation restrictions and logon hours.

---

## Task 1: Configure Log On To (Workstation Restrictions)

### Objective

Restrict the `jsmith` account so that it can only sign in to an authorized domain computer.

### Steps

1. Log in to the Domain Controller using an administrative account.
2. Open **Server Manager**.
3. Navigate to **Tools > Active Directory Users and Computers**.
4. Locate the `jsmith` account under the HR Organizational Unit.
5. Right-click the account and select **Properties**.
6. Open the **Account** tab.
7. Click **Log On To**.
8. Select **The following computers**.
9. Add `DESKTOP-WIN10-1` as the authorized workstation.
10. Click **OK** and apply the changes.

### Expected Configuration

The `jsmith` account should be allowed to sign in only to `DESKTOP-WIN10-1`.

### Evidence

![Log On To Workstation Restrictions](screenshots/01-logon-workstations.png)

---

## Task 2: Configure Logon Hours (Time Restrictions)

### Objective

Configure the `mjohnson` account to allow sign-in only during specific working hours.

### Steps

1. Open **Active Directory Users and Computers**.
2. Locate the `mjohnson` account under the IT Organizational Unit.
3. Right-click the account and select **Properties**.
4. Open the **Account** tab.
5. Click **Logon Hours**.
6. Select the permitted time slots.
7. Mark the remaining time slots as **Logon Denied**.
8. Click **OK** to save the configuration.
9. Apply the changes.

### Example Configuration

For this lab, use the following example schedule:

| Day | Permitted Hours |
|---|---|
| Monday – Friday | 08:00 – 17:00 |
| Saturday | Denied |
| Sunday | Denied |

**Note:** The Logon Hours interface uses hourly time slots. The selected intervals must reflect the intended schedule as closely as possible.

### Evidence

![Logon Hours Configuration](screenshots/02-logon-hours.png)

---

## Task 3: Test Account Restrictions

### Objective

Verify that the restrictions configured in Tasks 1 and 2 behave as expected.

### Test A: Workstation Restriction

1. Start `DESKTOP-WIN10-1`.
2. Attempt to sign in using the `jsmith` account.
3. Confirm that the authorized workstation allows the account to sign in.
4. Start `DESKTOP-WIN10-2`.
5. Attempt to sign in using the same account.
6. Verify whether the workstation restriction prevents the unauthorized sign-in.

### Test B: Logon Hours Restriction

1. Attempt to sign in using the `mjohnson` account during an allowed period.
2. Confirm that the account can authenticate.
3. Test again during a denied period.
4. Verify whether the account is prevented from signing in.

**Important:** Perform these tests using the actual domain sign-in process. Existing sessions may not be automatically terminated when logon hours expire. The restriction primarily controls subsequent authentication attempts; do not assume that an already signed-in user will be immediately logged off.

### Evidence

![Account Restriction Testing](screenshots/03-account-restriction-test.png)

---

## Task 4: Remove Account Restrictions

### Objective

Restore normal sign-in permissions for the accounts used in this lab.

### Steps

**For `jsmith`:**

1. Open the account properties in Active Directory Users and Computers.
2. Navigate to the **Account** tab.
3. Click **Log On To**.
4. Select **All computers**.
5. Click **OK**.

**For `mjohnson`:**

1. Open the account properties.
2. Navigate to the **Account** tab.
3. Click **Logon Hours**.
4. Select all time slots.
5. Set them to **Logon Permitted**.
6. Click **OK**.

### Verification

Confirm that both accounts can sign in without the restrictions configured in the previous tasks.

### Evidence

![Account Restrictions Removed](screenshots/04-restrictions-removed.png)

---

## Key Concepts

| Feature | Purpose |
|---|---|
| Log On To | Restricts the computers from which a user can sign in. |
| Logon Hours | Defines the days and times when a user is permitted to authenticate. |
| Account Expiration | Defines the date after which an account is no longer valid. |

**Important distinction:** Account Expiration was covered in Lesson 03. Logon Hours and Log On To are separate account restrictions and do not replace account expiration.

## Expected Results

After completing this lesson, you should be able to:

- Configure workstation restrictions for domain user accounts.
- Define permitted and denied logon periods.
- Test account restrictions on domain-joined Windows clients.
- Restore normal account access by removing restrictions.
- Manage basic user access controls through Active Directory Users and Computers.

## Lab Structure

```text
LESSON-04/
├── README.md
└── screenshots/
    ├── .gitkeep
    ├── 01-logon-workstations.png
    ├── 02-logon-hours.png
    ├── 03-account-restriction-test.png
    └── 04-restrictions-removed.png
```

---

**Lab Status:** In Progress

**Next Lesson:** Group Management in Active Directory
