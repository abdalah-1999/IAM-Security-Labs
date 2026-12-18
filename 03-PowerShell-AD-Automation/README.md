Automated Active Directory User Audit & Offboarding (PowerShell)


1. Overview

This lab demonstrates how to automate core Identity and Access Management (IAM) compliance auditing and Joiner-Mover-Leaver (JML) offboarding tasks in a Windows Server 2022 Active Directory domain (corp.local) using PowerShell.

2. PowerShell Commands Executed

powershell
# 1. Enumerate all Active Directory users and account status
Get-ADUser -Filter * | Format-Table Name, SamAccountName, Enabled

# 2. Export user access compliance report to CSV
Get-ADUser -Filter * | Select-Object Name, SamAccountName, Enabled | Export-Csv C:\AD_Audit.csv -NoTypeInformation

# 3. Execute automated Leaver offboarding (disable departing account)
Disable-ADAccount -Identity "sarah sales"
Use code with caution.

3. Validation & Evidence

4. <img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/036969e2-6f98-4aff-a334-04681c802d84" />
