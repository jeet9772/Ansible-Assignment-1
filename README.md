# Assignment 1 - UserManager

## Project Management System

### Objective

The objective of this assignment is to create a complete **User and Project Management System using Ansible Ad-Hoc commands**.

The system includes:

* Development Team (`dev-team`)
* DevOps Team (`devops-team`)
* Admin Group (`admin-group`)
* 9 users with custom UIDs starting from 2000
* Different login shells
* Password expiry policies
* Sudo access
* Personal workspaces
* Team collaboration directories
* Project-specific directories
* Shared resources
* Archive directory
* Admin-only areas
* Advanced permissions and ACLs

---

# 1. Team Structure

Three groups were created for the organization.

### 1.1 Create Development Team

```bash
ansible all -m group -a "name=dev-team state=present" -b
```

**Screenshot 01 - Create dev-team**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 04 57 PM" src="https://github.com/user-attachments/assets/e396d060-f31b-49a4-9325-00c8c84e02f0" />


---

### 1.2 Create DevOps Team

```bash
ansible all -m group -a "name=devops-team state=present" -b
```

**Screenshot 02 - Create devops-team**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 15 46 PM" src="https://github.com/user-attachments/assets/28728e2c-bee0-457e-8b96-d87a32bb96e0" />


---

### 1.3 Create Admin Group

```bash
ansible all -m group -a "name=admin-group state=present" -b
```

**Screenshot 03 - Create admin-group**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 18 50 PM" src="https://github.com/user-attachments/assets/0952241c-1451-4fac-8d41-e250d997d93d" />


---

### 1.4 Verify All Groups

```bash
ansible all -m shell -a "getent group dev-team devops-team admin-group"


# ########.    2. Advanced User Management

A total of **9 users** were created.

| Team        | Users                                 | UID Range |
| ----------- | ------------------------------------- | --------- |
| Development | devuser1, devuser2, devuser3          | 2000-2002 |
| DevOps      | devopsuser1, devopsuser2, devopsuser3 | 2003-2005 |
| Admin       | adminuser1, adminuser2, adminuser3    | 2006-2008 |

---

## 2.1 Create Development Users

```bash
ansible all -m user -a "name=devuser1 uid=2000 group=dev-team shell=/bin/bash create_home=yes" -b

ansible all -m user -a "name=devuser2 uid=2001 group=dev-team shell=/bin/bash create_home=yes" -b

ansible all -m user -a "name=devuser3 uid=2002 group=dev-team shell=/bin/bash create_home=yes" -b
```

**Screenshot 04 - Development Users**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 25 17 PM" src="https://github.com/user-attachments/assets/dd061b28-3ed3-40d4-9964-8d7140c50df6" />


---

## 2.2 Create DevOps Users

```bash
ansible all -m user -a "name=devopsuser1 uid=2003 group=devops-team shell=/bin/bash create_home=yes" -b

ansible all -m user -a "name=devopsuser2 uid=2004 group=devops-team shell=/bin/bash create_home=yes" -b

ansible all -m user -a "name=devopsuser3 uid=2005 group=devops-team shell=/bin/bash create_home=yes" -b
```

**Screenshot 05 - DevOps Users**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 26 53 PM" src="https://github.com/user-attachments/assets/a858be71-59fc-4285-ad9f-b09a4ff0b103" />


---

## 2.3 Create Admin Users

```bash
ansible all -m user -a "name=adminuser1 uid=2006 group=admin-group shell=/bin/bash create_home=yes" -b

ansible all -m user -a "name=adminuser2 uid=2007 group=admin-group shell=/bin/bash create_home=yes" -b

ansible all -m user -a "name=adminuser3 uid=2008 group=admin-group shell=/bin/bash create_home=yes" -b
```

**Screenshot 06 - Admin Users**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 28 11 PM" src="https://github.com/user-attachments/assets/a82be330-02cf-4887-874e-e0b3f87b5e94" />


---

# 3. UID and User Verification

Custom UIDs starting from `2000` were assigned to all users.

```bash
ansible all -m shell -a "getent passwd devuser1 devuser2 devuser3 devopsuser1 devopsuser2 devopsuser3 adminuser1 adminuser2 adminuser3"
```

**Screenshot 07 - UID Verification**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 29 38 PM" src="https://github.com/user-attachments/assets/850ace7d-d57f-408d-b816-4a7d40c5492d" />


---

## 3.1 Verify User and Group Membership

```bash
ansible all -m shell -a "id devuser1; id devuser2; id devuser3; id devopsuser1; id devopsuser2; id devopsuser3; id adminuser1; id adminuser2; id adminuser3"
```

**Screenshot 08 - User Group Mapping**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 32 17 PM" src="https://github.com/user-attachments/assets/1307bd41-e5a7-465f-9ea6-473ca9040f22" />


---

# 4. Login Shell Configuration

Different login shells were configured according to the team role.

Example:

```bash
ansible all -m user -a "name=devuser1 shell=/bin/bash" -b
ansible all -m user -a "name=devopsuser1 shell=/bin/sh" -b
ansible all -m user -a "name=adminuser1 shell=/bin/bash" -b
```

Verify the configured shells:

```bash
ansible all -m shell -a "getent passwd devuser1 devopsuser1 adminuser1"
```

**Screenshot 9 - Login Shell Verification**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 33 29 PM" src="https://github.com/user-attachments/assets/472feb42-ee0c-4fa8-81a0-10b4c5589eb8" />


---

# 5. Password Expiry Policy

Password expiry was configured using `chage`.

The maximum password age was set to **30 days**.

## 5.1 Development Users

```bash
ansible all -m shell -a "chage -M 30 devuser1 && chage -M 30 devuser2 && chage -M 30 devuser3" -b
```

**Screenshot 10 - Development Password Policy**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 38 03 PM" src="https://github.com/user-attachments/assets/2eac74ba-68ac-4a7b-a2df-34e8608ca4d7" />


---

## 5.2 DevOps Users

```bash
ansible all -m shell -a "chage -M 30 devopsuser1 && chage -M 30 devopsuser2 && chage -M 30 devopsuser3" -b
```

**Screenshot 11 - DevOps Password Policy**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 39 47 PM" src="https://github.com/user-attachments/assets/8e811f37-75e1-4d59-acf7-f437ffe9f3da" />


---

## 5.3 Admin Users

```bash
ansible all -m shell -a "chage -M 30 adminuser1 && chage -M 30 adminuser2 && chage -M 30 adminuser3" -b
```

**Screenshot 12 - Admin Password Policy**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 41 20 PM" src="https://github.com/user-attachments/assets/3e834674-45f3-4ce2-9f3c-fda07e66c81d" />


---

# 6. Sudo Access

The `admin-group` was given sudo access.

Create sudoers configuration:

```bash
ansible all -m copy -a "content='%admin-group ALL=(ALL) ALL\n' dest=/etc/sudoers.d/admin-group mode=0440" -b
```

**Screenshot 13 - Sudoers Configuration**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 43 43 PM" src="https://github.com/user-attachments/assets/78c57bb3-6c85-4d89-a740-782bd7b6938f" />


---

## 6.1 Validate Sudo Configuration

```bash
ansible all -m shell -a "visudo -c"
```


---

# 7. Personal Workspace

Each user has a personal workspace inside their home directory.

Example:

```bash
ansible all -m file -a "path=/home/devuser1/workspace state=directory owner=devuser1 group=dev-team mode=0700" -b

ansible all -m file -a "path=/home/devuser2/workspace state=directory owner=devuser2 group=dev-team mode=0700" -b

ansible all -m file -a "path=/home/devuser3/workspace state=directory owner=devuser3 group=dev-team mode=0700" -b
```

Similar workspaces were created for DevOps and Admin users.

Verify:

```bash
ansible all -m shell -a "ls -ld /home/devuser1/workspace /home/devuser2/workspace /home/devuser3/workspace"
```

**Screenshot 14 - Personal Workspaces**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 52 17 PM" src="https://github.com/user-attachments/assets/82a51104-ae5c-43c0-ad81-59eb1a42f632" />


---

## 7.1 Personal Workspace Permissions

The personal workspace is configured so that:

* Owner has full access
* Other users do not have write access
* Workspace ownership belongs to the respective user

```bash
ansible all -m shell -a "ls -ld /home/devuser1/workspace"
```

**Screenshot 15 - Workspace Permissions**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 1 58 40 PM" src="https://github.com/user-attachments/assets/1802dfc9-eaee-406a-9b57-a24f8efa0e40" />



---

# 8. Team Collaboration Directories

Team collaboration directories were created under `/team-data`.

```bash
ansible all -m file -a "path=/team-data/dev-team state=directory owner=root group=dev-team mode=0770" -b

ansible all -m file -a "path=/team-data/devops-team state=directory owner=root group=devops-team mode=0770" -b

ansible all -m file -a "path=/team-data/admin-group state=directory owner=root group=admin-group mode=0770" -b
```

**Screenshot 16 - Team Directories**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 00 00 PM" src="https://github.com/user-attachments/assets/7ebfa40a-10ba-4499-a88d-8c9d0a9966f1" />


---

## 8.1 Team Directory ACL

ACLs were configured to provide appropriate access to teams.

Example:

```bash
ansible all -m shell -a "setfacl -m g:dev-team:rwx /team-data/dev-team" -b

ansible all -m shell -a "setfacl -m g:devops-team:rwx /team-data/devops-team" -b

ansible all -m shell -a "setfacl -m g:admin-group:rwx /team-data/admin-group" -b
```

Verify:

```bash
ansible all -m shell -a "getfacl /team-data/dev-team"
```

**Screenshot 17 - Team ACL Verification**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 01 13 PM" src="https://github.com/user-attachments/assets/8d5810ca-e0c8-423c-aa2a-073d7ee854dd" />


---

# 9. Project Directories

Three project directories were created:

1. WebApp
2. API
3. Mobile

Base directory:

```bash
ansible all -m file -a "path=/projects state=directory mode=0755" -b
```

---

## 9.1 WebApp Project

```bash
ansible all -m file -a "path=/projects/WebApp state=directory owner=root group=dev-team mode=0775" -b
```

**Screenshot 18 - WebApp Directory**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 03 15 PM" src="https://github.com/user-attachments/assets/e832f136-31c4-46cb-8bce-60d97c967f89" />


---

## 9.2 API Project

```bash
ansible all -m file -a "path=/projects/API state=directory owner=root group=devops-team mode=0775" -b
```

**Screenshot 19 - API Directory**

![Screenshot 2026-08-19 at 2 05 07 PM](https://github.com/user-attachments/assets/db1aef65-5d11-48bc-9936-e77967f395e0)


---

## 9.3 Mobile Project

```bash
ansible all -m file -a "path=/projects/Mobile state=directory owner=root group=dev-team mode=0775" -b
```

**Screenshot 20 - Mobile Directory**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 06 31 PM" src="https://github.com/user-attachments/assets/0a7561d9-8c40-4cc4-893a-595763d08192" />


---

# 10. Project Permission Matrix

Project directories follow this access model:

| User/Team     | Access      |
| ------------- | ----------- |
| Project Lead  | Full Access |
| Assigned Team | Read/Write  |
| Other Teams   | Read Only   |

ACLs were used to provide the required permissions.

Example:

```bash
ansible all -m shell -a "setfacl -m g:dev-team:rwx /projects/WebApp" -b

ansible all -m shell -a "setfacl -m g:devops-team:rx /projects/WebApp" -b
```

Verify:

```bash
ansible all -m shell -a "getfacl /projects/WebApp"
```

**Screenshot 21 - Project ACL Verification**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 08 11 PM" src="https://github.com/user-attachments/assets/c68bb1e3-c368-408c-9d5f-11e5314d17a5" />


---

# 11. Shared Resources

A shared resources directory was created for all teams.

```bash
ansible all -m file -a "path=/shared-resources state=directory owner=root group=dev-team mode=0770" -b
```

ACLs were configured for all teams:

```bash
ansible all -m shell -a "setfacl -m g:dev-team:rwx /shared-resources" -b

ansible all -m shell -a "setfacl -m g:devops-team:rwx /shared-resources" -b

ansible all -m shell -a "setfacl -m g:admin-group:rwx /shared-resources" -b
```

**Screenshot 22 - Shared Resources**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 09 36 PM" src="https://github.com/user-attachments/assets/c7344c47-a724-470a-b6ce-e80fb4a611f8" />


---

## 11.1 Verify Shared Resources ACL

```bash
ansible all -m shell -a "getfacl /shared-resources"
```

Expected access:

```text
dev-team      : rwx
devops-team   : rwx
admin-group   : rwx
```

**Screenshot 23 - Shared Resources ACL**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 11 13 PM" src="https://github.com/user-attachments/assets/9f0ea10c-01dd-4724-bdcc-33d6516c49ea" />



---

# 12. Archive Directory

An archive directory was created for completed projects.

```bash
ansible all -m file -a "path=/archive state=directory owner=root group=root mode=0755" -b
```

**Screenshot 24 - Archive Directory**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 11 57 PM" src="https://github.com/user-attachments/assets/fbbea10f-5ccc-43e1-9350-b065f00e19d8" />




---

## 12.1 Archive Read-Only Access

The archive directory is intended to provide read-only access to users.

Example:

```bash
ansible all -m shell -a "chmod 755 /archive" -b
```

Verify:

```bash
ansible all -m shell -a "ls -ld /archive"
```

**Screenshot 25 - Archive Permissions**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 15 09 PM" src="https://github.com/user-attachments/assets/85f397a2-3573-4e24-835f-a7646ab34eb8" />


---

# 13. Admin Areas

Admin areas were created for administrative operations.

```bash
ansible all -m file -a "path=/admin-area state=directory owner=root group=admin-group mode=0770" -b
```

**Screenshot 26- Admin Area**

![Screenshot 2026-08-19 at 2 16 21 PM](https://github.com/user-attachments/assets/daec71f0-e690-4016-a2b9-265977e70415)


---

## 13.1 Admin Area Security

Only members of `admin-group` should have full access to the admin area.

```bash
ansible all -m shell -a "setfacl -m g:admin-group:rwx /admin-area" -b

ansible all -m shell -a "getfacl /admin-area"
```

**Screenshot 27 - Admin Area ACL**

<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 17 37 PM" src="https://github.com/user-attachments/assets/d7690217-9af0-46a0-860c-0a0bc7b68b0c" />


---

# 14. Final Verification

The complete directory structure was verified using:

```bash
ansible all -m shell -a "ls -la /team-data; ls -la /projects; ls -ld /shared-resources /archive /admin-area"
```

User verification:

```bash
ansible all -m shell -a "getent passwd | grep -E 'devuser|devopsuser|adminuser'"
```

Group verification:

```bash
ansible all -m shell -a "getent group | grep -E 'dev-team|devops-team|admin-group'"
```

**Screenshot 28 - Final Verification**
<img width="1440" height="900" alt="Screenshot 2026-08-19 at 2 19 24 PM" src="https://github.com/user-attachments/assets/36444afa-77bc-40d8-bf4b-d528f9647818" />



---

# 15. Final Permission Matrix

| Resource           | Owner/Team      | Other Teams | Admin      |
| ------------------ | --------------- | ----------- | ---------- |
| Personal Workspace | Full            | Read        | Full       |
| Team Directory     | Full            | Read        | Full       |
| WebApp             | Project Team RW | Read        | Full       |
| API                | Project Team RW | Read        | Full       |
| Mobile             | Project Team RW | Read        | Full       |
| Shared Resources   | Read/Write      | Read/Write  | Read/Write |
| Archive            | Read Only       | Read Only   | Full       |
| Admin Area         | No Access       | No Access   | Full       |

---

# 16. Directory Structure

The final directory structure is:

```text
/
├── home/
│   ├── devuser1/
│   │   └── workspace/
│   ├── devuser2/
│   │   └── workspace/
│   ├── devuser3/
│   │   └── workspace/
│   ├── devopsuser1/
│   │   └── workspace/
│   ├── devopsuser2/
│   │   └── workspace/
│   ├── devopsuser3/
│   │   └── workspace/
│   ├── adminuser1/
│   │   └── workspace/
│   ├── adminuser2/
│   │   └── workspace/
│   └── adminuser3/
│       └── workspace/
│
├── team-data/
│   ├── dev-team/
│   ├── devops-team/
│   └── admin-group/
│
├── projects/
│   ├── WebApp/
│   ├── API/
│   └── Mobile/
│
├── shared-resources/
│
├── archive/
│
└── admin-area/
```

---

# 17. Assignment Summary

In this assignment, an Ansible-based User and Project Management System was implemented.

The following requirements were completed:

* Created `dev-team`
* Created `devops-team`
* Created `admin-group`
* Created 9 users
* Assigned custom UIDs starting from 2000
* Configured login shells
* Implemented password expiry
* Configured sudo access
* Created personal workspaces
* Created team collaboration directories
* Created WebApp, API and Mobile project directories
* Configured ACL-based permissions
* Created shared resources
* Created read-only archive
* Created admin-only area
* Verified users, groups, directories and permissions

## Conclusion

The UserManager Project Management System provides centralized user management, team-based access control, project-level permissions and secure administrative access using **Ansible Ad-Hoc commands**.

**Total Screenshots: 30**

