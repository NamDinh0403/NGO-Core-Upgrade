# NGO Core 9.5.0 Release Notes

- **Version:** 9.5.0
- **Status:** RELEASED
- **Release Date:** Not specified
- **Source Refs:** [OneNote export](docs/onenote-core-release-notes.html), [Candidate record](ingest/knowledge/candidates/releases/9.5.0.json)
- **Quick Summary:** Mandatory Actions **1** | Conditional Actions **1** | New Features **1** | Bug Fixes **1**

## Section A - Upgrade & Deployment Guide (Actionable)

### Table 1: Mandatory Actions (Default - Run for ALL Clients)

| Tool / Action | Timing (Before Deploy / During Upgrade / After Deploy) | Owner (Client Dev / Deployer) | Instructions & Notes | Card / PR |
| --- | --- | --- | --- | --- |
| Check in client code scripts and remove resource string keys with '_in_email' suffix | Before Deploy | Deployer | [Resource String/ Email] Failed to get resource string value for email title when title has configured [[TabDefinitionName]] on Current sprint - Core \| Trello<br>[Before Deployment] Check in client code scripts and remove resource string keys with '_in_email' suffix | [Card](https://trello.com/c/xBxUjtSz/4394-resource-string-email-failed-to-get-resource-string-value-for-email-title-when-title-has-configured-tabdefinitionname) |

### Table 2: Conditional Actions (Client-Specific - Run ONLY if Condition Matches)

> Rows marked **Needs Review** are intentionally retained, but must not be treated as mandatory or skippable until an owner confirms applicability.

| Applicability Condition (When to Run) | Tool / Action | Timing | Owner | Instructions & Notes | Card / PR |
| --- | --- | --- | --- | --- | --- |
| check if release pipeline / deployment appsettings.json having Core | Update setting on library Document on rootsite | During Upgrade | Deployer | [S] Update setting on library Document on rootsite<br>[For deployment person] check if release pipeline / deployment appsettings.json having Core: Deployment:DeploySPFieldsAndCTypesEnabled false -> if so please add Core: Deployment:DeploySPFieldsAndCTypesEnabled true to the release pipeline, and turn the setting back when the deployment done. | [Card](https://trello.com/c/sUcxhgAI/5692-s-update-setting-on-library-document-on-rootsite) |

## Section B - Release Tracking & Lookup (Features & Bug Fixes)

### Table 3: New Features & Enhancements

| Module / Scope | Feature / Change | Technical Summary (from Git Diff) | Client Impact | Card / PR |
| --- | --- | --- | --- | --- |
| Backend | [S] Update setting on library Document on rootsite | Matched key changes: M `ngo-api-core/NGO/NGO.Core.Infrastructure/SharePoint/Fields.cs`, M `ngo-api-core/NGO/NGO.Deployment/appsettings.json`, M `ngo-api-core/NGO/NGO/appsettings.json` | check if release pipeline / deployment appsettings.json having Core Update setting on library Document on rootsite | [Card](https://trello.com/c/sUcxhgAI/5692-s-update-setting-on-library-document-on-rootsite) |

### Table 4: Bug Fixes

| Module / Scope | Bug Description | Root Cause / Key Files Changed (from Git Diff) | Extra Client Action? | Card / PR |
| --- | --- | --- | --- | --- |
| Resource String/ Email | [Resource String/ Email] Failed to get resource string value for email title when title has configured [[TabDefinitionName]] on Current sprint - Core \| Trello | No deterministic note-to-file match. Release diff covers 226 files (backend: 119, frontend: 47, shared: 60); representative changes: M `ngo-api-core/NGO/NGO.Core.API/BaseControllers/FinancialTransactionController.cs`, M `ngo-api-core/NGO/NGO.Core.API/Controllers/FinancialTransactionController.cs`, M `ngo-api-core/NGO/NGO.Core.API/packages.lock.json`, M `ngo-api-core/NGO/NGO.Core.Common/Configurations/CoreAppSettings.cs`, M `ngo-api-core/NGO/NGO.Core.Common/Constants/DbConfigurationKeys.cs`, M `ngo-api-core/NGO/NGO.Core.Common/Constants/FieldName.cs`. | Check in client code scripts and remove resource string keys with '_in_email' suffix | [Card](https://trello.com/c/xBxUjtSz/4394-resource-string-email-failed-to-get-resource-string-value-for-email-title-when-title-has-configured-tabdefinitionname) |
