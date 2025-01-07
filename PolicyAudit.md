# PolicyAudit.ps1

## Overview
The **PolicyAudit.ps1** script audits devices against specific compliance policies in Microsoft Intune. This helps ensure all devices meet organizational security standards.

---

## Features
- Retrieves compliance states for devices based on specific policies.
- Identifies non-compliant devices and displays detailed policy violations.
- Provides actionable insights for administrators to enforce compliance.

---

## Prerequisites
- **Microsoft Graph PowerShell Module**:
  - Install it using the following command:
    ```powershell
    Install-Module -Name Microsoft.Graph -Scope CurrentUser
    ```
- **Permissions**:
  - Requires `Device Management Read` permissions in Intune.
- **Authentication**:
  - Connect to Microsoft Graph with the necessary scopes:
    ```powershell
    Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All"
    ```

---

## Script Usage
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Wordups/Intune-Compliance-Scripts.git
   cd Intune-Compliance-Scripts

2. Run the Script: 
./PolicyAudit.ps1 -PolicyName "Device Encryption"

3.Parameters:

-PolicyName: The name of the compliance policy to audit.


Example Output
The script generates a report of devices and their compliance states for the specified policy:
DeviceName, UserPrincipalName, ComplianceState, PolicyName
Laptop-001, user@domain.com, Compliant, Device Encryption
iPhone12, user2@domain.com, NonCompliant, Device Encryption


How It Works
Connects to Microsoft Intune using the Microsoft Graph PowerShell module.
Retrieves device data filtered by the specified compliance policy.
Outputs the results to the console or an optional file for further analysis.
Next Steps
Expand the script to audit multiple policies in a single run.
Integrate the script with Splunk or Power BI for compliance monitoring.
Automate reporting using Windows Task Scheduler.
