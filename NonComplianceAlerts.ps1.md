# NonComplianceAlerts.ps1

## Overview
This script retrieves non-compliant devices from Microsoft Intune, exports their details to a CSV file, and sends email alerts to administrators.

## Features
- Fetches non-compliant devices with details (Device Name, User, OS, Compliance State).
- Exports results to a CSV file.
- Sends email alerts with the CSV attached.

## Prerequisites
- Install the Microsoft Graph PowerShell module:
  ```powershell
  Install-Module -Name Microsoft.Graph -Scope CurrentUser

Usage
1.git clone https://github.com/Wordups/Intune-Compliance-Scripts.git
cd Intune-Compliance-Scripts

2. Run the script 
./NonComplianceAlerts.ps1

3. Example Output:
A CSV file named NonCompliantDevices.csv.
Email notification sent to the administrator.
Example CSV Output

DeviceName, UserPrincipalName, OS, ComplianceState
Desktop-12345, user@domain.com, Windows 10, NonCompliant
iPhone12, user2@domain.com, iOS, NonCompliant


Next Steps
Enhance the script to include additional compliance checks.
Automate real-time alerts using Microsoft Power Automate.


