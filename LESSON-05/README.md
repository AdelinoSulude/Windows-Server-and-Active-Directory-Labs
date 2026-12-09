# Lesson 05: User Account Management (User Profiles and Home Directories)

## Overview

This lesson focuses on configuring and managing user profiles and home directories in Active Directory Domain Services (AD DS).

In a business environment, IT administrators need to provide users with centralized storage locations and manage user profile settings across domain-joined computers.

Using **Active Directory Users and Computers (ADUC)** and Windows Server file-sharing features, this lab demonstrates how to configure a roaming user profile and a network home directory.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain | `corp.lab` |
| Domain Controller | Windows Server 2022 |
| Server Name | `WINSER2022-DC01` |
| Client 01 | `DESKTOP-WIN10-1` |
| Client 02 | `DESKTOP-WIN10-2` |
| Administration Tool | Active Directory Users and Computers (ADUC) |

## Test User Account

The following domain account was used throughout this lab.

| Attribute | Value |
|---|---|
| Full Name | Adelino Sulude |
| Username | `asulude` |
| User Logon Name | `asulude@corp.lab` |
| Department | IT |
| Domain | `corp.lab` |

## Objectives

By the end of this lesson, you should be able to:

- Understand the difference between local profiles, roaming profiles, and home directories.
- Create and configure shared folders for user data.
- Configure a roaming user profile in Active Directory.
- Configure a network home directory.
- Assign a mapped network drive to a domain user.
- Verify user profile and home directory access.
- Understand the role of centralized user data management.

---

## Task 1: Create the IT User Account

### Objective

Create a dedicated domain user account for the IT department.

### User Information

| Field | Value |
|---|---|
| First Name | Adelino |
| Last Name | Sulude |
| User Logon Name | `asulude` |
| Department | IT |

### Steps

1. Open **Server Manager** on the Domain Controller.
2. Navigate to **Tools > Active Directory Users and Computers**.
3. Locate the IT Organizational Unit.
4. Right-click the IT OU and select **New > User**.
5. Enter the user information.
6. Configure a password.
7. Complete the account creation wizard.

### Evidence

![IT User Folder Structure](screenshots/01-userdata-folder-structure.png)

---

## Task 2: Create the Roaming Profile Shared Folder

### Objective

Create a centralized network location to store roaming user profiles.

### Steps

1. Log in to the Windows Server 2022 Domain Controller.
2. Open File Explorer.
3. Create a folder named `Roaming Profile`.
4. Right-click the folder and select **Properties**.
5. Open the **Sharing** tab.
6. Select **Advanced Sharing**.
7. Enable **Share this folder**.
8. Set the share name to `Roaming Profile`.
9. Configure the appropriate share and NTFS permissions.

### Network Share Path For Multiple Users at Once

```text
\\WINSER2022-DC01\Roaming Profile\%username%
```

The `%username%` variable automatically resolves to the user's account name.

For the test account `asulude`, the profile path is:

```text
\\WINSER2022-DC01\Roaming Profile\asulude
```

### Evidence

![Roaming Profile Shared Folder](screenshots/04-home-directory-configuration.png)

---

## Task 3: Verify Shared Folder Access and Permissions

### Objective

Verify that the domain user can access and write to the roaming profile shared folder.

### Steps

1. Sign in to a domain-joined client using the `CORP\asulude` account.
2. Press `Win + R`.
3. Enter the following network path:

```text
\\WINSER2022-DC01\Roaming Profile
```

4. Press Enter.
5. Verify that the shared folder opens successfully.
6. Create a temporary test folder named `asulude-test`.
7. Confirm that the folder is created successfully.
8. Delete the temporary test folder after verification.

### Expected Result

The `asulude` account should be able to access the network share and create a folder, confirming that write access is available.

### Evidence

![Roaming Profile Share Access](screenshots/02-home-folder-permissions.png)

---

## Task 4: Configure the Roaming User Profile

### Objective

Assign a roaming profile path to the `asulude` account.

### Steps

1. Open **Active Directory Users and Computers**.
2. Locate the `asulude` account in the IT OU.
3. Right-click the account and select **Properties**.
4. Open the **Profile** tab.
5. Under **Profile path**, enter:

```text
\\WINSER2022-DC01\Roaming Profile\%username%
```

6. Click **Apply**.
7. Click **OK**.

### Expected Result

The `asulude` account should be configured to use the roaming profile network location.

After the user signs in and the profile is initialized, Windows creates the corresponding profile folder on the server.

The profile folder observed in this lab was:

```text
asulude.V6
```

The `.V6` suffix identifies the Windows profile version.

### Evidence

![Roaming Profile Configuration](screenshots/04-roaming-profile-configuration.png)

![Roaming Profile Folder Created](screenshots/05-roaming-profile-created.png)

---

## Task 5: Validate the Roaming User Profile

### Objective

Verify that the roaming profile works across domain-joined computers.

### Steps

1. Sign in to `DESKTOP-WIN10-1` using `CORP\asulude`.
2. Create a test folder and file in the user's profile.
3. Sign out normally to allow profile synchronization.
4. Sign in to `DESKTOP-WIN10-2` using the same domain account.
5. Verify the availability of the supported profile settings and test data.
6. Sign out normally.

### Expected Result

The roaming profile should synchronize supported user profile settings and data between the domain-joined computers.

### Evidence

![Roaming Profile Validation](screenshots/07-roaming-profile-test.png)

![Roaming Profile Validation](screenshots/07-roaming-profile-test1.png)

---

## Task 6: Configure the Home Directory

### Objective

Configure a dedicated network home directory for the `asulude` account.

### Steps

1. Create a separate shared folder for user home directories on the Domain Controller.
2. Configure the appropriate share and NTFS permissions.
3. Open **Active Directory Users and Computers**.
4. Locate the `asulude` account.
5. Right-click the account and select **Properties**.
6. Open the **Profile** tab.
7. Under **Home folder**, select **Connect**.
8. Select drive letter `H:`.
9. Enter the network path of the user's home directory.
10. Click **Apply** and **OK**.

### Expected Result

The `asulude` account should have a dedicated network home directory mapped to drive `H:`.

### Evidence

![Home Directory Configuration](screenshots/04-home-directory-configuration.png)

---

## Task 7: Validate Home Directory Access

### Objective

Verify that the home directory is accessible from a domain-joined computer.

### Steps

1. Sign in to `DESKTOP-WIN10-1` using `CORP\asulude`.
2. Open File Explorer.
3. Navigate to **This PC**.
4. Verify that the mapped `H:` drive is available.
5. Open the drive.
6. Verify that the user can access the personal network folder.
7. Create a test file to confirm write access.
8. Verify that the file is stored in the corresponding folder on the Domain Controller.

### Expected Result

The `H:` drive should be accessible to `asulude`, providing a dedicated network storage location for personal files.

### Evidence

![Home Directory Access](screenshots/06-validate-home-directory.png)

![Home Directory Access](screenshots/06-validate-home-directory1.png)

---

## Key Concepts

| Feature | Purpose |
|---|---|
| Local User Profile | Stores user profile data locally on a computer. |
| Roaming User Profile | Stores supported user profile data on a network location and synchronizes it during sign-in and sign-out. |
| Home Directory | Provides a dedicated personal network storage location for a user. |
| NTFS Permissions | Control access to files and folders on the Windows file system. |
| Share Permissions | Control access to folders over the network. |
| UNC Path | Identifies a network resource using the `\\Server\Share\Folder` format. |
| Mapped Network Drive | Assigns a drive letter to a network location. |

## Roaming Profile vs. Home Directory

| Roaming Profile | Home Directory |
|---|---|
| Stores supported Windows user profile settings and data. | Stores personal user files. |
| Configured through the Profile path field. | Configured through the Home folder field. |
| Synchronizes during sign-in and sign-out. | Provides access to centralized network storage. |
| Uses a roaming profile network path. | Can be mapped to a drive letter such as `H:`. |

## Expected Results

After completing this lesson, you should be able to:

- Manage user profile settings through Active Directory.
- Configure a roaming user profile.
- Create and manage shared folders for user data.
- Configure a network home directory.
- Map a home directory to a network drive.
- Verify user access to centralized storage.
- Understand the differences between roaming profiles and home directories.

## Lab Structure

```text
LESSON-05/
├── README.md
└── screenshots/
    ├── .gitkeep
    ├── 01-it-user-account-created.png
    ├── 02-roaming-profile-folder.png
    ├── 03-roaming-profile-access.png
    ├── 04-roaming-profile-configuration.png
    ├── 05-roaming-profile-created.png
    ├── 06-roaming-profile-validation.png
    ├── 07-home-directory-configuration.png
    ├── 08-home-directory-access.png
    └── 09-home-directory-write-test.png
```

---

**Lab Status:** Completed

**Next Lesson:** Group Management in Active Directory
