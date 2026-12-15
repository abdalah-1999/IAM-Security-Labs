Cloud Identity, SSO & MFA Enforcement – Okta IAM


1. Problem :

Organizations that rely solely on username and password authentication are vulnerable to credential-based attacks such as phishing, password reuse, and brute-force attempts. Without enforced Multi-Factor Authentication (MFA), centralized Single Sign-On (SSO), and structured access controls, unauthorized access can occur and former users may retain active permissions.

2. Objective :

The objective of this implementation was to strengthen identity security by enforcing MFA through sign-on policies, configuring SAML 2.0 Single Sign-On (SSO), assigning least-privilege roles in Okta, and validating user authentication and lifecycle changes through system logs.

3. Solution Overview :

Okta sign-on policies were configured to require MFA for users during authentication. Department-based groups (Sales, IT, HR) were assigned to enforce Role-Based Access Control (RBAC), a SAML 2.0 application was integrated for centralized SSO, and all authentication behavior was validated through Okta System Logs.

4. Implementation Summary : 

* Configured Okta sign-on policies to enforce Multi-Factor Authentication (MFA)
* Created user accounts and assigned department RBAC groups to enforce least privilege
* Integrated and tested a SAML 2.0 Single Sign-On (SSO) application
* Executed Joiner-Mover-Leaver (JML) provisioning, role updates, and account offboarding
* Validated authentication enforcement and policy events using Okta System Logs

5. Validation & Evidence : 

* Verified successful SAML 2.0 assertion responses and user attribute mapping during live SSO login tests
* Confirmed MFA prompts triggered on sign-in and verified audit events in Okta System Logs



<img width="1343" height="802" alt="image" src="https://github.com/user-attachments/assets/69cc1f7f-02fd-4043-bfe9-44ed5000cab4" />


