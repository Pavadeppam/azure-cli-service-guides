# Azure Resources NFR (Non-Functional Requirements) Checking Guide

## Overview
This document maps Azure resources to digital pillars for Non-Functional Requirements validation. Each resource is analyzed against the six key digital pillars to ensure enterprise-grade deployment standards.

## Digital Pillars Definition

### 1. High Availability (HA)
Ensures services remain operational with minimal downtime through redundancy and fault tolerance.

### 2. Scaling/Autoscaling
Ability to handle varying workloads by automatically or manually adjusting resources.

### 3. Disaster Recovery/Recovery Time Objective (DR/RTO)
Capability to recover from failures with defined recovery time and point objectives.

### 4. Resiliency
System's ability to handle and recover from failures gracefully.

### 5. Security
Protection of data, applications, and infrastructure from threats and unauthorized access.

### 6. Logging and Monitoring
Comprehensive observability for performance tracking, troubleshooting, and compliance.

---

## Resource Groups

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Multi-region deployment | `az group list --query "[].location"` | Deploy across multiple regions |
| **Scaling/Autoscaling** | Resource organization | `az resource list --resource-group {rg}` | Logical grouping for scaling units |
| **DR/RTO** | Backup policies | `az backup policy list --resource-group {rg}` | RTO < 4 hours, RPO < 1 hour |
| **Resiliency** | Resource locks | `az lock list --resource-group {rg}` | Critical resources protected |
| **Security** | RBAC assignments | `az role assignment list --resource-group {rg}` | Least privilege access |
| **Logging** | Activity logs | `az monitor activity-log list --resource-group {rg}` | 90+ days retention |

### Validation Commands
```bash
# Check HA - Multi-region distribution
az group list --query "[].{Name:name,Location:location}" --output table

# Check Security - RBAC assignments
az role assignment list --resource-group myResourceGroup --output table

# Check Resiliency - Resource locks
az lock list --resource-group myResourceGroup --output table

# Check Logging - Activity logs configuration
az monitor log-analytics workspace list --resource-group myResourceGroup
```

---

## Windows Virtual Machines

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Availability Sets/Zones | `az vm show --query availabilitySet` | 99.95% SLA with Availability Sets |
| **Scaling/Autoscaling** | VM Scale Sets | `az vmss list --resource-group {rg}` | Auto-scale based on CPU/memory |
| **DR/RTO** | Backup configuration | `az backup protection show --vault-name {vault}` | Daily backups, RTO < 2 hours |
| **Resiliency** | Health monitoring | `az vm get-instance-view --query instanceView.statuses` | Automatic health checks |
| **Security** | Disk encryption | `az vm encryption show` | ADE enabled for OS/data disks |
| **Logging** | Boot diagnostics | `az vm boot-diagnostics get-boot-log` | Enabled for troubleshooting |

### Validation Commands
```bash
# Check HA - Availability configuration
az vm show --resource-group myResourceGroup --name myVM --query "{AvailabilitySet:availabilitySet,Zones:zones}"

# Check Security - Disk encryption status
az vm encryption show --resource-group myResourceGroup --name myVM

# Check DR - Backup status
az backup protection show --resource-group myResourceGroup --vault-name myVault --container-name myVM --item-name myVM

# Check Logging - Boot diagnostics
az vm boot-diagnostics enable --resource-group myResourceGroup --name myVM
```

---

## Linux Virtual Machines

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Load balancer integration | `az network lb list` | Multi-VM deployment with LB |
| **Scaling/Autoscaling** | VMSS configuration | `az vmss show --query upgradePolicy` | Rolling updates enabled |
| **DR/RTO** | Snapshot policies | `az snapshot list --resource-group {rg}` | Automated daily snapshots |
| **Resiliency** | Health probes | `az network lb probe list` | Application-level health checks |
| **Security** | SSH key management | `az vm user show` | Key-based authentication only |
| **Logging** | System logs | `az monitor diagnostic-settings list` | Centralized logging enabled |

### Validation Commands
```bash
# Check HA - Load balancer configuration
az network lb show --resource-group myResourceGroup --name myLoadBalancer --query "{BackendPools:backendAddressPools,HealthProbes:probes}"

# Check Scaling - VMSS configuration
az vmss show --resource-group myResourceGroup --name myVMSS --query "{Capacity:sku.capacity,UpgradePolicy:upgradePolicy}"

# Check Security - SSH configuration
az vm run-command invoke --resource-group myResourceGroup --name myVM --command-id RunShellScript --scripts "sudo sshd -T | grep -i passwordauth"

# Check Logging - Diagnostic settings
az monitor diagnostic-settings list --resource /subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Compute/virtualMachines/{vm}
```

---

## Azure Kubernetes Service (AKS)

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Multi-zone deployment | `az aks show --query agentPoolProfiles[].availabilityZones` | Nodes across 3 AZs |
| **Scaling/Autoscaling** | Cluster autoscaler | `az aks show --query agentPoolProfiles[].enableAutoScaling` | HPA and VPA enabled |
| **DR/RTO** | Backup strategy | `az aks show --query addonProfiles` | Velero backup configured |
| **Resiliency** | Node pool diversity | `az aks nodepool list` | Multiple node pools |
| **Security** | RBAC integration | `az aks show --query enableRbac` | Azure AD + Kubernetes RBAC |
| **Logging** | Container insights | `az aks show --query addonProfiles.omsAgent` | Full observability stack |

### Validation Commands
```bash
# Check HA - Multi-zone configuration
az aks show --resource-group myResourceGroup --name myAKS --query "agentPoolProfiles[].{Name:name,Zones:availabilityZones,Count:count}"

# Check Scaling - Autoscaler configuration
az aks show --resource-group myResourceGroup --name myAKS --query "agentPoolProfiles[].{Name:name,AutoScale:enableAutoScaling,MinCount:minCount,MaxCount:maxCount}"

# Check Security - RBAC and AAD integration
az aks show --resource-group myResourceGroup --name myAKS --query "{RBAC:enableRbac,AAD:aadProfile.managed}"

# Check Logging - Monitoring addon
az aks show --resource-group myResourceGroup --name myAKS --query "addonProfiles.omsAgent.enabled"
```

---

## Blob Storage

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Replication type | `az storage account show --query sku.name` | GRS/RA-GRS for critical data |
| **Scaling/Autoscaling** | Performance tiers | `az storage account show --query accessTier` | Auto-tiering policies |
| **DR/RTO** | Cross-region replication | `az storage account show --query geoReplicationStats` | RPO < 15 minutes |
| **Resiliency** | Soft delete | `az storage account blob-service-properties show` | 30+ days retention |
| **Security** | Encryption at rest | `az storage account show --query encryption` | Customer-managed keys |
| **Logging** | Analytics logging | `az storage logging show` | All operations logged |

### Validation Commands
```bash
# Check HA - Replication configuration
az storage account show --name mystorageaccount --resource-group myResourceGroup --query "{Replication:sku.name,Location:location,SecondaryLocation:secondaryLocation}"

# Check DR - Geo-replication status
az storage account show --name mystorageaccount --resource-group myResourceGroup --query "geoReplicationStats"

# Check Security - Encryption configuration
az storage account show --name mystorageaccount --resource-group myResourceGroup --query "encryption"

# Check Resiliency - Soft delete configuration
az storage account blob-service-properties show --account-name mystorageaccount --query "deleteRetentionPolicy"
```

---

## File Storage

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Premium tier | `az storage share show --query accessTier` | Premium for critical workloads |
| **Scaling/Autoscaling** | Share quotas | `az storage share show --query quota` | Dynamic quota management |
| **DR/RTO** | Share snapshots | `az storage share list --include snapshots` | Automated snapshot schedule |
| **Resiliency** | Backup integration | `az backup protection show` | Azure Backup enabled |
| **Security** | SMB encryption | `az storage account show --query encryption` | SMB 3.0+ with encryption |
| **Logging** | Access logging | `az storage logging show --services f` | File access audit trail |

### Validation Commands
```bash
# Check HA - Premium tier configuration
az storage share show --name myfileshare --account-name mystorageaccount --query "{AccessTier:accessTier,Quota:quota}"

# Check DR - Snapshot configuration
az storage share list --account-name mystorageaccount --include snapshots --query "[?snapshot].{Name:name,Snapshot:snapshot}"

# Check Security - Encryption in transit
az storage account show --name mystorageaccount --resource-group myResourceGroup --query "supportsHttpsTrafficOnly"

# Check Logging - File service logging
az storage logging show --account-name mystorageaccount --services f
```

---

## Function Apps

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Multi-region deployment | `az functionapp list --query "[].location"` | Active-active across regions |
| **Scaling/Autoscaling** | Consumption plan | `az functionapp show --query kind` | Event-driven scaling |
| **DR/RTO** | Deployment slots | `az functionapp deployment slot list` | Blue-green deployments |
| **Resiliency** | Retry policies | `az functionapp config show` | Exponential backoff |
| **Security** | Managed identity | `az functionapp identity show` | MSI for resource access |
| **Logging** | Application Insights | `az functionapp config appsettings list` | Full telemetry enabled |

### Validation Commands
```bash
# Check HA - Regional distribution
az functionapp list --resource-group myResourceGroup --query "[].{Name:name,Location:location,State:state}"

# Check Scaling - Plan configuration
az functionapp show --resource-group myResourceGroup --name myFunctionApp --query "{Kind:kind,Plan:serverFarmId}"

# Check Security - Managed identity
az functionapp identity show --resource-group myResourceGroup --name myFunctionApp

# Check Logging - Application Insights integration
az functionapp config appsettings list --resource-group myResourceGroup --name myFunctionApp --query "[?name=='APPINSIGHTS_INSTRUMENTATIONKEY']"
```

---

## Logic Apps

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | ISE deployment | `az logic workflow show --query integrationServiceEnvironment` | Dedicated environment |
| **Scaling/Autoscaling** | Workflow concurrency | `az logic workflow show --query definition.actions` | Parallel execution |
| **DR/RTO** | Workflow versioning | `az logic workflow run list` | Version control enabled |
| **Resiliency** | Error handling | `az logic workflow show --query definition` | Retry and catch blocks |
| **Security** | Connector security | `az logic workflow show --query parameters` | Secure parameter handling |
| **Logging** | Run history | `az logic workflow run list` | Complete audit trail |

### Validation Commands
```bash
# Check HA - ISE configuration
az logic workflow show --resource-group myResourceGroup --name myLogicApp --query "integrationServiceEnvironment"

# Check Resiliency - Error handling configuration
az logic workflow show --resource-group myResourceGroup --name myLogicApp --query "definition.actions"

# Check Security - Parameter configuration
az logic workflow show --resource-group myResourceGroup --name myLogicApp --query "parameters"

# Check Logging - Run history retention
az logic workflow run list --resource-group myResourceGroup --workflow-name myLogicApp --top 10
```

---

## Virtual Networks & Networking

### NFR Properties Mapping

| Digital Pillar | Property | Azure CLI Verification | NFR Requirement |
|---|---|---|---|
| **High Availability** | Multi-AZ subnets | `az network vnet subnet list` | Subnets across AZs |
| **Scaling/Autoscaling** | Address space | `az network vnet show --query addressSpace` | Sufficient IP ranges |
| **DR/RTO** | VNet peering | `az network vnet peering list` | Cross-region connectivity |
| **Resiliency** | NSG rules | `az network nsg rule list` | Defense in depth |
| **Security** | Private endpoints | `az network private-endpoint list` | Private connectivity |
| **Logging** | Flow logs | `az network watcher flow-log list` | Network traffic analysis |

### Validation Commands
```bash
# Check HA - Subnet distribution
az network vnet subnet list --resource-group myResourceGroup --vnet-name myVNet --query "[].{Name:name,AddressPrefix:addressPrefix,AvailabilityZone:availabilityZone}"

# Check Security - NSG configuration
az network nsg list --resource-group myResourceGroup --query "[].{Name:name,Rules:length(securityRules)}"

# Check Resiliency - Private endpoint configuration
az network private-endpoint list --resource-group myResourceGroup --query "[].{Name:name,State:privateLinkServiceConnections[0].privateLinkServiceConnectionState.status}"

# Check Logging - Flow logs status
az network watcher flow-log list --location eastus --query "[].{Name:name,Enabled:enabled}"
```

---

## NFR Validation Checklist

### Pre-Deployment Checklist
```bash
#!/bin/bash
# NFR Validation Script

echo "=== NFR Validation Report ==="
echo "Timestamp: $(date)"
echo ""

# High Availability Check
echo "1. HIGH AVAILABILITY"
echo "- Checking multi-zone deployment..."
az vm list --query "[?zones].{Name:name,Zones:zones}" --output table

# Scaling Check  
echo "2. SCALING/AUTOSCALING"
echo "- Checking autoscale configurations..."
az monitor autoscale list --query "[].{Name:name,Enabled:enabled}" --output table

# DR/RTO Check
echo "3. DISASTER RECOVERY"
echo "- Checking backup configurations..."
az backup vault list --query "[].{Name:name,Location:location}" --output table

# Security Check
echo "4. SECURITY"
echo "- Checking encryption status..."
az vm encryption show --resource-group myRG --name myVM --query "disks[].{Name:name,EncryptionEnabled:statuses[0].displayStatus}"

# Logging Check
echo "5. LOGGING & MONITORING"
echo "- Checking diagnostic settings..."
az monitor diagnostic-settings list --resource-type Microsoft.Compute/virtualMachines --query "[].{Name:name,Enabled:length(logs[?enabled])}"
```

### NFR Compliance Matrix

| Resource Type | HA | Scaling | DR/RTO | Resiliency | Security | Logging |
|---|---|---|---|---|---|---|
| Resource Groups | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Windows VMs | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Linux VMs | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| AKS | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Blob Storage | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| File Storage | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Function Apps | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Logic Apps | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Networking | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

### SLA Requirements Summary

| Digital Pillar | Target SLA | Measurement |
|---|---|---|
| High Availability | 99.95% | Uptime percentage |
| Scaling | < 5 min | Scale-out response time |
| DR/RTO | RTO < 4h, RPO < 1h | Recovery metrics |
| Resiliency | 99.9% | Fault tolerance |
| Security | Zero breaches | Security incidents |
| Logging | 99.9% | Log availability |

---

## Conclusion

This NFR checking guide ensures that all Azure resources meet enterprise-grade non-functional requirements across the six digital pillars. Regular validation using the provided CLI commands helps maintain compliance and operational excellence.
