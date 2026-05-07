### **W365 (Introduction & Editions)**
 * **Windows 365** is a cloud-based software-as-a-service (SaaS) that automatically creates a new type of windows virtual machine (Cloud PC) for your end users. The cloud PC lets users access windows 10 or 11 from various devices (like windows, iOS and Android).
 * Windows 365 offers various solutions to support organisations of all sizes with multiple deployment options tailored to specific roles & needs.
 * Windows 365 is available in multiple editions:-
#### **WINDOWS 365 BUSINESS**
Simplifies deployment & is made specifically for use in smaller companies (up to 300 seats) who want ready-to-use Cloud PC's with simple management options.
#### **WINDOWS 365 ENTERPRISE**
This is for large companies who want unlimited seats for creating Cloud PC's. It includes options to create, more management options, custom cloud PC's based on device images that you create & full integration with Microsoft Intune.
#### **WINDOWS 365 GOVERNMENT**
It is a service that spans across a regulated US govt. community cloud (GCC) & a public facing cloud.
#### **WINDOWS 365 FRONTLINE**
It helps organizations save costs by providing a single license to provision up to three Cloud PC's for non-concurrent use. These are meant for cases where user needs Cloud PC access for a limited time per day.
#### **WINDOWS 365 FOR AGENTS (PREVIEW)**
It is the compute platform for AI-powered computer-using agents. These Cloud PC's are sandbox environments spun up for user prompted tasks.
### **W365 vs. AVD Comparison Table**
| FEATURE | W365 | AVD |
|---|---|---|
| **Cost** | Fixed monthly cost per-user | Pay as you go pricing based on usage |
| **Management** | Can be managed through Intune but cannot be managed through Azure portal | Can be managed through Azure portal |
| **Managed by** | Microsoft (Except for Azure network when using ANC) | Fully managed by customer (Except for AVD services) |
| **Technical Skills required** | Little to no VDI experience required | Detailed VDI config knowledge is required |
| **User self-service** | Restart, Troubleshoot, restore via windows app & web client | Not supported |
### **What is a Cloud PC?**
 * It is a highly available, optimized & scalable virtual machine providing end users with a rich windows desktop experience. It’s hosted in the windows 365 service & is accessible from anywhere on any device. Users have a 1:1 relationship with their PCs, make it their Personal PC in Cloud.
 * Users can connect to their cloud PC by using windows365.microsoft.com: Browser & app-based access is available for windows, Mac, iOS & android devices.
 * **A CLOUD PC** provides customers a virtualized computing experience where you can stream your windows experience from the microsoft cloud to any devices.
### **Cost Management**
 * In Azure you have to create VM’s & for this you have to pay charges. Also you have to pay running charges.
 * But in cloud PC you don’t have to pay running charges. You need appropriate license which you can purchase.
 * In cloud PC VM is always running hence you don’t need to pay for running charges.
### **Benefits of Windows 365**
 * **Platform flexibility:** Allows access to personalized cloud PC from diff platforms (ipad, Mac, Android, W Laptop).
 * **High-speed internet access:** Cloud PCs are powered with rapid internet speed to ensure faster access to online services, reducing downtime & improving efficiency.
 * **Self-service actions:** Allows the ability to perform self service actions such as restarting, renaming & troubleshooting their cloud PC’s which allows user to resolve minor issues on their own.
 * **Consistent device state:** It is a feature that maintains consistent device state (regardless of no. of days since last access) which ensures that users can continue their work without any loss of data or settings.
### **Key Benefits of W365 for Admins**
 1. **No VPN needed:** Hybrid devices are always connected to the on-premise network.
 2. **Easy provisioning:** Provision new devices in two steps.
 3. **Regional policies:** Use policies & connections based on the closest region.
 4. **Consistent management:** Manage Cloud PC’s with Microsoft Endpoint Manager (MEM).
 5. **Performance monitoring:** Monitor performance using endpoint analysis.
 6. **Scalable resource:** Resize Cloud PC’s based on available license.
 7. **Enhanced security:** Use multi-factor authentication (MFA) & conditional access.
 8. **RBAC:** The built-in RBAC role reduces security risks.
 9. **Immediate Security:** Dedicated security baselines ensures protection for cloud PCs.
W365 Business vs Enterprise
Domain Join
Business: Microsoft Entra ID Join only, no Azure VNet support
Enterprise: Azure AD Join with/without Azure VNet support
Policy Management
Business: Intune supported if licensed
Enterprise: Supports both GPO and Intune MDM
Monitoring
Business: Not supported
Enterprise: Endpoint Analytics, service health monitoring, operational health alerts
Troubleshooting
Business: Not supported
Enterprise: Intune troubleshooting blade and device management support
Conclusion
Business: Best for small/simple environments
Enterprise: Best for large organizations requiring advanced management and monitoring features

### **W365 Enterprise Requirements & Definitions**
**1.) LICENSE:**
 * Intune admin (to manage the devices)
 * Windows E3, MS Entra ID P1 & Windows 365 Intune to use Cloud PC.
**2.) AZURE SUBSCRIPTION:**
 * Active azure subscription (not needed for MS hosted network).
**3.) NETWORK:**
 * MS Hosted network included.
 * Azure Virtual network: Hybrid requires line on site to DC.
**4.) USER IDENTITY:**
 * Synced or cloud only, use MS hosted network.
 * Synced user = Hybrid.
**5.) IMAGE:**
 * Gallery or custom (Gen2) generalised/single.
**6.) MANAGEMENT:**
 * MS Endpoint Manager (MEM) supports SCCM co-management.
### **Specific Edition Limits**
 * **W365 Enterprise:** No limit, for larger orgs.
 * **W365 Business:** Max up to 300, for smaller Business.
 * **W365 Frontline:** * Shared -> Up to 3 session per license (non-concurrent)
   * Dedicated -> Up to 3 users target dedicated session (non-concurrent)
 * **W365 Government:** For US government & public facing Cloud.
 * **W365 for Agents (Preview):** For AI Agents.
### **Enterprise Uses & Provisioning**
 * Microsoft Intune to manage the Cloud PCs.
 * Microsoft Entra ID for identity & access control.
 * Azure Virtual Desktop for remote connectivity.
 * Each cloud PC is assigned to an individual user and is their dedicated windows device.
 * When a W365 license is assigned to a user:
   * Provisioning of a new Cloud PC automatically starts.
   * The Cloud PC is enrolled into MS Intune.
**What is provisioning in W365?**
Provisioning is the automatic creation of your cloud PCs for your end user.
 * After setting up cloud PC support in MS Intune, a cloud PC is automatically provisioned whenever a user is assigned with a cloud PC license to an appropriate MS Entra user group.
 * To setup cloud PC support we can use MS hosted network (MHN) or create azure network connection (ANC).
 * ANCs are links between Cloud PC's & on-premise resources.
 * We can choose a built in windows Image (Gallery image) or create our own golden image to use for cloud PC.
 * You can run 1 cloud PC with 1 license. Only one user can access the cloud PC but it gives admin 10 mins windows to take a session.
### **Billing and Policy Rules**
 * **CLOUD PC's** are billed in a per-user per-month cost model.
 * **CLOUD PC's are either:**
   i) Joined to enterprise AD Domain & synced to MS Entra ID.
   ii) Directly joined to MS Entra ID.
 * Provisioning policy can take up to 2 hours for creating cloud PC.
 * A user will get 7 days of grace period to reassign user the license.
   * In case the license is not reassigned the Cloud PC will be deleted automatically.
   * In grace period user can access cloud PC without any problem.
### **Azure Network Connection (ANC)**
It lets you provision Cloud PC’s that are attached to a virtual network that you manage.
 * You can have up to 50 ANCs per tenant.
 * As part of the connection process, the W365 is granted the following permissions:
   * Reader permission on the azure subscription.
   * W365 network Interface contributor role on the specified resource group.
   * W365 network user role on the V.N.
   * ## REQUIREMENTS
 * Have the Intune Administrator or W365 Admin. role.
 * Have an Active directory user account with sufficient permissions to join the AD domain into the Organizational Unit (hybrid MS Entra Joined ANC's only.
 * To create the first ANC, you must have the Subscription owner or user admin role in the subscription where the AVN resides, for subsequent ANC's only the subscription reader role is required.
 * For disaster recovery, you should have 2x IP address available on the subnet.
 * Make sure your Powershell execution policy is config. to allow remotesigned scripts. If you use GP to set execution policy, make sure that GPO targeted at OU defined in the ANC is config. to allow remotesigned scripts.

## W365 FRONTLINE
It is a version of W365 that helps organizations save costs by letting them provision a Cloud PC that can be used by multiple users (upto 3) with a single license.
Windows 365 Frontline has two diff. modes
1.) dedicated mode.
ii.) Shared mode.
## DEDICATED MODE
 * A single license lets you provision upto three Cloud PC's that can be used nonconcurrently, each assigned to a single user.
 * Single license provides one concurrent session.
### Usecase of Frontline dedicated
 * It is designed for workers who need a dedicated Cloud PC but don't need a 24/7 access.
 * Frontline Cloud PC's in dedicated mode is for users.
   1.) On a rotational schedule.
   2.) Working across time zones & regions
   3.) Part-time workers
   4.) Contingent staff.
 * No. of active sessions = no. of licenses.
   \Rightarrow But we can create 3x Cloud PC's per license (dedicated)
**Ex:-**
10 licenses \rightarrow upto 30 Cloud PC's created.
But only 10 can be active at same time.
The active sessions are managed automatically when a user signs off from their Cloud PCs, the session is released for another user to start using their Cloud PC.
A concurrency buffer exists to exceed the max$^m$ a limited no. of times per day.
It includes concurrency buffer to let a tenant temp. exceed the max$^m$ concurrency limit for W365 frontline Cloud PC's
 * The concurrency buffer can be used upto FOUR TIMES per day with max$^m$ of One hour in each instance.
   This hour starts from the moment the tenant exceeded the max concurrency limit (1)
### TEMPORARY BLOCKS
\Rightarrow Excessive use of the concurrency buffer temporarily blocks its further use for the next 48 hours.
It is imposed when
On Four or more occasions within a 24-hour period, the C.B is used for more than one hour.
Imposed when Concurr. buffer for four or more occasion within a 24-hour period.
### PERMANENT BLOCKS
If tenant is temp. blocked more than two times in a seven day period, the tenant is permanent blocked from using the concurrency buffer.
**NOTE:-** While temp or permanently blocked you can still use your Frontline Cloud PC's up to the Max$^m$ currency limit (1)
**NOTE:-** In dedicated mode, automatically powers off after the user signs off from the cloud PC & is powered on when the user attempts to connect.
After user signs off, the Cloud PC remains powered on for Two hours.
## W365 FRONTLINE IN SHARED MODE
A single license lets you provision one Cloud PC that can be shared nonconcurrently among a group of users.
 * Provides one concurrent session.
It is designed specifically for workers who:
 * Require access to a cloud PC to perform specialized tasks for a short time during their work day.
 * Don't require data persistence.
### W365 FRONTLINE SHARED USECASES:-
 * Customer-facing workers.
 * External contractors.
 * If you assign 10 Windows 365 Frontline Shared licenses, 10 Cloud PCs can be provisioned for the group.
 * Only a single user can connect to a shared Cloud PC at a given time.
 * When a user signs out from the Cloud PC, all user data is DELETED and the Cloud PC is released for another user to start using.
 * Concurrency buffer doesn't exist for a frontline Cloud PC in a shared mode.
 * With Frontline Cloud PC's in shared mode, you can also provide CLOUD APPS to user instead of full Cloud PC desktop experience.
**NOTE:-** When a tenant has both dedicated mode & shared mode provisioning policies & additional licenses are added, dedicated mode Cloud PC's are provisioned first.
### Features not supported in W365 frontline
\Rightarrow Resize a Cloud PC remote action
\Rightarrow Cross region disaster recovery.
\Rightarrow W365 Frontline in shared mode is currently only available for Azure Cloud Global
You can confirm your license quantities under Billing - Your Products.
### LICENSE REQUIREMENTS
To use W365 frontline, each user must be licensed for:
 * Windows 11 enterprise or windows 10 enterprise
 * Microsoft Intune
 * Microsoft Entra ID P1.
Else all above are included in:-
MS 365 E3, MS 365 E5, MS 365 A3
MS 365 A5, MS 365 F3
MS 365 Business Premium
MS 365 Education Student use benefit subscription
### USER EXPERIENCE SYNC
\Rightarrow It creates & attaches individual user storage to shared Cloud PCs. When a user signs in, their individual storage is attached, providing access to their settings, files & application data.
 * It is only available for W365 Frontline Shared mode.
 * Can be enabled while creating & assigning a provisioning policy, by selecting Enable user experience sync in the configuration section.
**NOTES** \Rightarrow Enabling or disabling User Experience sync requires the assignment to be removed and readded. This will deprovision all cloud PC's & provision new Cloud PCs.
## WINDOWS 365 CLOUD APPS
### What is W365 Cloud Apps?
\Rightarrow It allows administrators to give users secure access to individual apps hosted on a cloud PC without requiring a dedicated Cloud PC for every user.
 * Windows 365 Cloud Apps run on W365 Frontline Cloud PC's in SHARED MODE.
### PREREQUISITES
 * To create Cloud Apps you need a W365 Frontline License.
 * To create cloud Apps from custom apps that are not available on gallery image you can use a custom image.
## WINDOWS 365 BUSINESS
 * It is a version of W365 made specifically for use in smaller companies (upto 300 seats)
 * It offers an easy, streamlined way of providing Cloud PC's to your users.
 * You don't need to create a provisioning policy to create a cloud PC using W365 business.
\Rightarrow To provision cloud PC you can simply assign the license (W365 Business License) to the user.
\Rightarrow You don't need an Azure subscription or domain controller because everything works with Azure AD natively.
### DOWNSIDE
1.) It is limited to upto 300 seats.
2.) It cannot be managed from INTUNE.
3.) You cannot configure CPC (Cloud PC) for hybrid joined scenario.
4.) No support for CUSTOM IMAGE.
### CLOUD PC PROVISIONING STATES
1.) FAILED
2.) IN-GRACE PERIOD
3.) PROVISIONED
4.) PROVISIONING WITH WARNING
5.) PROVISIONING
6.) NOT PROVISIONED
## CLOUD PC RESIZING
Resize is a key feature (Product) functionality that provides admin with any time flexibility to upgrade a user's Cloud PC's specs.
\Rightarrow VCPU \rightarrow RAM \rightarrow Disk size.
 * Resize operations don't require reprovisioning of the Cloud PC.
\Rightarrow Resize doesn't let you downsize Disk space.
\Rightarrow Resize doesn't support GPU Cloud PC's
 * GPU Cloud PC's might show up in the resize flow but trying to resize a GPU cloud PC results in an error.
 * Resizing disconnects user's session, risking unsaved work, and requires advance notification to prevent data loss.
Resizing can take from 15 to 20 mins before the user can access their Cloud PC again.
## CLOUD PC RESTORE
Point-in-Time restores lets an administrator restore a Cloud PC to the exact state it was at an earlier point in time.
 * Restore points are automatically created at regular intervals based on how you have configured it.
Point-in-time restore can be configured in a new or existing user setting. All users in groups assigned to the user setting have permission to use the point-in-time restore feature.
### RESTORE POINT OPTIONS
### SHORT TERM R.P
You can set short-term restore points at intervals of 4, 6, 12, 16 or 24 hours.
Each Cloud PC stores up to 10 restore points based on the selected interval.
(e.g. every 4 hours = last 40 hours covered)
### LONG TERM R.P
There are four long-term restore points that aren't configurable.
These long-term restore points are saved every seven days.
### ON-DEMAND MANUAL R.P
It lets administrators create a restore point whenever they want, for both a single Cloud PC & group of Cloud PC's.
### USECASE
\Rightarrow for creating a backup before taking management actions.
\Rightarrow During employee off-boarding with sharing a restore point.
**IMP** \rightarrow Only admins can create a manual R.P. Each cloud PC can have only one M.R.P at a time.
**NOTE** A M.R.P has an expiration time of approx. 28 days.
### GRACE PERIOD
\Rightarrow A temporary 7 day time window during which a Cloud PC remains accessible even after its license or provisioning assignment is removed.
### MOVE CPC
We can move cloud PC's in a policy by editing the provisioning policy.
Cloud PC's can be moved
\Rightarrow One region to another single region.
\Rightarrow One ANC (Azure network connection) to another ANC
\Rightarrow A MS hosted network to an ANC & vice versa.
 * Moving cloud PC's does not result in reprovisioning
 * Moving a cloud PC to a new region or ANC deletes the restore points in older region or ANC & are no longer accessible.
### **Connection Flow**
**CONNECTION FLOW**
1.) User opens web RD Client & makes a feed request to RD Web.
2.) RD Web redirects the client Azure AD to receive a valid token for the service.
3.) If AAD is the authentication engine:-
 * User is asked to enter their creds & that is passed to AAD.
 * If auth passes, then AAD issues a token to the RD client.
   4.) User opens a remote app or desktop on the client.
   5.) The request goes to AFD (Azure Front Door) which redirects the connection to nearest gateway based on source ip address.
 * Connection will use the gateway assigned to the client.
   6.) The gateway validates the user connection & contacts a broker.
   7.) The broker has a continuous connection to the RDAgent running on the Cloud PC.
   8.) The broker provides the details needed to create the session to the RD Agent.
   9.) The RDAgent instructs the SxS stack to reach out to the specific gateway.
   10.) RDP stack then sends the session to the user via the gateway.
 * After RDP establishes & Shortpath is enabled the RDP shortpath transport, all Dynamic Virtual Channels (DVC's) including remote graphics, input & device redirection move to the new transport.
**REPROVISION**
The reprovision remote action deletes a user's current Cloud PC and creates a brand new PC for the same user.
To reprovision a Cloud PC, it must have the Status of FAILED OF PROVISIONED in the W365 provisioning node.
