# Windows Server – Remote Desktop Services (RDS) Deployment & Installation Guide

| Document information | Details |
|---|---|
| Document type | Technical Implementation Guide |
| Service | Remote Desktop Services |
| Platform | Windows Server 2019 / 2022 / 2025 (subject to approval) |
| Environment | Corporate Production |
| Deployment model | Session-based RDS |
| Status | Implementation Draft |
| Owner | IT Infrastructure Team |
| Classification | Internal |

---

## 1. Purpose

This document provides a step-by-step procedure for implementing Microsoft Remote Desktop Services (RDS) within the corporate infrastructure.

The objective is to provide authorised employees with secure remote access to centrally hosted Windows desktops and business applications.

The guide covers:

- RDS infrastructure design.
- Windows Server preparation.
- Active Directory integration.
- RDS role installation.
- RD Connection Broker configuration.
- RD Session Host configuration.
- RD Web Access configuration.
- RD Gateway configuration, where external access is required.
- RDS licensing.
- SSL certificate configuration.
- Session Collection creation.
- RemoteApp publishing.
- User access configuration.
- Testing, troubleshooting and handover.

## 2. Scope

This implementation covers a session-based Remote Desktop Services deployment.

The solution will allow multiple authorised users to connect to centrally hosted Windows Server sessions and access approved business applications.

The following components are included:

| Component | Description |
|---|---|
| Active Directory | User authentication and access management |
| DNS | Internal name resolution |
| RD Connection Broker | Manages user connections and sessions |
| RD Session Host | Hosts user sessions and applications |
| RD Web Access | Provides access to published applications |
| RD Gateway | Provides secure external access, if required |
| RD Licensing | Manages RDS Client Access Licences |
| Session Collections | Groups Session Hosts and published resources |
| RemoteApp | Publishes individual applications to users |

## 3. Proposed infrastructure

### 3.1 Server requirements

The following is a proposed starting design. Final specifications must be confirmed following capacity planning.

| Server | Hostname | Role | Operating system |
|---|---|---|---|
| RDS-CB01 | RDS-CB01 | Connection Broker | Windows Server |
| RDS-WEB01 | RDS-WEB01 | Web Access / Gateway | Windows Server |
| RDS-SH01 | RDS-SH01 | Session Host | Windows Server |
| RDS-LIC01 | RDS-LIC01 | Licensing | Windows Server |

Additional Session Hosts can be introduced when required.

Note: RD Licensing can be combined with another appropriate server role where the design permits. The table represents a logical separation of responsibilities, not a mandatory one-server-per-role requirement.

### 3.2 Infrastructure dependencies

Before deployment, confirm the following:

- Existing Active Directory domain.
- Working internal DNS infrastructure.
- Network connectivity between RDS servers.
- Appropriate firewall rules.
- Windows Server licensing.
- RDS CAL entitlement.
- SSL certificates.
- Backup infrastructure.
- Antivirus and endpoint security exclusions, where vendor-approved.
- Monitoring and alerting.

### 3.3 Network configuration

Complete the following table before building the servers.

| Server | IP address | Subnet | Gateway | DNS |
|---|---|---|---|---|
| RDS-CB01 | TBC | TBC | TBC | TBC |
| RDS-WEB01 | TBC | TBC | TBC | TBC |
| RDS-SH01 | TBC | TBC | TBC | TBC |
| RDS-LIC01 | TBC | TBC | TBC | TBC |

All servers should use the approved corporate network configuration and internal DNS infrastructure.

### 3.4 DNS records

Create or confirm the required DNS records.

Example:

| DNS record | Example |
|---|---|
| RDS-CB01 | rds-cb01.company.local |
| RDS-WEB01 | rds-web01.company.local |
| RDS-SH01 | rds-sh01.company.local |
| RDS-LIC01 | rds-lic01.company.local |
| User access URL | remote.company.com |

The external access URL must resolve to the approved external access endpoint, where applicable.

---

## 4. Pre-installation checklist

Complete these checks before installing RDS.

| No. | Task | Status |
|---|---|---|
| 1 | Confirm Windows Server version and edition | ☐ |
| 2 | Provision required virtual machines | ☐ |
| 3 | Allocate CPU, RAM and storage | ☐ |
| 4 | Configure static IP addresses | ☐ |
| 5 | Configure DNS | ☐ |
| 6 | Join servers to Active Directory | ☐ |
| 7 | Install outstanding approved Windows updates | ☐ |
| 8 | Confirm domain connectivity | ☐ |
| 9 | Confirm administrator access | ☐ |
| 10 | Confirm RDS CAL entitlement | ☐ |
| 11 | Obtain SSL certificates | ☐ |
| 12 | Confirm firewall requirements | ☐ |
| 13 | Take initial VM backups or snapshots | ☐ |
| 14 | Confirm application installation requirements | ☐ |

### 4.1 Verify domain connectivity

Log in to each server and open PowerShell as Administrator.

Run:

```powershell
ipconfig /all
```

Check that the correct IP address and internal DNS servers are configured.

Test domain resolution:

```powershell
nslookup company.local
```

Check domain controller discovery:

```powershell
nltest /dsgetdc:company.local
```

Check domain membership:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

Expected result:

- The server is joined to the correct domain.
- The domain controller can be located.
- DNS resolution works correctly.

Replace `company.local` with the actual corporate AD domain.

---

## 5. Active Directory configuration

### 5.1 Create an RDS security group

Open Active Directory Users and Computers.

Navigate to the appropriate OU.

Create a new security group:

| Setting | Value |
|---|---|
| Group name | GG-RDS-Users |
| Group scope | Global |
| Group type | Security |
| Description | Users authorised to access Remote Desktop Services |

### 5.2 Add authorised users

1. Open GG-RDS-Users.
2. Select Members.
3. Add the approved users.
4. Confirm membership.
5. Apply the relevant access approval.

Do not grant access to all domain users unless explicitly approved.

### 5.3 Create an RDS administrators group

Create another security group:

`GG-RDS-Administrators`

Add the approved infrastructure administrators.

Administrative permissions should follow the organisation's least-privilege policy.

---

## 6. Install Remote Desktop Services

### 6.1 Add servers to Server Manager

Log in to the designated administration server.

1. Open Server Manager.
2. Select Manage.
3. Select Add Servers.
4. Search for the RDS servers.
5. Select the servers required for deployment.
6. Add them to the Server Manager server pool.

Confirm that all servers are showing as available.

### 6.2 Start the RDS installation wizard

1. Open Server Manager.
2. Select Manage.
3. Select Add Roles and Features.
4. Click Next.
5. Select Remote Desktop Services installation.
6. Click Next.

### 6.3 Select deployment type

Choose:

**Standard Deployment**

This is the recommended starting point for a multi-server deployment.

Quick Start is suitable for a small proof of concept but is not the intended deployment model for the separated production architecture described here.

Click Next.

### 6.4 Select deployment scenario

Choose:

**Session-based desktop deployment**

This enables multiple users to access sessions hosted on Windows Server.

Click Next.

### 6.5 Configure RD Connection Broker

1. Select the designated RDS-CB01 server.
2. Add it to the selected server list.
3. Click Next.

The Connection Broker manages connections and user session reconnections.

### 6.6 Configure RD Web Access

1. Select RDS-WEB01.
2. Add it to the selected server list.
3. Click Next.

This server will provide the web-based access portal.

### 6.7 Configure RD Session Host

1. Select RDS-SH01.
2. Add it to the selected server list.
3. Click Next.

This server will host the user sessions and business applications.

### 6.8 Confirm deployment

Review the selected servers and assigned roles.

Confirm:

- Connection Broker: RDS-CB01.
- Web Access: RDS-WEB01.
- Session Host: RDS-SH01.

Select Deploy.

Allow the installation to complete.

Restart servers if requested and approved.

### 6.9 Verify installation

Open:

Server Manager → Remote Desktop Services → Overview

Confirm that the deployment displays the expected servers and role services.

---

## 7. Install and configure RD Licensing

RDS CALs are required for users or devices accessing an RDS Session Host.

The licensing model must be agreed with the organisation's Microsoft licensing team.

### 7.1 Install the RD Licensing role

1. Open Server Manager.
2. Select Manage.
3. Select Add Roles and Features.
4. Choose Role-based or feature-based installation.
5. Select RDS-LIC01.
6. Expand Remote Desktop Services.
7. Select Remote Desktop Licensing.
8. Install the role.

### 7.2 Activate the licensing server

1. Open Server Manager.
2. Select Tools.
3. Open Remote Desktop Services.
4. Select Remote Desktop Licensing Manager.
5. Right-click the licensing server.
6. Select Activate Server.
7. Follow the activation wizard.
8. Select the appropriate connection method.
9. Complete activation.

### 7.3 Install RDS CALs

1. Open Remote Desktop Licensing Manager.
2. Right-click the activated licensing server.
3. Select Install Licenses.
4. Select the relevant Microsoft licensing agreement.
5. Enter the agreement information.
6. Select the appropriate RDS CAL version.
7. Select Per User or Per Device as purchased.
8. Complete the installation.

### 7.4 Configure RDS licensing mode

Open:

Server Manager → Remote Desktop Services → Overview → Tasks → Edit Deployment Properties → RD Licensing.

Configure:

| Setting | Value |
|---|---|
| Licensing mode | Per User or Per Device |
| License server | RDS-LIC01.company.local |

Select the licensing mode that matches the purchased entitlement.

Save the configuration.

### 7.5 Verify licensing

Open RD Licensing Manager.

Confirm:

- Licensing server is activated.
- RDS CALs are installed.
- Correct CAL version is present.
- Available licence quantity is correct.
- Deployment points to the correct licensing server.

Important: Windows Server CALs and RDS CALs are separate licensing requirements. Obtain confirmation from the organisation's licensing specialist before go-live.

---

## 8. Configure RD Gateway

This section applies where users need to access RDS from outside the corporate network.

For internal-only access, RD Gateway may not be required.

### 8.1 Install RD Gateway

1. Open Server Manager.
2. Select Manage.
3. Select Add Roles and Features.
4. Select Role-based or feature-based installation.
5. Select RDS-WEB01.
6. Expand Remote Desktop Services.
7. Select Remote Desktop Gateway.
8. Install the role.

If the Gateway role was already assigned during the deployment workflow, verify the installation rather than installing it twice.

### 8.2 Configure the Gateway server

1. Open Server Manager.
2. Select Tools.
3. Open Remote Desktop Services.
4. Select Remote Desktop Gateway Manager.
5. Expand the Gateway server.
6. Review the server properties.
7. Configure the appropriate policies.

### 8.3 Configure CAP policies

Connection Authorisation Policies (CAPs) control which users can connect through RD Gateway.

Configure the approved RDS user group.

Example:

`COMPANY\GG-RDS-Users`

Apply the organisation's authentication requirements.

### 8.4 Configure RAP policies

Resource Authorisation Policies (RAPs) control which internal computers users are permitted to access.

Configure access to the approved Session Host servers only.

Avoid unrestricted network resource access.

### 8.5 External firewall configuration

Where external access is approved, configure the perimeter firewall to allow the required HTTPS traffic to RD Gateway.

Do not expose internal Session Host RDP ports directly to the internet.

Any additional transport requirements must be validated against the actual Gateway configuration and network security policy.

---

## 9. Configure SSL certificates

RDS requires appropriately trusted certificates to secure connections.

Obtain certificates from the organisation's approved Certificate Authority or trusted public CA.

### 9.1 Certificate requirements

The certificate should:

- Contain the appropriate DNS name.
- Include Server Authentication EKU.
- Be trusted by the connecting clients.
- Have a valid certificate chain.
- Include the associated private key.
- Be exportable in PFX format where required for deployment configuration.

### 9.2 Configure certificates

1. Open Server Manager.
2. Navigate to Remote Desktop Services.
3. Select Overview.
4. Select Tasks.
5. Choose Edit Deployment Properties.
6. Select Certificates.
7. Configure the certificate for the applicable RDS roles.
8. Import the PFX certificate.
9. Enter the certificate password.
10. Confirm the certificate assignment.

Review the certificate status for each role.

### 9.3 Verify certificates

Confirm that:

- The certificate has not expired.
- The certificate name matches the access URL.
- Clients trust the issuing CA.
- The correct certificate is assigned to the relevant RDS roles.

---

## 10. Create a Session Collection

A Session Collection defines which Session Hosts and users can access the published resources.

### 10.1 Create the collection

1. Open Server Manager.
2. Select Remote Desktop Services.
3. Select Collections.
4. Select Tasks.
5. Choose Create Session Collection.
6. Enter the collection name.

Example:

`CORPORATE-RDS-COLLECTION`

7. Add RDS-SH01.
8. Select the approved user group.
9. Complete the wizard.

### 10.2 Configure collection properties

Review the collection settings.

Configure:

- User access permissions.
- Session time limits.
- Disconnected session handling.
- Idle session handling.
- Redirection of clipboard.
- Printer redirection.
- Drive redirection.
- Audio redirection.
- Device redirection.

Apply the organisation's security policy.

Avoid enabling unnecessary device redirection.

### 10.3 Verify collection

Confirm that:

- The collection exists.
- The Session Host is assigned.
- The correct AD group is authorised.
- Collection settings are saved.

---

## 11. Install business applications

Log in to RDS-SH01.

Install the applications required by the business.

Examples:

- Microsoft Office applications, subject to appropriate licensing.
- Business management applications.
- Finance applications.
- ERP applications.
- Internal line-of-business applications.
- Approved utilities.

Important considerations:

1. Confirm that each application supports the intended multi-user Windows Server environment.
2. Confirm vendor licensing requirements.
3. Confirm compatibility with the Windows Server version.
4. Test simultaneous user access.
5. Confirm application data locations and permissions.
6. Test printing and file access.

Do not assume that an application licensed for a normal desktop can automatically be deployed through RDS.

---

## 12. Publish RemoteApp applications

### 12.1 Publish an application

1. Open Server Manager.
2. Select Remote Desktop Services.
3. Select Collections.
4. Open CORPORATE-RDS-COLLECTION.
5. Select RemoteApp Programs.
6. Select Tasks.
7. Choose Publish RemoteApp Programs.
8. Select the applications.
9. Click Next.
10. Complete the publishing wizard.

### 12.2 Verify published applications

Confirm that each application appears in the RemoteApp Programs list.

Review the application display name and published executable.

### 12.3 Assign application access

Ensure users have the appropriate access through the collection and any applicable application-level controls.

Test access with a standard user account rather than an administrator account.

---

## 13. Configure RD Web Access

RD Web Access provides the portal users use to access their published resources.

### 13.1 Access the portal

Open a browser from an approved client machine.

Navigate to:

`https://remote.company.com/rdweb`

Replace the example URL with the actual configured address.

### 13.2 Sign in

1. Enter the corporate domain username.
2. Enter the password.
3. Select Sign in.
4. Confirm the published applications are displayed.

### 13.3 Test application access

1. Select an approved application.
2. Launch the application.
3. Authenticate if prompted.
4. Confirm that the application opens successfully.
5. Test normal business functionality.

---

## 14. Firewall and network requirements

The following is a planning reference. Actual firewall rules must be confirmed against the deployment architecture.

| Source | Destination | Port | Purpose |
|---|---|---|---|
| User network | RD Web Access | TCP 443 | HTTPS portal |
| External approved clients | RD Gateway | TCP 443 | Secure external RDP access |
| RD Gateway | Session Host | TCP 3389 | Internal RDP connection |
| Session Host | Domain Controllers | TCP/UDP 53 | DNS |
| RDS servers | Domain Controllers | AD-required ports | Authentication and domain services |
| RDS servers | Licensing server | RPC and required management traffic | Licensing and administration |

Use Microsoft and network-security-team guidance to define the complete firewall matrix, including dynamic RPC and Active Directory dependencies.

Only allow required source and destination networks.

---

## 15. Testing and validation

Before go-live, complete the following tests.

| Test ID | Test | Expected result |
|---|---|---|
| RDS-001 | DNS resolution | All RDS servers resolve correctly |
| RDS-002 | Domain authentication | Users authenticate successfully |
| RDS-003 | RD Web Access | Portal loads successfully |
| RDS-004 | User permissions | Approved users can sign in |
| RDS-005 | Unauthorised user | Access is denied |
| RDS-006 | RemoteApp launch | Application opens successfully |
| RDS-007 | Session Host | User session is established |
| RDS-008 | Session reconnect | User reconnects to the correct session |
| RDS-009 | Licensing | Correct licensing configuration is detected |
| RDS-010 | Certificate validation | No certificate trust warnings |
| RDS-011 | External connectivity | Gateway access works, if enabled |
| RDS-012 | Application functionality | Business application operates correctly |

Record the outcome and evidence for every test.

---

## 16. Troubleshooting

| Issue | Investigation |
|---|---|
| RD Web Access unavailable | Check IIS, DNS, HTTPS and firewall |
| User cannot authenticate | Check AD account, password and permissions |
| RemoteApp does not launch | Check application installation and Session Host |
| Licensing errors | Check licensing server activation and CAL configuration |
| Certificate warnings | Check certificate name, expiry and trust chain |
| Gateway connection failure | Check CAP, RAP, certificate and firewall |
| Session disconnects | Check network stability and session timeout policies |
| Server unavailable | Check VM status, network and Windows services |

### Useful PowerShell commands

Check server configuration:

```powershell
Get-NetIPConfiguration
```

Check domain membership:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

Check RDS deployment servers:

```powershell
Get-RDServer
```

Check session collections:

```powershell
Get-RDSessionCollection
```

Check RemoteApp programs:

```powershell
Get-RDRemoteApp
```

Check licensing configuration:

```powershell
Get-RDLicenseConfiguration
```

Check RDS certificates:

```powershell
Get-RDCertificate
```

These RemoteDesktop module commands should be run from a suitable RDS management host with the required management tools and deployment connectivity.

---

## 17. Security requirements

The following security requirements must be considered before production release.

- Use HTTPS and trusted certificates.
- Do not expose RDP directly to the internet.
- Use RD Gateway or approved VPN access.
- Restrict access using Active Directory security groups.
- Apply MFA where supported by the approved access architecture.
- Follow least-privilege principles.
- Restrict clipboard, drive and printer redirection where required.
- Keep Windows Server patched.
- Monitor failed logins and suspicious activity.
- Ensure RDS servers are included in corporate backup policies.
- Review privileged access regularly.
- Maintain an approved firewall configuration.

---

## 18. Backup and recovery

Ensure the following are included in the infrastructure backup policy:

| Component | Backup requirement |
|---|---|
| RD Connection Broker | Deployment configuration and recovery plan |
| RD Session Host | OS, application configuration and required data |
| RD Web / Gateway | Configuration and certificates |
| RD Licensing | Licensing server recovery information |
| User profiles | Profile data and permissions |
| Application data | Relevant application databases and file shares |

Perform a recovery test before production acceptance.

If using FSLogix or another profile management solution, document its storage, backup and recovery dependencies separately.

---

## 19. Go-live checklist

| No. | Activity | Status |
|---|---|---|
| 1 | Infrastructure deployment completed | ☐ |
| 2 | RDS role services installed | ☐ |
| 3 | Session Collection created | ☐ |
| 4 | AD security groups configured | ☐ |
| 5 | RDS CALs installed and verified | ☐ |
| 6 | SSL certificates configured | ☐ |
| 7 | Firewall rules approved | ☐ |
| 8 | Gateway configured, if required | ☐ |
| 9 | Business applications installed | ☐ |
| 10 | RemoteApps published | ☐ |
| 11 | User access tested | ☐ |
| 12 | Unauthorised access tested | ☐ |
| 13 | Performance tested | ☐ |
| 14 | Backup verified | ☐ |
| 15 | Monitoring configured | ☐ |
| 16 | Support documentation completed | ☐ |
| 17 | Business owner approval received | ☐ |
| 18 | Change approval received | ☐ |

## 20. Handover documentation

Following implementation, provide the support team with:

- Server names and IP addresses.
- RDS architecture diagram.
- RDS deployment configuration.
- Active Directory group names.
- Licensing information and CAL allocation.
- Certificate details and renewal dates.
- Firewall rules.
- Application inventory.
- Backup and recovery procedures.
- Monitoring and alerting information.
- Troubleshooting procedures.
- Service owner and escalation contacts.

---

## 21. Microsoft technical references

The following Microsoft documentation should be used as the technical reference during implementation.

| Subject | Documentation |
|---|---|
| RDS deployment | https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-build-and-deploy |
| RDS infrastructure | https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-deploy-infrastructure |
| RDS role services | https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-roles |
| RDS licensing | https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-client-access-license |
| Install RDS CALs | https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-install-cals |
| RDS certificates | https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-certificates |
| Windows Server lifecycle | https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2019 |

---

## 22. Implementation approval

| Role | Name | Approval | Date |
|---|---|---|---|
| Infrastructure Engineer | TBC | Pending | TBC |
| Infrastructure Manager | TBC | Pending | TBC |
| Security Team | TBC | Pending | TBC |
| Network Team | TBC | Pending | TBC |
| Application Owner | TBC | Pending | TBC |
| Change Manager | TBC | Pending | TBC |

**End of document.**
