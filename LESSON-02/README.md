# LESSON 02 – Creating and Managing Organizational Units (OUs)

## 1. Overview

This lab focuses on creating and managing Organizational Units (OUs) in Active Directory Domain Services (AD DS).

Organizational Units provide a logical structure for organizing Active Directory objects, simplifying administration, enabling Group Policy application and supporting delegated administration.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2022 |
| Domain Name | corp.lab |
| Domain Controller | Windows Server 2022 |
| Client 1 | DESKTOP-WIN10-1 |
| Client 2 | DESKTOP-WIN10-2 |
| Virtualization | Oracle VirtualBox |
| Management Tool | Active Directory Users and Computers (ADUC) |
| PowerShell Module | ActiveDirectory |

## 3. Objectives

- Understand the purpose of Organizational Units.
- Create and manage Organizational Units using ADUC.
- Build a hierarchical OU structure.
- Organize users, computers, groups and servers.
- Understand the relationship between OUs and Security Groups.
- Enable protection against accidental deletion.
- Manage and verify OUs using PowerShell.

## 4. Organizational Unit Structure

The following OU hierarchy was designed for the `corp.lab` Active Directory environment.

```text
corp.lab
│
└── Company
    │
    ├── Users
    │   │
    │   └── Department
    │       ├── HR
    │       ├── IT
    │       └── Finance
    │
    ├── Computers
    │   │
    │   └── Workstations
    │
    ├── Groups
    │
    └── Servers
```

### OU Structure Description

| Organizational Unit | Purpose |
|---|---|
| Company | Main organizational container for company resources |
| Users | Organizes user-related OUs |
| Department | Groups departmental user accounts |
| HR | Contains Human Resources user accounts |
| IT | Contains Information Technology user accounts |
| Finance | Contains Finance user accounts |
| Computers | Organizes computer-related OUs |
| Workstations | Contains client workstation computer accounts |
| Groups | Organizes security and distribution groups |
| Servers | Organizes server computer accounts |

## 5. Practical Implementation

### Task 1 – Access Active Directory Users and Computers

1. Log in to the Domain Controller.
2. Open Server Manager.
3. Navigate to Tools.
4. Select Active Directory Users and Computers.
5. Expand the `corp.lab` domain.

### Task 2 – Create the Company OU

1. Right-click the `corp.lab` domain.
2. Select New → Organizational Unit.
3. Enter `Company` as the OU name.
4. Enable Protect container from accidental deletion.
5. Click OK.
![Company OU Created](screenshots/01-company-ou-created.png)
![Main Company OUs](screenshots/06-main-company-ous-created.png)
### Task 3 – Create the Main Organizational Units

Inside the `Company` OU, create:

- Users
- Computers
- Groups
- Servers

Enable protection against accidental deletion for each OU.
![OU Hierarchy](screenshots/02-ou-hierarchy.png)

### Task 4 – Create Departmental OUs

Inside `Users`, create the `Department` OU.

Inside `Department`, create:

- HR
- IT
- Finance

These OUs provide a logical separation of user accounts according to their respective departments.
![Departmental OUs](screenshots/07-departmental-ous-created.png)

### Task 5 – Create the Workstations OU

Inside `Computers`, create the `Workstations` OU.

This OU provides a dedicated location for managing domain-joined client computers.

The lab clients are:

- DESKTOP-WIN10-1
- DESKTOP-WIN10-2
- 
![Workstations OU](screenshots/03-workstations-ou.png)

![DESKTOP-WIN10-1 Moved](screenshots/04-desktop-win10-1-moved.png)

![DESKTOP-WIN10-2 Moved](screenshots/05-desktop-win10-2-moved.png)

### Task 6 – Understand OU Protection

The Protect container from accidental deletion option helps prevent the accidental deletion of important Active Directory OUs.

This is an important administrative safeguard when managing production Active Directory environments.
![OU Protection](screenshots/08-ou-protection.png)

## 7. Organizational Units vs Security Groups

An important concept in Active Directory administration is understanding the difference between an OU and a Security Group.

| Feature | Organizational Unit | Security Group |
|---|---|---|
| Organizes AD objects | Yes | No |
| Supports Group Policy linking | Yes | No, not directly |
| Supports delegation of administration | Yes | Can be used to assign delegated permissions |
| Controls access to shared resources | Not directly | Yes |
| Groups users for permission management | No | Yes |

### Practical Example

The HR OU organizes Human Resources user accounts.

A separate security group, such as `GG_HR`, can contain HR employees and be used to assign permissions to departmental resources.

**Key principle:**

- OUs are primarily used for administrative organization, Group Policy and delegation.
- Security Groups are primarily used for access control and resource permissions.

## 8. Expected Outcomes

Upon completing this lab, the following objectives should be achieved:

- Created the main `Company` OU.
- Established the Users, Computers, Groups and Servers OUs.
- Created the Department OU under Users.
- Created HR, IT and Finance departmental OUs.
- Created the Workstations OU under Computers.
- Applied protection against accidental deletion.
- Practiced Active Directory OU administration using ADUC and PowerShell.

## 9. Skills Demonstrated

- Active Directory Domain Services administration.
- Organizational Unit creation and management.
- Active Directory hierarchical design.
- Windows Server administration.
- PowerShell administration.
- Active Directory object organization.
- Understanding of Group Policy and delegated administration concepts.

## 10. Screenshots and Evidence

Screenshots documenting the practical implementation are stored in the `screenshots` directory.

Recommended evidence:

| Screenshot | Description |
|---|---|
| 01-company-ou-created.png | Company OU creation |
| 02-ou-hierarchy.png | Complete OU hierarchy |
| 03-departmental-ous.png | HR, IT and Finance OUs |
| 04-workstations-ou.png | Workstations OU |
| 05-ou-protection.png | Accidental deletion protection |

## 11. Lab Status

**Status: COMPLETED**

The practical exercise covered the creation and organization of Active Directory Organizational Units, establishing a hierarchical structure for the `corp.lab` domain.

---

**Repository:** Windows-Server-and-Active-Directory-Labs

**Domain:** corp.lab

**Next Lesson:** LESSON 03 – Creating and Managing Active Directory Users and Security Groups.
