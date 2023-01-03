# Group Policy

## What is Group Policy (GPO) and What Role Does It Play in Data Security
A feature of Windows that facilitates advanced settings that net admins use to control working environments and accounts in AD. They're cool for cyber security.

## What is a GPO

A group of settings created in Microsoft Management Console (MMC) Group Policy Editor.

AD applies GPOs in the order of: local, site, domain and OU.

### Examples of GPOs

A GPO can:
- Determine home page user sees when they launch the browser.
- Make printers available for specific users.
- Restrict internet connection options, programs and screen time on computers.

## How are GPOs Proccessed

Order settings are applied matters in the way GPOs are processed. The orders is known as LSDOU, local, site, domain, and organizational unit (ou). Conflicting policies resolve as the last applied policy.

## Should You Use Group Policy?

It helps ensure that data and core IT infrastructure is setup securely. Good for implementing a policy of least privilege. Can disable outdated protocols.

## Benefits of Group Policy for Data Security
- Password Policy
- Systems Management
- Health Checking, deploying software updates and system patches

## Limitations of Group Policy
GPO sucks apparently, so learn powershell. GPO updates occur randomly every 1.5-2 hours, whenever the computer gets rebooted, but they can be set to occur every 0-45 days.