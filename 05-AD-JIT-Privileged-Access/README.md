Just-In-Time (JIT) Temporary Privileged Access (Active Directory & PowerShell)


1. Business Problem

Leaving IT administrators permanently assigned to Domain Admins 24/7 ("standing privilege") exposes the entire Active Directory domain to full compromise if an admin account is phished or hijacked.

2. Objective

Implement a Just-In-Time (JIT) elevation workflow using PowerShell that grants temporary Domain Admins privileges for a bounded maintenance window and automatically revokes access upon expiration.

3. PowerShell JIT Elevation & Auto-Revocation Script

powershell
# Grant temporary Domain Admins elevation for a bounded maintenance window
Add-ADGroupMember -Identity "Domain Admins" -Members "alex admin"
Get-ADGroupMember -Identity "Domain Admins" | Format-Table Name

# Simulate 15-second maintenance window, then automatically revoke privileges
Start-Sleep -Seconds 15
Remove-ADGroupMember -Identity "Domain Admins" -Members "alex admin" -Confirm:$false

# Verify standing privileges are completely removed
Get-ADGroupMember -Identity "Domain Admins" | Format-Table Name
Use code with caution.

4. Validation & Evidence


<img width="1717" height="973" alt="image" src="https://github.com/user-attachments/assets/b2a58276-6eff-41f0-a447-f9ee7c2d486f" />
