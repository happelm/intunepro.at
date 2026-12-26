# Intune and Entra ID tools

PowerShell scripts and browser builders for Microsoft Intune and Entra ID by Michael Happel, [intunepro.at](https://intunepro.at/).

All scripts are read-only: they change nothing in the tenant or on the device. Parameters, permissions and limits are in the help of each script (`Get-Help .\<script>.ps1 -Full`).

| Tool | Question it answers | Tested |
|---|---|---|
| [Get-IntunePolicyAssignmentsByGroup.ps1](intune/Get-IntunePolicyAssignmentsByGroup.ps1) | What applies to this group, device or user? | 2026-11 |
| [Find-UnassignedIntuneObjects.ps1](intune/Find-UnassignedIntuneObjects.ps1) | Which Intune objects reach nobody? | 2026-10 |
| [Export-IntunePolicyDocumentation.ps1](intune/Export-IntunePolicyDocumentation.ps1) | What is configured in the settings catalog policies? | 2026-11 |
| [Compare-IntuneEntraDevices.ps1](intune/Compare-IntuneEntraDevices.ps1) | Do the Intune and Entra ID device lists match? | 2026-11 |
| [Invoke-IntuneTriage.ps1](diagnostics/Invoke-IntuneTriage.ps1) | What is wrong on this Windows device? Needs the other two scripts in the same folder. | 2026-12 |
| [Get-Win32AppState.ps1](diagnostics/Get-Win32AppState.ps1) | Why does the Win32 app not install? | 2026-12 |
| [Get-MdmDiagnosticEvent.ps1](diagnostics/Get-MdmDiagnosticEvent.ps1) | Which CSP settings fail on this device? | 2026-12 |
| [Export-EntraConditionalAccess.ps1](entra/Export-EntraConditionalAccess.ps1) | Who is excluded from Conditional Access, and what changed? | 2026-12 |
| [Get-EntraAppCredentialReport.ps1](entra/Get-EntraAppCredentialReport.ps1) | Which app secrets and certificates expire soon? | 2026-12 |
| [Custom compliance builder](https://happelm.github.io/intunepro.at/builders/compliance-builder.html) | Builds the discovery script and JSON rules for custom compliance. Test them with [Test-CustomCompliance.ps1](intune/Test-CustomCompliance.ps1). | 2026-11 |
| [Remediation builder](https://happelm.github.io/intunepro.at/builders/remediation-builder.html) | Builds the detection and remediation scripts for Intune Remediations. | 2026-11 |

The builders run in the browser. They sign in nowhere and send nothing.

## Use

- The Graph scripts need the module `Microsoft.Graph.Authentication` 2.x and Windows PowerShell 5.1 or PowerShell 7. Some use Graph beta, which can change without notice.
- The device scripts need Windows PowerShell 5.1, run as administrator.
- Read a script before you run it, and try it in a test environment first.

[MIT License](LICENSE), no warranty.
