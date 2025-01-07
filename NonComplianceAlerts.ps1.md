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
