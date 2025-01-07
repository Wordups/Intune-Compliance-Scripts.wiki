# ComplianceReport.ps1

## Overview
The **ComplianceReport.ps1** script retrieves compliance data for all devices enrolled in Microsoft Intune. It generates a detailed CSV report of device compliance status, providing insights for audits and operational reviews.

---

## Features
- Retrieves device compliance data, including:
  - **Device Name**
  - **User Principal Name**
  - **Operating System**
  - **Compliance State**
- Exports the data to a CSV file for easy analysis and reporting.

---

## Prerequisites
- **Microsoft Graph PowerShell Module**:
  - Install it using the following command:
    ```powershell
    Install-Module -Name Microsoft.Graph -Scope CurrentUser
    ```
- **Permissions**:
  - The account running the script must have `Device Management Read` permissions in Microsoft Intune.
- **Authentication**:
  - Connect to Microsoft Graph using:
    ```powershell
    Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All"
    ```

---

## Script Usage
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Wordups/Intune-Compliance-Scripts.git
   cd Intune-Compliance-Scripts


2.  Run the Script
./ComplianceReport.ps1 -ExportPath "C:\Reports\ComplianceReport.csv"

3. Parameters:

-ExportPath: Specifies the path where the CSV file will be saved.

Example Output
The script generates a CSV file with the following columns:
DeviceName, UserPrincipalName, OS, ComplianceState
Desktop-12345, user@domain.com, Windows 10, Compliant
iPhone12, user2@domain.com, iOS, NonCompliant


How It Works
Connects to Microsoft Intune using the Microsoft Graph PowerShell module.
Retrieves all devices and their compliance states.
Exports the data to a specified CSV file.
Next Steps
Automate report generation by scheduling this script via Windows Task Scheduler.
Expand the script to include additional fields such as:
Last Check-In Time
Device Health
Compliance Policy Violations
Integrate with Power BI for advanced visualization.


Scriptfile 


---

### **Key Actions After Adding the Page**
1. **Save the Page**:
   - Click the **Save Page** button.
   
2. **Verify the Links**:
   - Ensure the `ComplianceReport.ps1` script file link works or is updated to your repository path.

3. **Update Home Page**:
   - On the Wiki **Home Page**, add a link to the ComplianceReport page:
     ```markdown
     - [ComplianceReport.ps1](./ComplianceReport)
     ```

---
- [ComplianceReport.ps1](./ComplianceReport)

