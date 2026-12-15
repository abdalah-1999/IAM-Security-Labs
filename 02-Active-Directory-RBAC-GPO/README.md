Enterprise Active Directory, RBAC & Group Policy – Windows Server 2022


1. Problem :

Organizations managing on-premises networks without structured directory policies face security risks from weak passwords, unorganized user permissions, and orphaned accounts left active after employees leave the company.

2. Objective :

The objective of this implementation was to build a structured Windows Server 2022 Active Directory domain (corp.local) using Organizational Units (OUs), Role-Based Access Control (RBAC) security groups, and hardened Group Policy Objects (GPOs) to enforce least privilege and secure user offboarding.

3. Solution Overview :

An Active Directory domain (corp.local) was deployed on Windows Server 2022 with dedicated OUs (Sales, IT, HR, Disabled Users) and RBAC security groups. Group Policy Objects were configured to enforce strict password length and account lockout thresholds, and Joiner-Mover-Leaver workflows were validated through account lifecycle testing.

4. Implementation Summary :

* Deployed Windows Server 2022 Active Directory Domain Services (corp.local) and structured department OUs
* Created Role-Based Access Control (RBAC) security groups to assign permissions based on job role
* Configured Group Policy Objects (GPOs) requiring 12-character passwords and 5-attempt account lockouts
* Executed Joiner-Mover-Leaver (JML) onboarding, role changes, and offboarding into the Disabled Users OU

5. Validation & Evidence :

* Verified active Group Policy enforcement (gpupdate /force) for password complexity and lockout rules
* Confirmed offboarded accounts were disabled, removed from active groups, and blocked from domain sign-in

* <img width="1036" height="822" alt="image" src="https://github.com/user-attachments/assets/b4c157db-8a90-4532-b1e9-95572700b726" />

