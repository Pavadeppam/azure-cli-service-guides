# Azure Windows Virtual Machines Management

## Overview
This document covers creating, managing, and maintaining Windows Virtual Machines in Azure using Azure CLI.

## Prerequisites
- Azure CLI installed and logged in
- Resource group created
- Appropriate permissions for VM operations

## Basic VM Operations

### Create Windows VM
```bash
# Create basic Windows VM
az vm create \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --image Win2022Datacenter \
  --admin-username azureuser \
  --admin-password MyPassword123! \
  --size Standard_B2s

# Create with SSH key (for Windows with OpenSSH)
az vm create \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --image Win2022Datacenter \
  --admin-username azureuser \
  --generate-ssh-keys \
  --size Standard_B2s
```

### Advanced VM Creation
```bash
# Create VM with custom configuration
az vm create \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --image Win2022Datacenter \
  --admin-username azureuser \
  --admin-password MyPassword123! \
  --size Standard_D2s_v3 \
  --storage-sku Premium_LRS \
  --os-disk-size-gb 128 \
  --data-disk-sizes-gb 64 128 \
  --vnet-name myVNet \
  --subnet mySubnet \
  --nsg myNetworkSecurityGroup \
  --public-ip-address myPublicIP \
  --tags environment=production owner=admin
```

### List Available Images
```bash
# List Windows Server images
az vm image list --publisher MicrosoftWindowsServer --all --output table

# List Windows 11 images
az vm image list --publisher MicrosoftWindowsDesktop --all --output table

# Search for specific Windows version
az vm image list --offer WindowsServer --publisher MicrosoftWindowsServer --sku 2022-Datacenter --all
```

## VM Management

### Start/Stop/Restart VM
```bash
# Start VM
az vm start --resource-group myResourceGroup --name myWindowsVM

# Stop VM (deallocate)
az vm deallocate --resource-group myResourceGroup --name myWindowsVM

# Stop VM (shutdown only)
az vm stop --resource-group myResourceGroup --name myWindowsVM

# Restart VM
az vm restart --resource-group myResourceGroup --name myWindowsVM
```

### VM Information
```bash
# Show VM details
az vm show --resource-group myResourceGroup --name myWindowsVM

# Get VM status
az vm get-instance-view --resource-group myResourceGroup --name myWindowsVM

# List all VMs in resource group
az vm list --resource-group myResourceGroup --output table

# Show VM sizes available in location
az vm list-sizes --location eastus --output table
```

### Resize VM
```bash
# List available sizes for existing VM
az vm list-vm-resize-options --resource-group myResourceGroup --name myWindowsVM --output table

# Resize VM
az vm resize --resource-group myResourceGroup --name myWindowsVM --size Standard_D4s_v3
```

## Disk Management

### OS Disk Operations
```bash
# Resize OS disk
az disk update --resource-group myResourceGroup --name myWindowsVM_OsDisk_1 --size-gb 256

# Change OS disk type
az vm update --resource-group myResourceGroup --name myWindowsVM --os-disk-type Premium_LRS
```

### Data Disk Operations
```bash
# Attach new data disk
az vm disk attach \
  --resource-group myResourceGroup \
  --vm-name myWindowsVM \
  --name myDataDisk \
  --new \
  --size-gb 64 \
  --sku Premium_LRS

# Attach existing disk
az vm disk attach \
  --resource-group myResourceGroup \
  --vm-name myWindowsVM \
  --name existingDataDisk

# Detach data disk
az vm disk detach \
  --resource-group myResourceGroup \
  --vm-name myWindowsVM \
  --name myDataDisk

# List attached disks
az vm show --resource-group myResourceGroup --name myWindowsVM --query storageProfile.dataDisks
```

## Networking

### Network Security Groups
```bash
# Create NSG rule for RDP
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myWindowsVMNSG \
  --name AllowRDP \
  --protocol Tcp \
  --priority 1000 \
  --destination-port-range 3389 \
  --access Allow

# Create NSG rule for HTTP
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myWindowsVMNSG \
  --name AllowHTTP \
  --protocol Tcp \
  --priority 1001 \
  --destination-port-range 80 \
  --access Allow

# Create NSG rule for HTTPS
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myWindowsVMNSG \
  --name AllowHTTPS \
  --protocol Tcp \
  --priority 1002 \
  --destination-port-range 443 \
  --access Allow
```

### Public IP Management
```bash
# Create static public IP
az network public-ip create \
  --resource-group myResourceGroup \
  --name myWindowsVMPublicIP \
  --allocation-method Static \
  --sku Standard

# Associate public IP with VM
az network nic ip-config update \
  --resource-group myResourceGroup \
  --nic-name myWindowsVMVMNic \
  --name ipconfigmyWindowsVM \
  --public-ip-address myWindowsVMPublicIP

# Get public IP address
az vm show --resource-group myResourceGroup --name myWindowsVM --show-details --query publicIps
```

## Remote Access

### RDP Connection
```bash
# Get RDP connection info
az vm show --resource-group myResourceGroup --name myWindowsVM --show-details --query publicIps

# Download RDP file
az vm show --resource-group myResourceGroup --name myWindowsVM --show-details --query fqdns

# Reset admin password
az vm user update \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --username azureuser \
  --password NewPassword123!
```

### Enable Remote Desktop
```bash
# Enable RDP via VM extension
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myWindowsVM \
  --name RDPSettings \
  --publisher Microsoft.Windows.Azure.Extensions \
  --version 1.0 \
  --settings '{"UserName":"azureuser"}'
```

## VM Extensions

### Install IIS Web Server
```bash
# Install IIS using Custom Script Extension
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myWindowsVM \
  --name CustomScriptExtension \
  --publisher Microsoft.Compute \
  --settings '{"commandToExecute":"powershell Add-WindowsFeature Web-Server; powershell Add-Content -Path \"C:\\inetpub\\wwwroot\\Default.htm\" -Value $($env:computername)"}'
```

### Install Antimalware
```bash
# Install Microsoft Antimalware
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myWindowsVM \
  --name IaaSAntimalware \
  --publisher Microsoft.Azure.Security \
  --settings '{"AntimalwareEnabled": true, "RealtimeProtectionEnabled": true, "ScheduledScanSettings": {"isEnabled": true, "day": 7, "time": 120, "scanType": "Quick"}}'
```

### Monitoring Agent
```bash
# Install Azure Monitor Agent
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myWindowsVM \
  --name AzureMonitorWindowsAgent \
  --publisher Microsoft.Azure.Monitor \
  --enable-auto-upgrade true
```

## Backup and Recovery

### Enable Backup
```bash
# Create Recovery Services vault
az backup vault create \
  --resource-group myResourceGroup \
  --name myRecoveryServicesVault \
  --location eastus

# Enable backup for VM
az backup protection enable-for-vm \
  --resource-group myResourceGroup \
  --vault-name myRecoveryServicesVault \
  --vm myWindowsVM \
  --policy-name DefaultPolicy
```

### Backup Operations
```bash
# Trigger on-demand backup
az backup protection backup-now \
  --resource-group myResourceGroup \
  --vault-name myRecoveryServicesVault \
  --container-name myWindowsVM \
  --item-name myWindowsVM

# List recovery points
az backup recoverypoint list \
  --resource-group myResourceGroup \
  --vault-name myRecoveryServicesVault \
  --container-name myWindowsVM \
  --item-name myWindowsVM
```

## Snapshots and Images

### Create Snapshot
```bash
# Create snapshot of OS disk
az snapshot create \
  --resource-group myResourceGroup \
  --name myWindowsVM-snapshot \
  --source myWindowsVM_OsDisk_1

# Create VM from snapshot
az disk create \
  --resource-group myResourceGroup \
  --name myNewDisk \
  --source myWindowsVM-snapshot

az vm create \
  --resource-group myResourceGroup \
  --name myNewWindowsVM \
  --attach-os-disk myNewDisk \
  --os-type Windows
```

### Create Custom Image
```bash
# Generalize VM (run inside VM first: sysprep /generalize /oobe /shutdown)
az vm deallocate --resource-group myResourceGroup --name myWindowsVM
az vm generalize --resource-group myResourceGroup --name myWindowsVM

# Create image
az image create \
  --resource-group myResourceGroup \
  --name myWindowsImage \
  --source myWindowsVM

# Create VM from custom image
az vm create \
  --resource-group myResourceGroup \
  --name myNewWindowsVM \
  --image myWindowsImage \
  --admin-username azureuser \
  --admin-password MyPassword123!
```

## Automation and Scaling

### VM Scale Sets
```bash
# Create VM Scale Set
az vmss create \
  --resource-group myResourceGroup \
  --name myWindowsVMSS \
  --image Win2022Datacenter \
  --upgrade-policy-mode automatic \
  --admin-username azureuser \
  --admin-password MyPassword123! \
  --instance-count 2 \
  --vm-sku Standard_B2s

# Scale out
az vmss scale --resource-group myResourceGroup --name myWindowsVMSS --new-capacity 5

# Scale in
az vmss scale --resource-group myResourceGroup --name myWindowsVMSS --new-capacity 2
```

### Auto-shutdown
```bash
# Enable auto-shutdown
az vm auto-shutdown \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --time 1900 \
  --email user@example.com
```

## Monitoring and Diagnostics

### Boot Diagnostics
```bash
# Enable boot diagnostics
az vm boot-diagnostics enable \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --storage https://mystorageaccount.blob.core.windows.net/

# Get boot diagnostics
az vm boot-diagnostics get-boot-log \
  --resource-group myResourceGroup \
  --name myWindowsVM
```

### Performance Monitoring
```bash
# Get VM metrics
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myWindowsVM \
  --metric "Percentage CPU" \
  --start-time 2023-01-01T00:00:00Z \
  --end-time 2023-01-02T00:00:00Z
```

## Troubleshooting

### Common Issues
```bash
# Check VM status
az vm get-instance-view --resource-group myResourceGroup --name myWindowsVM --query instanceView.statuses

# Run command on VM
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --command-id RunPowerShellScript \
  --scripts "Get-Service | Where-Object {$_.Status -eq 'Running'}"

# Reset network interface
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --command-id RunPowerShellScript \
  --scripts "netsh int ip reset"
```

### Serial Console Access
```bash
# Enable serial console (requires boot diagnostics)
az vm boot-diagnostics enable \
  --resource-group myResourceGroup \
  --name myWindowsVM

# Access via Azure portal or use:
az serial-console connect --resource-group myResourceGroup --name myWindowsVM
```

## Cost Optimization

### Reserved Instances
```bash
# List available reserved instance offerings
az reservations catalog show --reserved-resource-type VirtualMachines --location eastus

# Purchase reserved instance (via portal or PowerShell)
```

### Spot Instances
```bash
# Create spot instance VM
az vm create \
  --resource-group myResourceGroup \
  --name mySpotWindowsVM \
  --image Win2022Datacenter \
  --admin-username azureuser \
  --admin-password MyPassword123! \
  --size Standard_B2s \
  --priority Spot \
  --max-price 0.05 \
  --eviction-policy Deallocate
```

## Examples

### Complete Windows VM Setup
```bash
#!/bin/bash
# Complete Windows VM deployment script

RG_NAME="myapp-vm-rg"
VM_NAME="mywindows-vm"
LOCATION="eastus"
ADMIN_USER="azureuser"
ADMIN_PASS="MySecurePassword123!"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create VM with all components
az vm create \
  --resource-group $RG_NAME \
  --name $VM_NAME \
  --image Win2022Datacenter \
  --admin-username $ADMIN_USER \
  --admin-password $ADMIN_PASS \
  --size Standard_D2s_v3 \
  --storage-sku Premium_LRS \
  --os-disk-size-gb 128 \
  --data-disk-sizes-gb 64 \
  --vnet-name "${VM_NAME}-vnet" \
  --subnet default \
  --nsg "${VM_NAME}-nsg" \
  --public-ip-address "${VM_NAME}-pip" \
  --tags environment=production application=webserver

# Configure NSG for web server
az network nsg rule create \
  --resource-group $RG_NAME \
  --nsg-name "${VM_NAME}-nsg" \
  --name AllowHTTP \
  --protocol Tcp \
  --priority 1001 \
  --destination-port-range 80 \
  --access Allow

# Install IIS
az vm extension set \
  --resource-group $RG_NAME \
  --vm-name $VM_NAME \
  --name CustomScriptExtension \
  --publisher Microsoft.Compute \
  --settings '{"commandToExecute":"powershell Add-WindowsFeature Web-Server"}'

# Get connection info
echo "VM created successfully!"
echo "Public IP: $(az vm show --resource-group $RG_NAME --name $VM_NAME --show-details --query publicIps -o tsv)"
echo "RDP: Use username '$ADMIN_USER' and the password you provided"
```
