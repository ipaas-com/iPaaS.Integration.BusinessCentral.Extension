# iPaaS.com extension for Microsoft Dynamics 365 Business Central

This repository distributes the iPaaS.com extension for Microsoft Dynamics 365 Business Central. The files are attached to each release; there is no source code here.

**[Download the latest release](https://github.com/ipaas-com/iPaaS.Integration.BusinessCentral.Extension/releases/latest)**

## What it is

From Business Central version 30, Microsoft's own pages can no longer be published as OData web services. The iPaaS.com integration for Business Central reads and writes records through 15 of those pages. This extension adds 15 pages (IDs 50000 to 50014) that carry the same fields. You publish them as web services and point the integration at them with its endpoint settings.

## Requirements

- Business Central version 29 or later, United States version.
- Version 1.0.9 or later of the iPaaS.com integration for Microsoft Dynamics 365 Business Central.

## Files in a release

| File | What it is |
| --- | --- |
| `iPaaS.com-Business-Central-Extension.zip` | The extension. Extract the `.app` file from it and install that file in the Business Central admin center. |
| `iPaaS.com-Page-Customization-Starter-Project.zip` | A starter project for a Business Central developer who needs to add your own fields to the extension's pages. Most environments do not need it. |

## Instructions

Follow the [Microsoft Dynamics 365 Business Central Version 1.0.9 Upgrade Guide](https://support.ipaas.com/en/articles/19175355-microsoft-dynamics-365-business-central-version-1-0-9-upgrade-guide).

## Support

Contact your Managed Integration Service Provider (MiSP), or iPaaS.com Support at support@ipaas.com. Issues are not monitored in this repository.
