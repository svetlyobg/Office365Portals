# Office365Portals

![License](https://img.shields.io/github/license/svetlyobg/Office365Portals)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/Office365Portals)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/Office365Portals)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/Office365Portals)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/Office365Portals)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/Office365Portals)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Бърз справочник с директни линкове към често използвани портали за вход, сигурност, съответствие и администриране в Microsoft 365 / Office 365.

### Изисквания

- Активен Microsoft или Microsoft 365 акаунт.
- Съответната администраторска роля (напр. Global Reader, Security Admin, Exchange Admin, Compliance Admin) за администраторските портали.

### Портали

#### Вход и потребителски портали

| Портал | Линк |
| --- | --- |
| Office.com | https://www.office.com/ |
| Office 365 Portal | https://portal.office.com/ |
| Личен Microsoft акаунт | https://login.live.com/ |
| Моите групи (My Account) | https://myaccount.microsoft.com/groups |
| Свързани приложения (My Applications) | https://myapplications.microsoft.com/ |
| Настройка на MFA / Security Info (My Sign-Ins) | https://mysignins.microsoft.com/security-info (https://aka.ms/mfasetup) |

#### Сигурност и Microsoft 365 Defender

| Портал | Линк |
| --- | --- |
| Microsoft 365 Defender | https://security.microsoft.com/ |
| Microsoft Defender for Cloud Apps | https://portal.cloudappsecurity.com/ |
| Quarantine (Defender) | https://security.microsoft.com/quarantine |
| Quarantine (Legacy) | https://admin.protection.outlook.com/quarantine |
| Anti-Spam Policies (вкл. Outbound Automatic Forwarding) | https://security.microsoft.com/antispam |
| Anti-Phishing Policies | https://security.microsoft.com/antiphishing |
| Spam Content Filter (Legacy EAC) | https://outlook.office365.com/ecp/Antispam/SpamContentFilter.slab |
| Tenant Allow/Block Lists | https://security.microsoft.com/tenantAllowBlockList |
| Tenant Allow/Block Lists (Spoof) | https://security.microsoft.com/tenantAllowBlockList?viewid=SpoofItem |
| Advanced Delivery – Phishing Simulation | https://security.microsoft.com/advanceddelivery?viewid=PhishingSimulation |
| Alerts | https://security.microsoft.com/viewalertsv2 |
| Submissions | https://security.microsoft.com/reportsubmission?viewid=user |
| Threat Explorer | https://security.microsoft.com/threatexplorer |
| Advanced Hunting | https://security.microsoft.com/v2/advanced-hunting |
| Real-Time Reports (Malware & Phishing) | https://security.microsoft.com/realtimereportsv3?viewid=TiLitePhish |
| Risky Users (Entra ID Protection) | https://portal.azure.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/RiskyUsers/ViaAlert/true |
| Entra ID Protection – User Risk Policy | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/UserPolicy |
| Entra ID Protection – Sign-In Risk Policy | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/SignInPolicy |
| Entra ID Protection – MFA Registration Policy | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/MfaPolicy |
| Conditional Access – Policies (вкл. Microsoft-managed) | https://entra.microsoft.com/#view/Microsoft_AAD_ConditionalAccess/ConditionalAccessBlade/~/Policies |
| Conditional Access – Policies (Azure Portal) | https://portal.azure.com/#view/Microsoft_AAD_ConditionalAccess/ConditionalAccessBlade/~/Policies |
| Security Defaults (Azure Portal – Properties; вкл. изключване на MFA) | https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview |
| Per-User MFA (Legacy Azure AD) | https://account.activedirectory.windowsazure.com/UserManagement/MultifactorVerification.aspx |
| Authentication Methods – Policies | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/AuthenticationMethodsMenuBlade/~/AdminAuthMethods |
| Defender Endpoint Custom Indicators (Whitelisting) | https://security.microsoft.com/securitysettings/endpoints/custom_ti_indicators |

> **Забележка:** Ако MFA е наложено от Conditional Access политика, изключването на Security Defaults или Per-User MFA не я премахва. Намерете политиката, чиято Grant контрола изисква multifactor authentication, след което изключете конкретния акаунт от нея или, ако никой вече не се нуждае от политиката, я задайте на Off.

#### Съответствие и архивиране

| Портал | Линк |
| --- | --- |
| Microsoft Purview Compliance Portal | https://compliance.microsoft.com/ |
| Audit Log Search | https://compliance.microsoft.com/auditlogsearch |
| Content Search | https://compliance.microsoft.com/contentsearchv2 |
| Data Lifecycle Management (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement |
| MRM Retention Policies (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement/exchange/retentionpolicies |
| MRM Retention Tags (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement/exchange/retentiontags |
| Retention Policy Tags (Online Archive, Legacy) | https://compliance.microsoft.com/exchangeinformationgovernance?viewid=exoRetentionPolicyTag |
| Journal Rules (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement/exchange/journalrules |

#### Потребители и устройства

| Портал | Линк |
| --- | --- |
| Microsoft Entra Admin Center | https://entra.microsoft.com/ |
| Microsoft Intune Admin Center | https://intune.microsoft.com/#home |
| Device Management (Mobile App & Data Leak Protection) | https://devicemanagement.microsoft.com/ |
| Devices & BitLocker (Azure Portal) | https://portal.azure.com/#view/Microsoft_AAD_Devices/DevicesMenuBlade/~/Overview/menuId~/null |
| Per-User MFA (Legacy Azure AD) | https://account.activedirectory.windowsazure.com/UserManagement/MultifactorVerification.aspx |
| GoDaddy Microsoft 365 – Включване/изключване на MFA (Ръководство) | https://www.godaddy.com/help/enable-or-disable-multi-factor-authentication-32039 |

#### Exchange, SharePoint и OneDrive

| Портал | Линк |
| --- | --- |
| Exchange Admin Center (Mailboxes) | https://admin.exchange.microsoft.com/#/mailboxes |
| Exchange Transport Rules | https://admin.exchange.microsoft.com/#/transportrules |
| Exchange Remote Domains (Automatic Forwarding) | https://admin.exchange.microsoft.com/#/remotedomains |
| Exchange Contacts (преглед и редакция на външни потребители извън тенанта) | https://admin.cloud.microsoft/exchange?#/contacts |
| SharePoint Admin Center | https://admin.microsoft.com/sharepoint |
| OneDrive Recycle Bin | `https://<tenant>.sharepoint.com/recycle` |
| OneDrive Second-Stage Recycle Bin | `https://<tenant>.sharepoint.com/secondstagerecyclebin` |

#### Администриране и отчети

| Портал | Линк |
| --- | --- |
| Microsoft 365 Admin Center | https://admin.microsoft.com/ |
| Teams Admin Center | https://admin.teams.microsoft.com/ |
| Power Platform Admin Center | https://admin.powerplatform.microsoft.com/ |
| Microsoft 365 Apps Admin Center | https://config.office.com/ |
| Viva Engage Admin Center | https://engage.cloud.microsoft/ |
| Active Users (Microsoft 365 Admin Center) | https://admin.microsoft.com/Adminportal/Home#/users |
| Teams & Groups (вкл. Distribution Lists и Mail-Enabled Security Groups) | https://admin.cloud.microsoft/#/groups/_/DistributionList |
| Mailbox Usage Report | https://admin.microsoft.com/#/reportsUsage/MailboxUsage |
| Service Health Status | https://status.cloud.microsoft/ |
| Tenant ID Overview (Azure Portal) | https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview |
| Tenant ID Lookup | https://gettenantpartitionweb.azurewebsites.net/ |

### Бележки

- Някои по-стари URL адреси (напр. `compliance.microsoft.com`, `admin.protection.outlook.com` и `outlook.office365.com/ecp`) може да пренасочват към по-новите портали на Microsoft Purview / Defender или да бъдат заменени от Microsoft.
- При добавяне на нови линкове премахвайте специфични за даден тенант или акаунт параметри от URL адреса (като `auth_upn=` и `tid=`).
- За линкове със заместител `<tenant>` заменете `<tenant>` с името на вашия тенант.

### Лиценз

Този проект е лицензиран под [MIT License](LICENSE).

---

## English

A quick reference of direct links to commonly used Microsoft 365 / Office 365 sign-in, security, compliance, and administration portals.

### Requirements

- An active Microsoft or Microsoft 365 account.
- Appropriate administrator permissions (e.g., Global Reader, Security Admin, Exchange Admin, Compliance Admin) for admin portals.

### Portals

#### Sign-In & User Portals

| Portal | Link |
| --- | --- |
| Office.com | https://www.office.com/ |
| Office 365 Portal | https://portal.office.com/ |
| Personal Microsoft Account Login | https://login.live.com/ |
| My Account Groups | https://myaccount.microsoft.com/groups |
| Connected Apps (My Applications) | https://myapplications.microsoft.com/ |
| MFA Setup / Security Info (My Sign-Ins) | https://mysignins.microsoft.com/security-info (https://aka.ms/mfasetup) |

#### Security & Microsoft 365 Defender

| Portal | Link |
| --- | --- |
| Microsoft 365 Defender | https://security.microsoft.com/ |
| Microsoft Defender for Cloud Apps | https://portal.cloudappsecurity.com/ |
| Quarantine (Defender) | https://security.microsoft.com/quarantine |
| Quarantine (Legacy) | https://admin.protection.outlook.com/quarantine |
| Anti-Spam Policies (incl. Outbound Automatic Forwarding) | https://security.microsoft.com/antispam |
| Anti-Phishing Policies | https://security.microsoft.com/antiphishing |
| Spam Content Filter (Legacy EAC) | https://outlook.office365.com/ecp/Antispam/SpamContentFilter.slab |
| Tenant Allow/Block Lists | https://security.microsoft.com/tenantAllowBlockList |
| Tenant Allow/Block Lists (Spoof) | https://security.microsoft.com/tenantAllowBlockList?viewid=SpoofItem |
| Advanced Delivery – Phishing Simulation | https://security.microsoft.com/advanceddelivery?viewid=PhishingSimulation |
| Alerts | https://security.microsoft.com/viewalertsv2 |
| Submissions | https://security.microsoft.com/reportsubmission?viewid=user |
| Threat Explorer | https://security.microsoft.com/threatexplorer |
| Advanced Hunting | https://security.microsoft.com/v2/advanced-hunting |
| Real-Time Reports (Malware & Phishing) | https://security.microsoft.com/realtimereportsv3?viewid=TiLitePhish |
| Risky Users (Entra ID Protection) | https://portal.azure.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/RiskyUsers/ViaAlert/true |
| Entra ID Protection – User Risk Policy | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/UserPolicy |
| Entra ID Protection – Sign-In Risk Policy | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/SignInPolicy |
| Entra ID Protection – MFA Registration Policy | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/IdentityProtectionMenuBlade/~/MfaPolicy |
| Conditional Access – Policies (incl. Microsoft-managed) | https://entra.microsoft.com/#view/Microsoft_AAD_ConditionalAccess/ConditionalAccessBlade/~/Policies |
| Conditional Access – Policies (Azure Portal) | https://portal.azure.com/#view/Microsoft_AAD_ConditionalAccess/ConditionalAccessBlade/~/Policies |
| Security Defaults (Azure Portal – Properties; incl. disabling MFA) | https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview |
| Per-User MFA (Legacy Azure AD) | https://account.activedirectory.windowsazure.com/UserManagement/MultifactorVerification.aspx |
| Authentication Methods – Policies | https://entra.microsoft.com/#view/Microsoft_AAD_IAM/AuthenticationMethodsMenuBlade/~/AdminAuthMethods |
| Defender Endpoint Custom Indicators (Whitelisting) | https://security.microsoft.com/securitysettings/endpoints/custom_ti_indicators |

> **Note:** If MFA is enforced by a Conditional Access policy, turning off Security Defaults or Per-User MFA does not remove it. Find the policy whose Grant control requires multifactor authentication, then exclude the specific account or, if nobody needs the policy any more, set it to Off.

#### Compliance & Governance

| Portal | Link |
| --- | --- |
| Microsoft Purview Compliance Portal | https://compliance.microsoft.com/ |
| Audit Log Search | https://compliance.microsoft.com/auditlogsearch |
| Content Search | https://compliance.microsoft.com/contentsearchv2 |
| Data Lifecycle Management (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement |
| MRM Retention Policies (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement/exchange/retentionpolicies |
| MRM Retention Tags (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement/exchange/retentiontags |
| Retention Policy Tags (Online Archive, Legacy) | https://compliance.microsoft.com/exchangeinformationgovernance?viewid=exoRetentionPolicyTag |
| Journal Rules (Microsoft Purview) | https://purview.microsoft.com/datalifecyclemanagement/exchange/journalrules |

#### User & Device Management

| Portal | Link |
| --- | --- |
| Microsoft Entra Admin Center | https://entra.microsoft.com/ |
| Microsoft Intune Admin Center | https://intune.microsoft.com/#home |
| Device Management (Mobile App & Data Leak Protection) | https://devicemanagement.microsoft.com/ |
| Devices & BitLocker (Azure Portal) | https://portal.azure.com/#view/Microsoft_AAD_Devices/DevicesMenuBlade/~/Overview/menuId~/null |
| Per-User MFA (Legacy Azure AD) | https://account.activedirectory.windowsazure.com/UserManagement/MultifactorVerification.aspx |
| GoDaddy Microsoft 365 – Enable/Disable MFA (Help) | https://www.godaddy.com/help/enable-or-disable-multi-factor-authentication-32039 |

#### Exchange, SharePoint & OneDrive

| Portal | Link |
| --- | --- |
| Exchange Admin Center (Mailboxes) | https://admin.exchange.microsoft.com/#/mailboxes |
| Exchange Transport Rules | https://admin.exchange.microsoft.com/#/transportrules |
| Exchange Remote Domains (Automatic Forwarding) | https://admin.exchange.microsoft.com/#/remotedomains |
| Exchange Contacts (view and edit external users outside the tenant) | https://admin.cloud.microsoft/exchange?#/contacts |
| SharePoint Admin Center | https://admin.microsoft.com/sharepoint |
| OneDrive Recycle Bin | `https://<tenant>.sharepoint.com/recycle` |
| OneDrive Second-Stage Recycle Bin | `https://<tenant>.sharepoint.com/secondstagerecyclebin` |

#### Administration & Reports

| Portal | Link |
| --- | --- |
| Microsoft 365 Admin Center | https://admin.microsoft.com/ |
| Teams Admin Center | https://admin.teams.microsoft.com/ |
| Power Platform Admin Center | https://admin.powerplatform.microsoft.com/ |
| Microsoft 365 Apps Admin Center | https://config.office.com/ |
| Viva Engage Admin Center | https://engage.cloud.microsoft/ |
| Active Users (Microsoft 365 Admin Center) | https://admin.microsoft.com/Adminportal/Home#/users |
| Teams & Groups (incl. Distribution Lists and Mail-Enabled Security Groups) | https://admin.cloud.microsoft/#/groups/_/DistributionList |
| Mailbox Usage Report | https://admin.microsoft.com/#/reportsUsage/MailboxUsage |
| Service Health Status | https://status.cloud.microsoft/ |
| Tenant ID Overview (Azure Portal) | https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview |
| Tenant ID Lookup | https://gettenantpartitionweb.azurewebsites.net/ |

### Notes

- Some legacy URLs (such as `compliance.microsoft.com`, `admin.protection.outlook.com`, and `outlook.office365.com/ecp`) may redirect to newer Microsoft Purview / Defender portals or be deprecated by Microsoft.
- When adding new links, strip any tenant- or user-specific query parameters (such as `auth_upn=` and `tid=`) before committing.
- For links containing `<tenant>`, replace `<tenant>` with your tenant name.

### License

This project is licensed under the [MIT License](LICENSE).
