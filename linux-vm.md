# Azure Linux Virtual Machines Management

## Overview
This document covers creating, managing, and maintaining Linux Virtual Machines in Azure using Azure CLI.

## Prerequisites
- Azure CLI installed and logged in
- Resource group created
- Appropriate permissions for VM operations

## Basic VM Operations

### Create Linux VM
```bash
# Create basic Ubuntu VM with SSH key
az vm create \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --size Standard_B2s

# Create with password authentication
az vm create \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --admin-password MyPassword123! \
  --authentication-type password \
  --size Standard_B2s
```

### Advanced VM Creation
```bash
# Create VM with custom configuration
az vm create \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --ssh-key-values ~/.ssh/id_rsa.pub \
  --size Standard_D2s_v3 \
  --storage-sku Premium_LRS \
  --os-disk-size-gb 64 \
  --data-disk-sizes-gb 32 64 \
  --vnet-name myVNet \
  --subnet mySubnet \
  --nsg myNetworkSecurityGroup \
  --public-ip-address myPublicIP \
  --custom-data cloud-init.txt \
  --tags environment=production owner=admin
```

### List Available Images
```bash
# List popular Linux images
az vm image list --output table

# List Ubuntu images
az vm image list --publisher Canonical --all --output table

# List Red Hat images
az vm image list --publisher RedHat --all --output table

# List CentOS images
az vm image list --publisher OpenLogic --all --output table

# Search for specific distribution
az vm image list --offer UbuntuServer --publisher Canonical --sku 22_04-lts-gen2 --all
```

## VM Management

### Start/Stop/Restart VM
```bash
# Start VM
az vm start --resource-group myResourceGroup --name myLinuxVM

# Stop VM (deallocate)
az vm deallocate --resource-group myResourceGroup --name myLinuxVM

# Stop VM (shutdown only)
az vm stop --resource-group myResourceGroup --name myLinuxVM

# Restart VM
az vm restart --resource-group myResourceGroup --name myLinuxVM
```

### VM Information
```bash
# Show VM details
az vm show --resource-group myResourceGroup --name myLinuxVM

# Get VM status
az vm get-instance-view --resource-group myResourceGroup --name myLinuxVM

# List all VMs in resource group
az vm list --resource-group myResourceGroup --output table

# Show VM sizes available in location
az vm list-sizes --location eastus --output table
```

### Resize VM
```bash
# List available sizes for existing VM
az vm list-vm-resize-options --resource-group myResourceGroup --name myLinuxVM --output table

# Resize VM
az vm resize --resource-group myResourceGroup --name myLinuxVM --size Standard_D4s_v3
```

## Disk Management

### OS Disk Operations
```bash
# Resize OS disk
az disk update --resource-group myResourceGroup --name myLinuxVM_OsDisk_1 --size-gb 128

# Change OS disk type
az vm update --resource-group myResourceGroup --name myLinuxVM --os-disk-type Premium_LRS
```

### Data Disk Operations
```bash
# Attach new data disk
az vm disk attach \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name myDataDisk \
  --new \
  --size-gb 64 \
  --sku Premium_LRS

# Attach existing disk
az vm disk attach \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name existingDataDisk

# Detach data disk
az vm disk detach \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name myDataDisk

# List attached disks
az vm show --resource-group myResourceGroup --name myLinuxVM --query storageProfile.dataDisks
```

## Networking

### Network Security Groups
```bash
# Create NSG rule for SSH
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myLinuxVMNSG \
  --name AllowSSH \
  --protocol Tcp \
  --priority 1000 \
  --destination-port-range 22 \
  --access Allow

# Create NSG rule for HTTP
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myLinuxVMNSG \
  --name AllowHTTP \
  --protocol Tcp \
  --priority 1001 \
  --destination-port-range 80 \
  --access Allow

# Create NSG rule for HTTPS
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myLinuxVMNSG \
  --name AllowHTTPS \
  --protocol Tcp \
  --priority 1002 \
  --destination-port-range 443 \
  --access Allow

# Create custom port rule
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myLinuxVMNSG \
  --name AllowCustomApp \
  --protocol Tcp \
  --priority 1003 \
  --destination-port-range 8080 \
  --access Allow
```

### Public IP Management
```bash
# Create static public IP
az network public-ip create \
  --resource-group myResourceGroup \
  --name myLinuxVMPublicIP \
  --allocation-method Static \
  --sku Standard

# Associate public IP with VM
az network nic ip-config update \
  --resource-group myResourceGroup \
  --nic-name myLinuxVMVMNic \
  --name ipconfigmyLinuxVM \
  --public-ip-address myLinuxVMPublicIP

# Get public IP address
az vm show --resource-group myResourceGroup --name myLinuxVM --show-details --query publicIps
```

## SSH Access and User Management

### SSH Connection
```bash
# Get SSH connection command
az vm show --resource-group myResourceGroup --name myLinuxVM --show-details --query publicIps

# SSH to VM (if using SSH keys)
ssh azureuser@<public-ip>

# SSH with specific key
ssh -i ~/.ssh/id_rsa azureuser@<public-ip>
```

### User Management
```bash
# Add new user with SSH key
az vm user update \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --username newuser \
  --ssh-key-value "ssh-rsa AAAAB3NzaC1yc2E..."

# Reset user password
az vm user update \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --username azureuser \
  --password NewPassword123!

# Delete user
az vm user delete \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --username olduser
```

## VM Extensions

### Install Docker
```bash
# Install Docker using Custom Script Extension
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name CustomScript \
  --publisher Microsoft.Azure.Extensions \
  --settings '{"fileUris":["https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/docker-simple-on-ubuntu/scripts/docker-setup-ubuntu.sh"],"commandToExecute":"sh docker-setup-ubuntu.sh"}'
```

### Install NGINX
```bash
# Install NGINX web server
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name CustomScript \
  --publisher Microsoft.Azure.Extensions \
  --settings '{"commandToExecute":"apt-get update && apt-get install -y nginx && systemctl start nginx && systemctl enable nginx"}'
```

### Azure Monitor Agent
```bash
# Install Azure Monitor Agent
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name AzureMonitorLinuxAgent \
  --publisher Microsoft.Azure.Monitor \
  --enable-auto-upgrade true
```

### Cloud-init Configuration
```bash
# Create cloud-init file
cat > cloud-init.txt << 'EOF'
#cloud-config
package_upgrade: true
packages:
  - nginx
  - docker.io
  - git
  - curl

runcmd:
  - systemctl start nginx
  - systemctl enable nginx
  - systemctl start docker
  - systemctl enable docker
  - usermod -aG docker azureuser
  - echo "<h1>Welcome to Azure Linux VM</h1>" > /var/www/html/index.html

write_files:
  - path: /etc/nginx/sites-available/default
    content: |
      server {
          listen 80 default_server;
          root /var/www/html;
          index index.html;
          server_name _;
          location / {
              try_files $uri $uri/ =404;
          }
      }
EOF

# Create VM with cloud-init
az vm create \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --custom-data cloud-init.txt
```

## Container Integration

### Docker Operations
```bash
# Run command to install Docker
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --command-id RunShellScript \
  --scripts "curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh && usermod -aG docker azureuser"

# Deploy container via run-command
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --command-id RunShellScript \
  --scripts "docker run -d -p 80:80 nginx:latest"
```

### Azure Container Instance Integration
```bash
# Create container instance from VM
az container create \
  --resource-group myResourceGroup \
  --name mycontainer \
  --image nginx \
  --dns-name-label myapp-$(date +%s) \
  --ports 80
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
  --vm myLinuxVM \
  --policy-name DefaultPolicy
```

### Backup Operations
```bash
# Trigger on-demand backup
az backup protection backup-now \
  --resource-group myResourceGroup \
  --vault-name myRecoveryServicesVault \
  --container-name myLinuxVM \
  --item-name myLinuxVM

# List recovery points
az backup recoverypoint list \
  --resource-group myResourceGroup \
  --vault-name myRecoveryServicesVault \
  --container-name myLinuxVM \
  --item-name myLinuxVM
```

## Snapshots and Images

### Create Snapshot
```bash
# Create snapshot of OS disk
az snapshot create \
  --resource-group myResourceGroup \
  --name myLinuxVM-snapshot \
  --source myLinuxVM_OsDisk_1

# Create VM from snapshot
az disk create \
  --resource-group myResourceGroup \
  --name myNewDisk \
  --source myLinuxVM-snapshot

az vm create \
  --resource-group myResourceGroup \
  --name myNewLinuxVM \
  --attach-os-disk myNewDisk \
  --os-type Linux
```

### Create Custom Image
```bash
# Prepare VM for imaging (run on VM)
# sudo waagent -deprovision+user -force

# Deallocate and generalize VM
az vm deallocate --resource-group myResourceGroup --name myLinuxVM
az vm generalize --resource-group myResourceGroup --name myLinuxVM

# Create image
az image create \
  --resource-group myResourceGroup \
  --name myLinuxImage \
  --source myLinuxVM

# Create VM from custom image
az vm create \
  --resource-group myResourceGroup \
  --name myNewLinuxVM \
  --image myLinuxImage \
  --admin-username azureuser \
  --generate-ssh-keys
```

## Automation and Scaling

### VM Scale Sets
```bash
# Create VM Scale Set
az vmss create \
  --resource-group myResourceGroup \
  --name myLinuxVMSS \
  --image Ubuntu2204 \
  --upgrade-policy-mode automatic \
  --admin-username azureuser \
  --generate-ssh-keys \
  --instance-count 2 \
  --vm-sku Standard_B2s \
  --load-balancer myLoadBalancer

# Scale out
az vmss scale --resource-group myResourceGroup --name myLinuxVMSS --new-capacity 5

# Scale in
az vmss scale --resource-group myResourceGroup --name myLinuxVMSS --new-capacity 2

# Update instances
az vmss update-instances \
  --resource-group myResourceGroup \
  --name myLinuxVMSS \
  --instance-ids "*"
```

### Auto-scaling
```bash
# Create autoscale profile
az monitor autoscale create \
  --resource-group myResourceGroup \
  --resource myLinuxVMSS \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name myAutoscaleProfile \
  --min-count 2 \
  --max-count 10 \
  --count 2

# Add scale-out rule
az monitor autoscale rule create \
  --resource-group myResourceGroup \
  --autoscale-name myAutoscaleProfile \
  --condition "Percentage CPU > 70 avg 5m" \
  --scale out 1

# Add scale-in rule
az monitor autoscale rule create \
  --resource-group myResourceGroup \
  --autoscale-name myAutoscaleProfile \
  --condition "Percentage CPU < 30 avg 5m" \
  --scale in 1
```

## Monitoring and Diagnostics

### Boot Diagnostics
```bash
# Enable boot diagnostics
az vm boot-diagnostics enable \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --storage https://mystorageaccount.blob.core.windows.net/

# Get boot diagnostics
az vm boot-diagnostics get-boot-log \
  --resource-group myResourceGroup \
  --name myLinuxVM
```

### Performance Monitoring
```bash
# Get VM metrics
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myLinuxVM \
  --metric "Percentage CPU" \
  --start-time 2023-01-01T00:00:00Z \
  --end-time 2023-01-02T00:00:00Z

# Install performance counters
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name LinuxDiagnostic \
  --publisher Microsoft.Azure.Diagnostics \
  --settings '{"ladCfg":{"diagnosticMonitorConfiguration":{"performanceCounters":{"performanceCounterConfiguration":[{"class":"processor","counter":"percentprocessortime","counterSpecifier":"/builtin/processor/percentprocessortime"}]}}}}'
```

## Security

### Azure Security Center
```bash
# Install security agent
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myLinuxVM \
  --name AzureSecurityLinuxAgent \
  --publisher Microsoft.Azure.Security.Monitoring \
  --settings '{"enableGenevaUpload":true}'
```

### Disk Encryption
```bash
# Create Key Vault for encryption keys
az keyvault create \
  --resource-group myResourceGroup \
  --name myKeyVault \
  --location eastus \
  --enabled-for-disk-encryption

# Enable disk encryption
az vm encryption enable \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --disk-encryption-keyvault myKeyVault \
  --volume-type ALL

# Check encryption status
az vm encryption show --resource-group myResourceGroup --name myLinuxVM
```

## Troubleshooting

### Common Issues
```bash
# Check VM status
az vm get-instance-view --resource-group myResourceGroup --name myLinuxVM --query instanceView.statuses

# Run command on VM
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --command-id RunShellScript \
  --scripts "ps aux | head -20"

# Check system logs
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --command-id RunShellScript \
  --scripts "journalctl -n 50"

# Network troubleshooting
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --command-id RunShellScript \
  --scripts "netstat -tlnp"
```

### Serial Console Access
```bash
# Enable serial console (requires boot diagnostics)
az vm boot-diagnostics enable \
  --resource-group myResourceGroup \
  --name myLinuxVM

# Access via Azure portal or CLI
az serial-console connect --resource-group myResourceGroup --name myLinuxVM
```

## Cost Optimization

### Spot Instances
```bash
# Create spot instance VM
az vm create \
  --resource-group myResourceGroup \
  --name mySpotLinuxVM \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --size Standard_B2s \
  --priority Spot \
  --max-price 0.05 \
  --eviction-policy Deallocate
```

### Scheduled Shutdown
```bash
# Enable auto-shutdown
az vm auto-shutdown \
  --resource-group myResourceGroup \
  --name myLinuxVM \
  --time 1900 \
  --email user@example.com
```

## Examples

### LAMP Stack Deployment
```bash
#!/bin/bash
# Deploy LAMP stack on Ubuntu VM

RG_NAME="lamp-stack-rg"
VM_NAME="lamp-server"
LOCATION="eastus"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create VM
az vm create \
  --resource-group $RG_NAME \
  --name $VM_NAME \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --size Standard_B2s \
  --custom-data lamp-init.sh

# Open HTTP port
az vm open-port --resource-group $RG_NAME --name $VM_NAME --port 80

# Create lamp-init.sh
cat > lamp-init.sh << 'EOF'
#!/bin/bash
apt-get update
apt-get install -y apache2 mysql-server php libapache2-mod-php php-mysql

# Start services
systemctl start apache2
systemctl enable apache2
systemctl start mysql
systemctl enable mysql

# Create test PHP file
echo "<?php phpinfo(); ?>" > /var/www/html/info.php

# Set permissions
chown -R www-data:www-data /var/www/html
EOF

echo "LAMP stack deployment initiated!"
echo "Access your server at: http://$(az vm show --resource-group $RG_NAME --name $VM_NAME --show-details --query publicIps -o tsv)"
```

### Docker Host Setup
```bash
#!/bin/bash
# Complete Docker host setup

RG_NAME="docker-host-rg"
VM_NAME="docker-vm"
LOCATION="eastus"

# Create VM with Docker
az vm create \
  --resource-group $RG_NAME \
  --name $VM_NAME \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --size Standard_D2s_v3 \
  --custom-data docker-init.sh

# Create docker-init.sh
cat > docker-init.sh << 'EOF'
#!/bin/bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Add user to docker group
usermod -aG docker azureuser

# Install Docker Compose
curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# Start Docker service
systemctl start docker
systemctl enable docker

# Pull common images
docker pull nginx:latest
docker pull mysql:8.0
docker pull node:18-alpine
EOF

echo "Docker host created successfully!"
```
