# Azure File Storage Management

## Overview
This document covers creating, managing, and operating Azure File Storage (Azure Files) using Azure CLI. Azure Files provides fully managed file shares in the cloud accessible via SMB and NFS protocols.

## Prerequisites
- Azure CLI installed and logged in
- Storage account created
- Appropriate permissions for file storage operations

## File Share Operations

### Create File Share
```bash
# Create basic file share
az storage share create \
  --name myfileshare \
  --account-name mystorageaccount \
  --account-key $(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv)

# Create with quota
az storage share create \
  --name myfileshare \
  --quota 100 \
  --account-name mystorageaccount

# Create premium file share
az storage share create \
  --name premiumshare \
  --quota 100 \
  --account-name mystorageaccount \
  --access-tier Premium
```

### List File Shares
```bash
# List all file shares
az storage share list \
  --account-name mystorageaccount \
  --output table

# List with connection string
az storage share list \
  --connection-string $(az storage account show-connection-string --name mystorageaccount --resource-group myResourceGroup --query connectionString -o tsv)
```

### File Share Properties
```bash
# Show file share properties
az storage share show \
  --name myfileshare \
  --account-name mystorageaccount

# Update file share quota
az storage share update \
  --name myfileshare \
  --quota 200 \
  --account-name mystorageaccount

# Set file share metadata
az storage share metadata update \
  --name myfileshare \
  --metadata department=finance project=backup \
  --account-name mystorageaccount
```

## Directory Operations

### Create Directories
```bash
# Create directory
az storage directory create \
  --share-name myfileshare \
  --name documents \
  --account-name mystorageaccount

# Create nested directories
az storage directory create \
  --share-name myfileshare \
  --name documents/projects/2023 \
  --account-name mystorageaccount

# Create with metadata
az storage directory create \
  --share-name myfileshare \
  --name reports \
  --metadata created=$(date) owner=admin \
  --account-name mystorageaccount
```

### List Directory Contents
```bash
# List files and directories in root
az storage file list \
  --share-name myfileshare \
  --account-name mystorageaccount \
  --output table

# List contents of specific directory
az storage file list \
  --share-name myfileshare \
  --path documents \
  --account-name mystorageaccount

# List with metadata
az storage file list \
  --share-name myfileshare \
  --include metadata \
  --account-name mystorageaccount
```

### Directory Properties
```bash
# Show directory properties
az storage directory show \
  --share-name myfileshare \
  --directory-name documents \
  --account-name mystorageaccount

# Update directory metadata
az storage directory metadata update \
  --share-name myfileshare \
  --directory-name documents \
  --metadata updated=$(date) version=2 \
  --account-name mystorageaccount
```

## File Operations

### Upload Files
```bash
# Upload single file
az storage file upload \
  --share-name myfileshare \
  --source ~/document.pdf \
  --path document.pdf \
  --account-name mystorageaccount

# Upload to specific directory
az storage file upload \
  --share-name myfileshare \
  --source ~/report.docx \
  --path documents/reports/report.docx \
  --account-name mystorageaccount

# Upload with metadata
az storage file upload \
  --share-name myfileshare \
  --source ~/data.xlsx \
  --path data/data.xlsx \
  --metadata author=john department=finance \
  --account-name mystorageaccount
```

### Batch Upload
```bash
# Upload directory recursively
az storage file upload-batch \
  --destination myfileshare \
  --source ~/local-documents \
  --account-name mystorageaccount

# Upload with pattern matching
az storage file upload-batch \
  --destination myfileshare/reports \
  --source ~/reports \
  --pattern "*.pdf" \
  --account-name mystorageaccount

# Upload to specific path
az storage file upload-batch \
  --destination myfileshare/backup \
  --source ~/backup-files \
  --destination-path backup/$(date +%Y%m%d) \
  --account-name mystorageaccount
```

### Download Files
```bash
# Download single file
az storage file download \
  --share-name myfileshare \
  --path document.pdf \
  --dest ~/downloads/document.pdf \
  --account-name mystorageaccount

# Download from specific directory
az storage file download \
  --share-name myfileshare \
  --path documents/reports/report.docx \
  --dest ~/downloads/ \
  --account-name mystorageaccount

# Download with overwrite
az storage file download \
  --share-name myfileshare \
  --path data.xlsx \
  --dest ~/data.xlsx \
  --overwrite \
  --account-name mystorageaccount
```

### Batch Download
```bash
# Download entire share
az storage file download-batch \
  --destination ~/downloads \
  --source myfileshare \
  --account-name mystorageaccount

# Download specific directory
az storage file download-batch \
  --destination ~/downloads \
  --source myfileshare/documents \
  --account-name mystorageaccount

# Download with pattern
az storage file download-batch \
  --destination ~/downloads \
  --source myfileshare \
  --pattern "*.pdf" \
  --account-name mystorageaccount
```

### File Properties and Metadata
```bash
# Show file properties
az storage file show \
  --share-name myfileshare \
  --path document.pdf \
  --account-name mystorageaccount

# Update file metadata
az storage file metadata update \
  --share-name myfileshare \
  --path document.pdf \
  --metadata version=2 reviewed=true \
  --account-name mystorageaccount

# Copy file within share
az storage file copy start \
  --source-share myfileshare \
  --source-path document.pdf \
  --destination-share myfileshare \
  --destination-path backup/document-backup.pdf \
  --account-name mystorageaccount
```

## Access Control and Security

### Shared Access Signatures (SAS)
```bash
# Generate file share SAS token
az storage share generate-sas \
  --name myfileshare \
  --account-name mystorageaccount \
  --expiry $(date -u -d "1 day" '+%Y-%m-%dT%H:%MZ') \
  --permissions rwdl

# Generate file SAS token
az storage file generate-sas \
  --share-name myfileshare \
  --path document.pdf \
  --account-name mystorageaccount \
  --expiry $(date -u -d "1 hour" '+%Y-%m-%dT%H:%MZ') \
  --permissions r

# Generate directory SAS token
az storage directory generate-sas \
  --share-name myfileshare \
  --directory-name documents \
  --account-name mystorageaccount \
  --expiry $(date -u -d "1 day" '+%Y-%m-%dT%H:%MZ') \
  --permissions rwdl
```

### Access Policies
```bash
# Create stored access policy
az storage share policy create \
  --share-name myfileshare \
  --name readonlypolicy \
  --start $(date -u '+%Y-%m-%dT%H:%MZ') \
  --expiry $(date -u -d "1 month" '+%Y-%m-%dT%H:%MZ') \
  --permissions r \
  --account-name mystorageaccount

# List access policies
az storage share policy list \
  --share-name myfileshare \
  --account-name mystorageaccount

# Update access policy
az storage share policy update \
  --share-name myfileshare \
  --name readonlypolicy \
  --permissions rw \
  --account-name mystorageaccount
```

## SMB File Share Mounting

### Windows Mount Commands
```bash
# Generate Windows mount command
STORAGE_KEY=$(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv)

echo "net use Z: \\\\mystorageaccount.file.core.windows.net\\myfileshare /u:AZURE\\mystorageaccount $STORAGE_KEY"

# PowerShell mount command
echo '$connectTestResult = Test-NetConnection -ComputerName mystorageaccount.file.core.windows.net -Port 445'
echo 'if ($connectTestResult.TcpTestSucceeded) {'
echo '    cmd.exe /C "cmdkey /add:`"mystorageaccount.file.core.windows.net`" /user:`"localhost\mystorageaccount`" /pass:`"'$STORAGE_KEY'`""'
echo '    New-PSDrive -Name Z -PSProvider FileSystem -Root "\\mystorageaccount.file.core.windows.net\myfileshare" -Persist'
echo '}'
```

### Linux Mount Commands
```bash
# Generate Linux mount commands
STORAGE_KEY=$(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv)

echo "# Install cifs-utils"
echo "sudo apt-get update && sudo apt-get install cifs-utils"
echo ""
echo "# Create mount point"
echo "sudo mkdir /mnt/myfileshare"
echo ""
echo "# Mount the share"
echo "sudo mount -t cifs //mystorageaccount.file.core.windows.net/myfileshare /mnt/myfileshare -o vers=3.0,username=mystorageaccount,password=$STORAGE_KEY,dir_mode=0777,file_mode=0777,serverino"
echo ""
echo "# Add to /etc/fstab for persistent mount"
echo "echo '//mystorageaccount.file.core.windows.net/myfileshare /mnt/myfileshare cifs vers=3.0,username=mystorageaccount,password=$STORAGE_KEY,dir_mode=0777,file_mode=0777,serverino' | sudo tee -a /etc/fstab"
```

### macOS Mount Commands
```bash
# Generate macOS mount commands
STORAGE_KEY=$(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv)

echo "# Create mount point"
echo "mkdir ~/mnt/myfileshare"
echo ""
echo "# Mount the share"
echo "mount -t smbfs //mystorageaccount:$STORAGE_KEY@mystorageaccount.file.core.windows.net/myfileshare ~/mnt/myfileshare"
```

## Premium File Shares

### Create Premium File Share
```bash
# Create premium storage account
az storage account create \
  --name premiumstorageaccount \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Premium_LRS \
  --kind FileStorage

# Create premium file share
az storage share create \
  --name premiumshare \
  --quota 100 \
  --account-name premiumstorageaccount \
  --access-tier Premium
```

### Performance Tiers
```bash
# Set file share access tier
az storage share update \
  --name myfileshare \
  --access-tier Hot \
  --account-name mystorageaccount

# Available tiers: TransactionOptimized, Hot, Cool, Premium
az storage share update \
  --name myfileshare \
  --access-tier Cool \
  --account-name mystorageaccount
```

## Backup and Snapshots

### File Share Snapshots
```bash
# Create file share snapshot
az storage share snapshot \
  --name myfileshare \
  --account-name mystorageaccount

# List snapshots
az storage share list \
  --account-name mystorageaccount \
  --include snapshots

# Restore from snapshot
SNAPSHOT_TIME="2023-01-01T12:00:00.0000000Z"
az storage file copy start \
  --source-share myfileshare \
  --source-path document.pdf \
  --source-snapshot $SNAPSHOT_TIME \
  --destination-share myfileshare \
  --destination-path restored-document.pdf \
  --account-name mystorageaccount

# Delete snapshot
az storage share delete \
  --name myfileshare \
  --snapshot $SNAPSHOT_TIME \
  --account-name mystorageaccount
```

### Azure Backup Integration
```bash
# Enable backup for file share (requires Recovery Services vault)
az backup protection enable-for-azurefileshare \
  --resource-group myResourceGroup \
  --vault-name myRecoveryServicesVault \
  --storage-account mystorageaccount \
  --azure-file-share myfileshare \
  --policy-name DefaultPolicy

# Trigger on-demand backup
az backup protection backup-now \
  --resource-group myResourceGroup \
  --vault-name myRecoveryServicesVault \
  --container-name mystorageaccount \
  --item-name myfileshare \
  --backup-type full
```

## Monitoring and Diagnostics

### Storage Analytics
```bash
# Enable file service logging
az storage logging update \
  --account-name mystorageaccount \
  --log rwd \
  --retention 7 \
  --services f

# Enable file service metrics
az storage metrics update \
  --account-name mystorageaccount \
  --hour true \
  --minute false \
  --retention 7 \
  --services f
```

### Monitor Usage
```bash
# Get file share usage
az storage share show \
  --name myfileshare \
  --account-name mystorageaccount \
  --query properties.shareUsageBytes

# List large files
az storage file list \
  --share-name myfileshare \
  --account-name mystorageaccount \
  --query "[?properties.contentLength > \`104857600\`]" \
  --output table
```

## Automation Scripts

### Backup Script
```bash
#!/bin/bash
# Automated file share backup using snapshots

STORAGE_ACCOUNT="mystorageaccount"
SHARE_NAME="myfileshare"
RETENTION_DAYS=7

# Create snapshot
echo "Creating snapshot for $SHARE_NAME..."
SNAPSHOT=$(az storage share snapshot \
  --name $SHARE_NAME \
  --account-name $STORAGE_ACCOUNT \
  --query snapshot -o tsv)

echo "Snapshot created: $SNAPSHOT"

# Clean up old snapshots
echo "Cleaning up snapshots older than $RETENTION_DAYS days..."
CUTOFF_DATE=$(date -u -d "$RETENTION_DAYS days ago" '+%Y-%m-%dT%H:%M:%S')

az storage share list \
  --account-name $STORAGE_ACCOUNT \
  --include snapshots \
  --query "[?snapshot && snapshot < '$CUTOFF_DATE'].{name:name, snapshot:snapshot}" \
  --output tsv | \
while IFS=$'\t' read -r name snapshot; do
  echo "Deleting old snapshot: $snapshot"
  az storage share delete \
    --name $name \
    --snapshot $snapshot \
    --account-name $STORAGE_ACCOUNT
done

echo "Backup completed successfully!"
```

### Sync Script
```bash
#!/bin/bash
# Sync local directory with Azure file share

LOCAL_PATH="~/documents"
STORAGE_ACCOUNT="mystorageaccount"
SHARE_NAME="myfileshare"
REMOTE_PATH="documents"

# Upload new/modified files
echo "Uploading files to Azure Files..."
az storage file upload-batch \
  --destination $SHARE_NAME/$REMOTE_PATH \
  --source $LOCAL_PATH \
  --account-name $STORAGE_ACCOUNT \
  --overwrite

# Download files from Azure Files
echo "Downloading files from Azure Files..."
az storage file download-batch \
  --destination $LOCAL_PATH \
  --source $SHARE_NAME/$REMOTE_PATH \
  --account-name $STORAGE_ACCOUNT \
  --overwrite

echo "Sync completed!"
```

## Troubleshooting

### Common Issues
```bash
# Check file share exists
az storage share exists \
  --name myfileshare \
  --account-name mystorageaccount

# Verify connectivity (port 445)
telnet mystorageaccount.file.core.windows.net 445

# Check file share quota
az storage share show \
  --name myfileshare \
  --account-name mystorageaccount \
  --query properties.quota

# List active file handles
az storage file list-handles \
  --share-name myfileshare \
  --account-name mystorageaccount
```

### Performance Issues
```bash
# Check file share metrics
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Storage/storageAccounts/mystorageaccount/fileServices/default \
  --metric Transactions

# Monitor throttling
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --metric Transactions \
  --filter "ResponseType eq 'ClientThrottlingError'"
```

### Mount Issues
```bash
# Test SMB connectivity
nc -v mystorageaccount.file.core.windows.net 445

# Check SMB protocol versions
smbclient -L //mystorageaccount.file.core.windows.net -U mystorageaccount%$STORAGE_KEY

# Verify credentials
az storage account keys list \
  --account-name mystorageaccount \
  --resource-group myResourceGroup
```

## Examples

### Complete File Share Setup
```bash
#!/bin/bash
# Complete Azure Files setup with shares and sample data

RG_NAME="fileshare-demo-rg"
STORAGE_NAME="filestorage$(date +%s)"
LOCATION="eastus"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create storage account
az storage account create \
  --name $STORAGE_NAME \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2

# Create file shares
az storage share create --name documents --quota 100 --account-name $STORAGE_NAME
az storage share create --name backups --quota 50 --account-name $STORAGE_NAME
az storage share create --name shared --quota 200 --account-name $STORAGE_NAME

# Create directory structure
az storage directory create --share-name documents --name projects --account-name $STORAGE_NAME
az storage directory create --share-name documents --name reports --account-name $STORAGE_NAME
az storage directory create --share-name backups --name daily --account-name $STORAGE_NAME
az storage directory create --share-name backups --name weekly --account-name $STORAGE_NAME

# Upload sample files
echo "Sample document content" > sample.txt
az storage file upload \
  --share-name documents \
  --source sample.txt \
  --path projects/sample.txt \
  --account-name $STORAGE_NAME

# Create snapshot
az storage share snapshot --name documents --account-name $STORAGE_NAME

# Generate mount commands
STORAGE_KEY=$(az storage account keys list --account-name $STORAGE_NAME --resource-group $RG_NAME --query '[0].value' -o tsv)

echo ""
echo "File shares created successfully!"
echo "Storage Account: $STORAGE_NAME"
echo ""
echo "Linux mount command:"
echo "sudo mount -t cifs //$STORAGE_NAME.file.core.windows.net/documents /mnt/documents -o vers=3.0,username=$STORAGE_NAME,password=$STORAGE_KEY,dir_mode=0777,file_mode=0777,serverino"
echo ""
echo "Windows mount command:"
echo "net use Z: \\\\$STORAGE_NAME.file.core.windows.net\\documents /u:AZURE\\$STORAGE_NAME $STORAGE_KEY"

# Clean up sample file
rm sample.txt
```

### Multi-Tier File Storage
```bash
#!/bin/bash
# Create file shares with different performance tiers

RG_NAME="tiered-storage-rg"
STANDARD_STORAGE="standardfiles$(date +%s)"
PREMIUM_STORAGE="premiumfiles$(date +%s)"
LOCATION="eastus"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create standard storage account
az storage account create \
  --name $STANDARD_STORAGE \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2

# Create premium storage account
az storage account create \
  --name $PREMIUM_STORAGE \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --sku Premium_LRS \
  --kind FileStorage

# Create standard file shares
az storage share create --name archive --quota 1000 --access-tier Cool --account-name $STANDARD_STORAGE
az storage share create --name general --quota 500 --access-tier Hot --account-name $STANDARD_STORAGE

# Create premium file share
az storage share create --name highperf --quota 100 --account-name $PREMIUM_STORAGE

echo "Tiered storage setup completed!"
echo "Standard Storage: $STANDARD_STORAGE"
echo "Premium Storage: $PREMIUM_STORAGE"
echo ""
echo "Shares created:"
echo "- archive (Cool tier): Large capacity, lower cost"
echo "- general (Hot tier): Balanced performance and cost"
echo "- highperf (Premium): High performance, low latency"
```
