# ☁️ AWS to Azure Migration | Terraform & Azure Migrate

**Author:** Pablo Molina  
**Project Type:** Multi-Cloud Infrastructure & Migration  
**Difficulty:** Intermediate  
**Status:** Infrastructure and assessment completed | Replication registration pending

### Watch me explain this lab!
🎬 [Watch the video explanation on Loom](https://www.loom.com/share/1745c9bd5a3749008061f905c88c2baf)

### Watch the walkthrough of this lab!
[Watch the walkthrough presentation](file:///Users/isaac/Downloads/Walkthrough.html)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![Windows Server](https://img.shields.io/badge/Windows_Server_2022-0078D6?style=for-the-badge)

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Business Scenario](#business-scenario)
- [Architecture](#architecture)
- [Technologies Used](#technologies-used)
- [Infrastructure Deployment](#infrastructure-deployment)
- [Discovery and Assessment](#discovery-and-assessment)
- [Replication Infrastructure](#replication-infrastructure)
- [Troubleshooting and Resolutions](#troubleshooting-and-resolutions)
- [Security Considerations](#security-considerations)
- [Business Continuity and Disaster Recovery](#business-continuity-and-disaster-recovery)
- [Project Results](#project-results)
- [Lessons Learned](#lessons-learned)
- [Future Improvements](#future-improvements)

---

## Project Overview

This project documents my experience preparing a migration of a Windows Server 2022 EC2 instance from Amazon Web Services (AWS) to Microsoft Azure using Terraform and Azure Migrate.

My objective was to understand the complete cloud migration lifecycle, including infrastructure provisioning, networking, identity management, discovery, assessment, replication, testing, and cutover.

Throughout the project, I encountered several real-world infrastructure challenges involving cloud permissions, regional resource quotas, physical CPU requirements, storage capacity, and authentication policies.

These challenges gave me the opportunity to develop practical troubleshooting skills using Azure CLI, PowerShell, Microsoft Graph, application logs, and Microsoft Entra ID.

The project reached successful discovery and assessment. Replication appliance registration remained unresolved at the conclusion of this phase.

## Business Scenario

An organization currently hosts Windows Server workloads in AWS and is evaluating a transition to Microsoft Azure.

Potential business drivers include:

- Infrastructure consolidation
- Cloud cost optimization
- Microsoft ecosystem integration
- Improved disaster recovery capabilities
- Business continuity planning
- Standardized identity and access management
- Reduced migration downtime

The selected migration strategy was **Rehosting (Lift and Shift)**, which involves moving an existing workload to another cloud environment with minimal changes to its operating system and applications.

## Architecture

The following diagram represents the infrastructure I deployed and the remaining planned migration workflow.

```mermaid
flowchart TB

    Admin["Administrator<br/>macOS"]
    TF["Terraform<br/>Infrastructure as Code"]

    Admin --> TF

    subgraph AWS["AWS - Source Environment"]
        VPC["Virtual Private Cloud"]
        Subnet["Public Subnet"]
        SG["Security Group"]
        EC2["EC2 Instance<br/>Windows Server 2022"]
        IAM["AWS IAM"]

        VPC --> Subnet
        Subnet --> EC2
        SG --> EC2
        IAM --> EC2
    end

    subgraph AZURE["Microsoft Azure"]
        VNET["Virtual Network"]
        NSG["Network Security Group"]
        Discovery["Discovery Appliance<br/>East US"]
        Replication["Replication Appliance<br/>East US 2"]
        Migrate["Azure Migrate Project"]
        Vault["Recovery Services Vault"]
        Storage["Storage Account"]
        Entra["Microsoft Entra ID"]
        Target["Target Azure VM<br/>Pending"]

        VNET --> Discovery
        NSG --> Discovery
        Discovery --> Migrate
        Replication -. Registration blocked .-> Vault
        Replication -. Authentication .-> Entra
        Replication -. Planned replication .-> Storage
        Storage -. Planned migration .-> Target
    end

    TF --> VPC
    TF --> VNET
    TF --> Replication

    Discovery <-->|WinRM Discovery| EC2
    EC2 -. Planned disk replication .-> Replication

    classDef complete fill:#d4edda,stroke:#198754,color:#000
    classDef blocked fill:#fff3cd,stroke:#ffc107,color:#000
    classDef pending fill:#e2e3e5,stroke:#6c757d,color:#000

    class EC2,Discovery,Migrate complete
    class Replication,Vault blocked
    class Target pending
```

**Diagram legend**

- 🟢 Successfully configured components
- 🟡 Components involved in the registration blocker
- ⚪ Pending migration components
- Solid lines represent configured relationships.
- Dashed lines represent attempted or planned operations.

Both appliances were hosted in Azure for this lab. For a future deployment, I would evaluate Microsoft's recommended AWS-side replication appliance placement and private connectivity options.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure provisioning and automation |
| AWS EC2 | Source Windows Server |
| AWS VPC | Source network |
| AWS IAM | Identity and permissions |
| AWS Security Groups | Network traffic controls |
| Microsoft Azure | Destination cloud environment |
| Azure Virtual Network | Azure networking |
| Azure NSG | Network access control |
| Azure Migrate | Discovery, assessment and migration |
| Azure Site Recovery | Replication infrastructure |
| Recovery Services Vault | Replication management |
| Azure Storage | Migration-related storage |
| Microsoft Entra ID | Authentication and identity management |
| Microsoft Graph | Directory and identity queries |
| Azure CLI | Resource management and diagnostics |
| PowerShell | Windows administration and troubleshooting |
| Windows Server 2022 | Server operating system |
| WinRM | Remote Windows management |
| macOS | Administrative workstation |

---

## Infrastructure Deployment

### Phase 1 — Infrastructure as Code

I used Terraform to define and provision infrastructure across AWS and Azure.

I separated the cloud providers into independent Terraform configurations to simplify infrastructure management and troubleshooting.

### Terraform Project Structure

```text
aws-to-azure-migrate/
├── aws-side/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
│
├── azure-side/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
│
└── README.md
```

This represents the intended organization of the Terraform project. Actual credentials, variable values and Terraform state files are excluded from public documentation.

### Terraform Workflow

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

| Command | Function |
|---|---|
| terraform init | Initializes providers and dependencies |
| terraform validate | Validates Terraform configuration |
| terraform plan | Previews infrastructure changes |
| terraform apply | Deploys infrastructure |
| terraform destroy | Removes Terraform-managed infrastructure |

### What I Learned

Infrastructure as Code allows infrastructure to be documented, reviewed, reproduced, and managed through version-controlled configuration.

I also learned the importance of reviewing Terraform plans before applying changes, especially when modifying virtual machines, networking, and storage.

---

### Phase 2 — AWS Source Environment

I prepared a Windows Server environment in AWS to simulate an existing business workload.

The source environment included:

- Virtual Private Cloud (VPC)
- Public subnet
- Internet Gateway
- Route table
- Security Group
- Windows Server 2022 EC2 instance
- IAM credentials and permissions for discovery

The EC2 instance represented the server that would eventually be migrated to Azure.

### AWS Networking

| Component | Configuration |
|---|---|
| Region | US East — Northern Virginia |
| Operating System | Windows Server 2022 |
| VPC CIDR | 10.0.0.0/16 |
| Subnet CIDR | 10.0.1.0/24 |
| Administration | Remote Desktop |
| Discovery | Windows Remote Management |

I configured and investigated security group rules to allow administrative access and communication with the Azure discovery appliance.

---

### Phase 3 — Azure Destination Environment

I prepared the Azure environment that would support discovery, assessment and migration.

The environment included:

- Resource groups
- Virtual networks
- Subnets
- Network Security Groups
- Storage account
- Recovery Services vaults
- Azure Migrate project
- Discovery appliance
- Replication appliance

I used multiple Azure regions to work around regional compute quota limitations.

| Component | Region |
|---|---|
| Discovery appliance | East US |
| Replication appliance | East US 2 |
| Recovery Services vaults | East US |
| Intended migration destination | East US |

### What I Learned

Preparing a destination environment requires understanding the relationship between compute capacity, networking, storage, security, and regional service availability.

---

## Discovery and Assessment

### Phase 4 — Azure Migrate Discovery

I configured an Azure Migrate discovery appliance to identify and collect information about the AWS-hosted Windows Server.

The discovery appliance communicates with the source environment and collects information needed to evaluate migration readiness.

This includes:

- Operating system information
- CPU configuration
- Memory allocation
- Disk configuration
- Server inventory
- Performance information when available
- Azure compatibility

I configured AWS and Windows Server credentials and successfully validated the discovery source.

### Discovery Workflow

```mermaid
flowchart LR
    A["AWS EC2"] <-->|WinRM| B["Discovery Appliance"]
    B --> C["Azure Migrate"]
    C --> D["Readiness Assessment"]
    C --> E["Cost Estimation"]
    C --> F["Target Sizing"]
```

### Discovery Troubleshooting

During discovery, I initially experienced validation failures.

I investigated:

- Windows Remote Management configuration
- Windows Firewall rules
- AWS Security Group rules
- Network connectivity
- Authentication credentials
- HTTP and HTTPS listener configuration

PowerShell commands used during troubleshooting included:

```powershell
Get-Service WinRM

Get-NetConnectionProfile

Get-NetFirewallRule -DisplayGroup "Windows Remote Management" |
Select-Object DisplayName, Enabled, Profile, Action
```

I also investigated WinRM connectivity over HTTPS.

```powershell
Test-NetConnection <source-hostname> -Port 5986

Test-WSMan -ComputerName <source-hostname> -UseSSL
```

### Result

✅ Discovery appliance successfully registered.

✅ Discovery source successfully validated.

✅ AWS Windows Server discovered in Azure Migrate.

### What I Learned

Successful discovery depends on network connectivity, properly configured remote management services, valid credentials, and compatible security rules.

I learned to troubleshoot each dependency independently before assuming an issue was caused by the cloud provider.

---

### Phase 5 — Azure Migration Assessment

After successfully discovering the AWS EC2 instance, I performed an Azure migration assessment to determine whether the Windows Server was suitable for migration.

### Assessment Results

| Metric | Result |
|---|---:|
| Servers assessed | 1 |
| Ready for Azure | 1 |
| Ready with conditions | 0 |
| Not ready | 0 |
| Unknown | 0 |
| Readiness | 100% |

### Estimated Monthly Azure Cost

| Resource | Estimated Monthly Cost |
|---|---:|
| Compute | $93.25 |
| Storage | $2.40 |
| Security | $14.88 |
| **Total** | **$110.53** |

**Estimated annual workload cost:** $1,326.36

**Estimated monthly emissions:** 0.64 kg CO₂e

These figures represent the Azure Migrate assessment under the selected configuration. Actual expenditure may vary based on usage, pricing, networking, migration infrastructure, and additional services.

### Cost Distribution

```mermaid
pie title Estimated Monthly Azure Workload Cost
    "Compute" : 93.25
    "Storage" : 2.40
    "Security" : 14.88
```

### What I Learned

A migration assessment helps organizations evaluate technical compatibility and estimate potential operating expenses before committing to a migration.

I also learned that a server receiving a Ready assessment does not guarantee successful replication or cutover.

Each phase requires its own validation.

---

## Replication Infrastructure

### Phase 6 — Azure Site Recovery

After completing the assessment, I began preparing the replication infrastructure.

The replication appliance coordinates the transfer of disk data from the source server to Azure.

### Discovery vs. Replication

| Discovery Appliance | Replication Appliance |
|---|---|
| Collects server information | Coordinates disk replication |
| Identifies existing workloads | Transfers workload data |
| Supports assessment | Supports migration |
| Estimates resource requirements | Supports synchronization |
| Successfully configured | Registration pending |

### Intended Replication Workflow

```mermaid
flowchart LR
    A["AWS Windows Server"] --> B["Mobility Service"]
    B --> C["Replication Appliance"]
    C --> D["Azure Storage"]
    D --> E["Test Migration"]
    E --> F["Production Cutover"]
```

The above workflow represents the planned migration process. Replication did not begin during this project phase.

### Replication Appliance Configuration

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2022 |
| Region | East US 2 |
| Final VM Size | Standard_F8as_v7 |
| Logical processors | 8 |
| Detected CPU cores | 8 |
| Memory | 32 GB |
| Additional data disk | 620 GB |
| Public IP allocation | Static |
| Replication data port | 9443 |
| Configuration Manager port | 44368 |

---

## Troubleshooting and Resolutions

This was one of the most valuable parts of the project. I encountered multiple infrastructure and identity-related challenges that required investigation across both AWS and Azure.

### Challenge 1 — AWS IAM and Service Control Policies

**Error messages**

```text
UnauthorizedOperation
AccessDenied
Explicit deny in a service control policy
```

**Problem**

Terraform initially encountered permission restrictions when attempting to create AWS infrastructure and IAM resources.

**Investigation**

- Reviewed AWS identity permissions.
- Investigated organizational restrictions.
- Reviewed IAM role and policy requirements.
- Evaluated existing resource availability.
- Investigated IAM inline policy size limitations.

**Outcome**

I worked through the provisioning restrictions and successfully deployed the AWS source environment.

**Lesson learned**

An IAM permission does not override an explicit denial established by an AWS Organizations Service Control Policy.

Understanding permission boundaries and organizational governance is essential before deploying cloud infrastructure.

---

### Challenge 2 — Terraform Configuration Errors

**Error message**

```text
Error: Duplicate variable declaration
```

**Problem**

The replication administrator password variable was declared in multiple Terraform files within the same module.

**Resolution**

I corrected the duplicate declaration and reviewed the organization of the Terraform variables.

**Lesson learned**

Terraform treats configuration files within the same module as a single configuration.

Separating variables, resources, and outputs into different files improves maintainability but does not create independent namespaces.

---

### Challenge 3 — AWS Machine Image Configuration

**Error message**

```text
Error: collecting instance settings: empty result
```

**Problem**

Terraform was unable to retrieve the expected instance configuration during EC2 provisioning.

**Investigation**

I reviewed the selected AWS region and Windows Server AMI configuration.

**Outcome**

The EC2 instance was subsequently deployed successfully.

**Lesson learned**

Amazon Machine Images are region-specific. Image availability and account access should be validated before deployment.

---

### Challenge 4 — Windows Server Naming Restrictions

**Problem**

The original Windows computer name exceeded the permitted length.

**Resolution**

I shortened the computer name to comply with Windows naming requirements.

**Lesson learned**

Cloud resource names and operating system hostnames can have different restrictions.

Naming conventions should account for both infrastructure and operating system requirements.

---

### Challenge 5 — Azure Regional vCPU Quotas

**Problem**

Azure restricted additional VM deployment because of regional compute quotas.

| Resource | vCPUs |
|---|---:|
| Regional quota | 10 |
| Existing usage | 8 |
| Remaining capacity | 2 |
| Desired replication VM | 8 |

The available regional capacity was insufficient to deploy the desired replication appliance alongside the existing resources.

**Investigation**

```bash
az vm list-usage \
  --location eastus \
  --output table
```

```bash
az vm list-skus \
  --location eastus2 \
  --resource-type virtualMachines \
  --output table
```

**Resolution**

I evaluated alternative VM sizes and deployed the replication appliance in East US 2.

**Lesson learned**

Pay-As-You-Go subscriptions remain subject to regional quotas, VM family restrictions and capacity availability.

Future deployments should include quota validation before infrastructure provisioning begins.

---

### Challenge 6 — Insufficient Disk Capacity

**Problem**

The replication appliance installer required at least 600 GB of available disk space.

The original operating system disk did not satisfy this requirement.

**Investigation**

```powershell
Get-Disk
```

```powershell
Get-Volume |
Select-Object DriveLetter, FileSystem, Size, SizeRemaining
```

**Resolution**

I provisioned an additional 620 GB data disk and prepared it for use by Windows Server.

The appliance installation subsequently completed.

**Lesson learned**

Application storage requirements include operating system files, installation packages, temporary data, logs and replication cache.

Provisioning a disk in Azure and making it available inside Windows are separate administrative tasks.

---

### Challenge 7 — Physical CPU Cores vs. Virtual CPUs

**Error message**

```text
Memory and CPU validation failed.

The server has only 4 CPU cores.
We recommend 8.
```

**Problem**

The initial replication VM provided eight virtual CPUs, but Windows reported only four CPU cores.

**Investigation**

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name,
              NumberOfCores,
              NumberOfLogicalProcessors
```

I investigated how different Azure VM families expose processor topology to the operating system.

| VM Size | Logical Processors | Detected Cores | Result |
|---|---:|---:|---|
| Standard_D8s_v7 | 8 | 4 | Failed |
| Standard_F8as_v7 | 8 | 8 | Passed |

**Resolution**

I selected a VM configuration that exposed eight cores to the operating system and satisfied the appliance validation requirements.

**Lesson learned**

Virtual CPU allocation and the core count reported by the guest operating system can differ.

Workload-specific hardware requirements should be validated inside the operating system.

---

### Challenge 8 — Network Connectivity

I investigated whether the replication appliance could communicate with required Microsoft services.

### Ports Investigated

| Port | Protocol | Purpose |
|---|---|---|
| 3389 | TCP | Remote Desktop |
| 443 | TCP | HTTPS and control communication |
| 9443 | TCP | Replication data |
| 5985 | TCP | WinRM HTTP |
| 5986 | TCP | WinRM HTTPS |
| 44368 | TCP | Local Appliance Configuration Manager |

### Endpoint Testing

```powershell
$endpoints = @(
    "login.microsoftonline.com",
    "management.azure.com",
    "graph.microsoft.com",
    "portal.azure.com",
    "aka.ms"
)

foreach ($endpoint in $endpoints) {
    [PSCustomObject]@{
        Endpoint = $endpoint
        TCP443 = Test-NetConnection $endpoint `
            -Port 443 `
            -InformationLevel Quiet
    }
}
```

### Results

| Endpoint | TCP 443 |
|---|---|
| login.microsoftonline.com | ✅ Successful |
| management.azure.com | ✅ Successful |
| graph.microsoft.com | ✅ Successful |
| portal.azure.com | ✅ Successful |
| aka.ms | ✅ Successful |

**Lesson learned**

A successful TCP connection confirms network reachability to the tested endpoint.

Additional validation is necessary to establish TLS negotiation, authentication, authorization, and application-level functionality.

The complete source-to-replication data path remained pending verification.

---

### Challenge 9 — Windows Server Prerequisites

I investigated the Windows Server configuration to identify potential installation or authentication dependencies.

### .NET Framework

```powershell
Get-ItemProperty `
"HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full" |
Select-Object Version, Release
```

### Pending Reboot

```powershell
Test-Path `
"HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending"
```

### FIPS Configuration

```powershell
Get-ItemProperty `
"HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\FipsAlgorithmPolicy" |
Select-Object Enabled
```

### Time Synchronization

```powershell
Get-Date

[DateTime]::UtcNow

w32tm /query /status

w32tm /query /source
```

### Findings

| Validation | Result |
|---|---|
| .NET Framework | 4.8 |
| .NET Release | 528449 |
| Security Protocol | SystemDefault |
| Pending CBS reboot | False |
| FIPS Mode | Disabled |
| Time synchronization | Recent successful synchronization |

**Lesson learned**

Authentication troubleshooting should include time synchronization, operating system dependencies, certificate requirements and network connectivity.

Each diagnostic result must be interpreted within the limits of what the command actually tests.

---

### Challenge 10 — Microsoft Entra ID Authentication

**Error message**

```text
AADSTS530035
Sign-in attempt blocked by security defaults
```

**Problem**

The replication appliance required device code authentication to register with the Recovery Services vault.

Although I could access the Azure portal successfully, Microsoft Entra ID blocked an authentication attempt associated with Microsoft Azure PowerShell.

### Authentication Workflow

```mermaid
sequenceDiagram
    participant User as Administrator
    participant ASR as Replication Appliance
    participant ID as Microsoft Entra ID
    participant Vault as Recovery Services Vault

    ASR->>ID: Request device code
    ID-->>ASR: Return temporary code
    ASR->>User: Display authentication request
    User->>ID: Complete browser authentication
    ID->>ID: Evaluate security policies
    ID-->>ASR: Policy block or authentication timeout
    Note over ASR,Vault: Registration remains incomplete
```

### Identity Investigation

I used Azure CLI and Microsoft Graph to investigate the identity associated with the subscription.

```bash
az account show \
  --query "{Subscription:name,Tenant:tenantId}" \
  --output table
```

```bash
az rest \
  --method GET \
  --url 'https://graph.microsoft.com/v1.0/me?$select=displayName,userType,userPrincipalName' \
  --output table
```

```bash
az role assignment list \
  --assignee "$(az ad signed-in-user show --query id -o tsv)" \
  --all \
  --query "[].{Role:roleDefinitionName,Scope:scope}" \
  --output table
```

### Findings

| Identity Property | Result |
|---|---|
| Subscription | Pay-As-You-Go |
| Azure RBAC Role | Owner |
| Directory User Type | Member |
| Microsoft Entra License | Free |
| Security Defaults | Enabled at final verification |
| Azure Portal Access | Successful |
| Replication Registration | Unsuccessful |

The investigation also revealed that an identity containing the `#EXT#` naming convention could still have a directory user type of Member.

I verified the directory property directly instead of relying solely on the username format.

### Security Defaults Investigation

Microsoft's documentation identifies device code authentication as a flow blocked by Security Defaults under its current enforcement model.

I temporarily changed Security Defaults during troubleshooting and subsequently confirmed that protection was enabled again.

A later browser authentication attempt displayed a successful Microsoft Azure PowerShell sign-in message. However, the replication appliance continued waiting for authentication and eventually generated additional device codes.

The underlying cause of the remaining authentication timeout was not conclusively established.

### What I Learned

- Azure subscription ownership and Entra directory permissions are separate.
- Authentication and authorization represent different security controls.
- Successful portal access does not guarantee successful device code authentication.
- Microsoft Graph requires appropriate API permissions.
- Security controls should be evaluated during migration planning.
- Temporary troubleshooting changes must be reviewed and reversed.

---

### Challenge 11 — Microsoft Graph API Permissions

**Error message**

```text
AccessDenied

You cannot perform the requested operation.
Required scopes are missing in the token.
```

**Problem**

A Microsoft Graph request attempting to retrieve the Security Defaults configuration failed because the available authentication token lacked the required permissions.

**Lesson learned**

An Azure subscription Owner does not automatically receive unrestricted Microsoft Graph API permissions.

The failed query also did not establish whether Security Defaults were enabled or disabled. That required separate verification.

---

### Challenge 12 — Application and Authentication Errors

Additional errors encountered during appliance registration included:

| Error | Interpretation |
|---|---|
| AADSTS530035 | Confirmed Security Defaults authentication block |
| AADSTS900561 | Authentication endpoint received an unexpected HTTP method |
| HTTP 404 | Requested local application route was unavailable |
| code_expired | Authentication code expired |

I investigated these errors individually because they occurred across different registration attempts.

**Lesson learned**

Different error messages can appear during the same troubleshooting session without sharing a single root cause.

Identifying the failed component and establishing the sequence of events is essential before making corrective changes.

---

### Challenge 13 — Application Log Analysis

I investigated the local appliance logs to identify authentication failures that were not immediately visible through the Azure portal.

### Primary Log Location

```text
C:\ProgramData\Microsoft Azure\Logs\ConfigManager\
ApplianceOnboarding-Portal.log
```

### Locate Recent Logs

```powershell
Get-ChildItem "C:\ProgramData\Microsoft Azure\Logs" `
    -Recurse -Filter *.log |
Sort-Object LastWriteTime -Descending |
Select-Object -First 15 FullName, LastWriteTime
```

### Search Authentication Errors

```powershell
$log = "C:\ProgramData\Microsoft Azure\Logs\ConfigManager\ApplianceOnboarding-Portal.log"

Select-String -Path $log `
    -Pattern "AADSTS530035|code_expired" `
    -AllMatches |
ForEach-Object { $_.Matches } |
Group-Object Value |
Select-Object Count, Name
```

### Results

| Error | Log Matches |
|---|---:|
| code_expired | 18 |
| AADSTS530035 | 12 |
| **Total matches** | **30** |

These figures represent matching log entries across multiple attempts. They may include multiple entries for the same authentication session.

**Lesson learned**

Application logs provide valuable evidence when a graphical interface presents limited diagnostic information.

I learned how to locate relevant logs, filter errors, group recurring messages and establish a more focused troubleshooting strategy.

---

### Challenge 14 — Recovery Services Vault Verification

During troubleshooting, I identified two Recovery Services vaults.

| Vault | Purpose |
|---|---|
| Terraform-created vault | Infrastructure provisioned through code |
| Azure Migrate-created vault | Migration project infrastructure |

I investigated the vault associated with the replication appliance registration key.

### List Recovery Services Vaults

```bash
az resource list \
  --resource-type Microsoft.RecoveryServices/vaults \
  --query "[].{Name:name,ResourceGroup:resourceGroup,Location:location}" \
  --output table
```

### Review Activity Logs

```bash
az monitor activity-log list \
  --offset 2h \
  --namespace Microsoft.RecoveryServices \
  --query "[].{Operation:operationName.localizedValue,Status:status.localizedValue}" \
  --output table
```

### Review Replication Fabrics

```bash
az site-recovery fabric list \
  --resource-group <resource-group> \
  --vault-name <migration-vault> \
  --output json
```

The available fabric information returned a Hyper-V site with Normal health.

However, the ASR replication appliance list remained empty.

This confirmed that registration had not been completed in the intended vault.

**Lesson learned**

A healthy infrastructure component does not automatically confirm the health or registration of another component.

Service-specific verification is necessary before proceeding with a migration.

---

### Challenge 15 — Azure Technical Support

I used Azure's built-in troubleshooting and diagnostic tools to investigate the replication appliance.

The diagnostics reported no issues with the Mobility Service.

Further investigation showed that my Azure Basic support plan limited access to technical support tickets.

I documented the available evidence and evaluated the appropriate escalation path.

**Lesson learned**

Cloud support agreements, escalation procedures and available technical resources should be considered during project planning.

In a production environment, I would coordinate with the identity team, cloud administrators and Microsoft support before making additional authentication changes.

---

## Security Considerations

Security was an important part of this project.

The investigation covered several cloud security concepts:

- Identity and Access Management
- Role-Based Access Control
- Microsoft Entra Security Defaults
- Multifactor authentication
- Network segmentation
- Firewall configuration
- Authentication protocols
- Credential protection
- Least privilege
- Security logging

### Sensitive Information Management

The following information should remain excluded from the public repository:

- AWS access keys and secret keys
- Administrator passwords
- Azure subscription identifiers
- Microsoft Entra tenant identifiers
- Appliance registration keys
- Device authentication codes
- Public IP addresses
- Unredacted application logs
- Terraform state files
- Personal account information

### Recommended .gitignore

```gitignore
# Terraform
**/.terraform/*
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan
crash.log

# Credentials
.env
.env.*
*.pem
*.key
*.pfx
*.p12

# Logs
*.log

# Operating system
.DS_Store
Thumbs.db
```

I would retain reviewed `.terraform.lock.hcl` files in version control to support consistent provider installations.

---

## Business Continuity and Disaster Recovery

My academic background in Homeland Security Management has influenced the way I approach cloud infrastructure and operational resilience.

This project helped me connect technical migration procedures with business continuity and disaster recovery planning.

### Recovery Time Objective — RTO

The maximum acceptable amount of time a business service can remain unavailable.

For example, an organization may require a critical application to return to service within four hours.

### Recovery Point Objective — RPO

The maximum acceptable amount of data loss measured in time.

For example, an organization may require that no more than 15 minutes of data be lost during a disruption.

These are illustrative objectives. Actual recovery performance was not measured during this lab.

### Planned Migration Strategy

```mermaid
flowchart TD
    A["Discovery"] --> B["Assessment"]
    B --> C["Replication Preparation"]
    C --> D["Initial Synchronization"]
    D --> E["Incremental Replication"]
    E --> F["Test Migration"]
    F --> G{"Validation Successful?"}
    G -->|Yes| H["Production Cutover"]
    G -->|No| I["Remediate and Retest"]
    I --> F
    H --> J["Post-Migration Validation"]
    J --> K["Decommission Source"]
```

### Planned Validation Before Cutover

- Confirm successful initial replication.
- Verify synchronization health.
- Validate recovery points.
- Perform an isolated test migration.
- Confirm operating system functionality.
- Validate application availability.
- Verify data integrity.
- Confirm network connectivity.
- Establish rollback procedures.
- Obtain approval before production cutover.

### Rollback Planning

If the migrated workload failed validation, I would preserve the original source environment and execute a predefined rollback plan.

The rollback procedure would also account for any data changes introduced after cutover.

This approach supports operational resilience and minimizes the risk of unnecessary business disruption.

---

## Project Results

| Project Milestone | Status |
|---|---|
| AWS infrastructure provisioning | ✅ Completed |
| Azure infrastructure provisioning | ✅ Completed |
| Terraform configuration | ✅ Completed |
| AWS EC2 deployment | ✅ Completed |
| Network configuration | ✅ Completed |
| Discovery appliance installation | ✅ Completed |
| Discovery appliance registration | ✅ Completed |
| Source credential validation | ✅ Completed |
| EC2 discovery | ✅ Completed |
| Azure migration assessment | ✅ Completed |
| Azure cost estimation | ✅ Completed |
| Regional quota workaround | ✅ Completed |
| Storage capacity remediation | ✅ Completed |
| CPU validation remediation | ✅ Completed |
| Replication appliance installation | ✅ Completed |
| Authentication diagnostics | ✅ Completed |
| Replication appliance registration | ⚠️ Blocked |
| Mobility Service configuration | ⏳ Pending |
| Initial replication | ⏳ Pending |
| Test migration | ⏳ Pending |
| Production cutover | ⏳ Pending |
| Post-migration validation | ⏳ Pending |

### Final Technical Finding

The primary confirmed registration blocker was a Microsoft Entra Security Defaults restriction affecting device code authentication.

Subsequent registration attempts continued to experience authentication timeouts despite successful interactive browser sign-in.

The project was paused before replication to allow further investigation without introducing unnecessary infrastructure costs or additional security changes.

---

## Lessons Learned

### 1. Validate prerequisites before deployment

Checking CPU architecture, memory, storage, operating system compatibility and regional quotas before provisioning can prevent unnecessary deployment failures.

### 2. Identity is a critical infrastructure dependency

A virtual machine can have sufficient resources and network connectivity while still being unable to access required cloud services because of authentication restrictions.

### 3. Understand the difference between authentication and authorization

Authentication verifies identity.

Authorization determines what that identity is allowed to do.

Security policies determine the conditions under which access may be granted.

### 4. Troubleshoot systematically

I developed a repeatable troubleshooting methodology throughout this project.

```mermaid
flowchart TD
    A["Identify the problem"] --> B["Isolate the component"]
    B --> C["Collect evidence"]
    C --> D["Verify prerequisites"]
    D --> E["Develop a hypothesis"]
    E --> F["Test one change"]
    F --> G{"Problem resolved?"}
    G -->|Yes| H["Validate and document"]
    G -->|No| I["Reassess or escalate"]
    I --> C
```

### 5. Understand the financial impact of infrastructure decisions

Virtual machine sizes, managed disks, public IP addresses and migration services can introduce additional costs.

Cloud engineers should evaluate both technical requirements and financial impact when selecting infrastructure.

### 6. Know when to escalate

Repeatedly rebuilding infrastructure without identifying the root cause can increase cost and introduce new variables.

Documenting unresolved issues, preserving diagnostic evidence and escalating appropriately are important engineering responsibilities.

### 7. Validate every milestone independently

A successful installation does not guarantee registration.

Successful registration does not guarantee replication.

Successful replication does not guarantee application functionality.

Each stage requires independent verification.

---

## Future Improvements

If I were implementing this project again, I would:

- Validate authentication requirements before provisioning large appliances.
- Establish a dedicated organizational identity for migration operations.
- Confirm migration-related directory permissions.
- Review supported authentication policies with an identity administrator.
- Evaluate deploying the replication appliance within AWS.
- Implement private connectivity between AWS and Azure.
- Evaluate site-to-site VPN connectivity.
- Use Azure Key Vault for sensitive information.
- Implement secure remote Terraform state management.
- Validate regional quotas through automated prerequisite checks.
- Configure Azure budgets and cost alerts.
- Integrate centralized monitoring and log collection.
- Define measurable recovery objectives.
- Complete replication and isolated test migration.
- Document production cutover and rollback procedures.

### Future Deployment Checklist

- [ ] Confirm cloud account permissions.
- [ ] Validate Terraform configuration.
- [ ] Verify regional compute quotas.
- [ ] Verify VM family availability.
- [ ] Confirm physical CPU requirements.
- [ ] Validate storage capacity.
- [ ] Confirm network routes and firewall rules.
- [ ] Validate authentication requirements.
- [ ] Confirm correct appliance registration keys.
- [ ] Verify discovery and assessment.
- [ ] Register replication appliance.
- [ ] Configure Mobility Service.
- [ ] Validate replication health.
- [ ] Perform test migration.
- [ ] Execute approved cutover.
- [ ] Validate application functionality.
- [ ] Remove unnecessary infrastructure.

---

## Resource Cleanup and Cost Management

To prevent unnecessary cloud expenditure, the planned cleanup process includes:

1. Verify whether any replication operations are active.
2. Preserve required documentation and diagnostic evidence.
3. Review Terraform-managed resources.
4. Review resources created independently through the Azure portal.
5. Review the Terraform destruction plan.
6. Remove approved lab resources.
7. Verify remaining managed disks, storage accounts and public IP addresses.
8. Review AWS and Azure billing dashboards.

Example Terraform cleanup workflow for each environment:

```bash
terraform plan -destroy
terraform destroy
```

These commands are destructive and should only be executed after reviewing the proposed changes and confirming that the resources are no longer required.

---

## Skills Demonstrated

| Domain | Practical Experience |
|---|---|
| Cloud Engineering | AWS and Azure infrastructure deployment |
| Infrastructure as Code | Terraform configuration and troubleshooting |
| Networking | VPC, VNet, subnets, security groups and NSGs |
| Cloud Security | IAM, RBAC and Microsoft Entra ID |
| Systems Administration | Windows Server and PowerShell |
| Identity Management | Authentication policies and Graph API |
| Cloud Migration | Discovery, assessment and replication preparation |
| FinOps | Workload cost estimation and resource planning |
| Disaster Recovery | Replication concepts and recovery planning |
| Troubleshooting | Log analysis and root cause investigation |
| Technical Documentation | Architecture diagrams and operational procedures |

---

## References

- [Microsoft Learn — AWS EC2 to Azure Migration](https://learn.microsoft.com/azure/migrate/tutorial-migrate-aws-virtual-machines)
- [Microsoft Learn — Azure Migrate](https://learn.microsoft.com/azure/migrate/)
- [Microsoft Learn — Azure Site Recovery](https://learn.microsoft.com/azure/site-recovery/)
- [Microsoft Learn — Replication Appliance Requirements](https://learn.microsoft.com/azure/site-recovery/replication-appliance-support-matrix)
- [Microsoft Learn — Replication Appliance Deployment](https://learn.microsoft.com/azure/site-recovery/deploy-vmware-azure-replication-appliance-modernized)
- [Microsoft Learn — Microsoft Entra Security Defaults](https://learn.microsoft.com/entra/fundamentals/security-defaults)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)

---

## Personal Reflection

This project challenged me to work across multiple cloud platforms while troubleshooting infrastructure, networking, identity, and resource capacity issues.

One of my biggest takeaways was understanding how interconnected cloud services are. A migration depends on more than successfully deploying virtual machines. It requires careful coordination between infrastructure, security, networking, identity management, financial planning and operational readiness.

Although I encountered a blocker during replication appliance registration, I successfully completed infrastructure deployment, discovery, assessment and multiple technical remediation activities.

I also developed a stronger understanding of how to investigate unfamiliar errors, interpret technical documentation, analyze logs and make informed engineering decisions.

With my background in Homeland Security Management and my growing focus on cloud engineering and cybersecurity, I am particularly interested in building secure, resilient infrastructure that supports business continuity.

---

**Pablo Molina**  
Cloud Engineering | Cloud Security | Infrastructure as Code | Business Continuity & Resilience
