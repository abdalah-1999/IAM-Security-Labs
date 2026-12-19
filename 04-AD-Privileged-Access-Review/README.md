Privileged Access Review & Privilege Creep Remediation (Active Directory & PowerShell)


1. Business Problem

During a periodic access review in corp.local, a non-IT employee (sarah sales) was found holding standing Domain Admins privileges after a role change—violating the Principle of Least Privilege and creating a critical privilege-escalation risk.

2. Objective

Audit high-privilege Active Directory security groups, export compliance audit evidence (CSV) prior to remediation, revoke excessive privileges, and verify clean group membership.

3. PowerShell Audit & Remediation Commands

powershell
# 1. Audit current Domain Admins membership (detect privilege creep)
Get-ADGroupMember -Identity "Domain Admins" | Format-Table Name, SamAccountName

# 2. Export pre-remediation compliance audit artifact to CSV
Get-ADGroupMember -Identity "Domain Admins" | Select-Object Name, SamAccountName | Export-Csv C:\Privileged_Audit.csv -NoTypeInformation

# 3. Revoke unauthorized Domain Admins membership (Least Privilege remediation)
Remove-ADGroupMember -Identity "Domain Admins" -Members "sarah sales" -Confirm:$false

# 4. Verify post-remediation group state
Get-ADGroupMember -Identity "Domain Admins" | Format-Table Name, SamAccountName
Use code with caution.

4. Validation & Evidence


<img width="1725" height="973" alt="image" src="https://github.com/user-attachments/assets/46c4d213-b36c-4769-975d-fba051beb3c0" />


5. 
