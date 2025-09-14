# Azure Blob Storage Management

## Overview
This document covers creating, managing, and operating Azure Blob Storage accounts and containers using Azure CLI.

## Prerequisites
- Azure CLI installed and logged in
- Resource group created
- Appropriate permissions for storage operations

## Storage Account Operations

### Create Storage Account
```bash
# Create basic storage account
az storage account create \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Standard_LRS

# Create with advanced options
az storage account create \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Standard_GRS \
  --kind StorageV2 \
  --access-tier Hot \
  --https-only true \
  --min-tls-version TLS1_2 \
  --tags environment=production owner=admin
```

### Storage Account Information
```bash
# Show storage account details
az storage account show --name mystorageaccount --resource-group myResourceGroup

# List storage accounts
az storage account list --resource-group myResourceGroup --output table

# Get storage account keys
az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup

# Get connection string
az storage account show-connection-string --name mystorageaccount --resource-group myResourceGroup
```

### Update Storage Account
```bash
# Update access tier
az storage account update \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --access-tier Cool

# Enable HTTPS only
az storage account update \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --https-only true

# Update SKU
az storage account update \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --sku Standard_GRS
```

## Container Operations

### Create Container
```bash
# Create container with account key
az storage container create \
  --name mycontainer \
  --account-name mystorageaccount \
  --account-key $(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv)

# Create container with connection string
az storage container create \
  --name mycontainer \
  --connection-string $(az storage account show-connection-string --name mystorageaccount --resource-group myResourceGroup --query connectionString -o tsv)

# Create with public access
az storage container create \
  --name publiccontainer \
  --account-name mystorageaccount \
  --public-access blob
```

### List Containers
```bash
# List all containers
az storage container list \
  --account-name mystorageaccount \
  --account-key $(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv)

# List with output formatting
az storage container list \
  --account-name mystorageaccount \
  --account-key $(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv) \
  --output table
```

### Container Properties
```bash
# Show container properties
az storage container show \
  --name mycontainer \
  --account-name mystorageaccount \
  --account-key $(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv)

# Set container metadata
az storage container metadata update \
  --name mycontainer \
  --account-name mystorageaccount \
  --metadata key1=value1 key2=value2
```

## Blob Operations

### Upload Blobs
```bash
# Upload single file
az storage blob upload \
  --file ~/myfile.txt \
  --container-name mycontainer \
  --name myfile.txt \
  --account-name mystorageaccount

# Upload with metadata
az storage blob upload \
  --file ~/document.pdf \
  --container-name mycontainer \
  --name documents/document.pdf \
  --metadata author=john department=finance \
  --account-name mystorageaccount

# Upload with content type
az storage blob upload \
  --file ~/image.jpg \
  --container-name mycontainer \
  --name images/image.jpg \
  --content-type image/jpeg \
  --account-name mystorageaccount
```

### Batch Upload
```bash
# Upload directory recursively
az storage blob upload-batch \
  --destination mycontainer \
  --source ~/local-folder \
  --account-name mystorageaccount

# Upload with pattern matching
az storage blob upload-batch \
  --destination mycontainer \
  --source ~/documents \
  --pattern "*.pdf" \
  --account-name mystorageaccount

# Upload to specific blob prefix
az storage blob upload-batch \
  --destination mycontainer/backup \
  --source ~/backup-files \
  --account-name mystorageaccount
```

### Download Blobs
```bash
# Download single blob
az storage blob download \
  --container-name mycontainer \
  --name myfile.txt \
  --file ~/downloaded-file.txt \
  --account-name mystorageaccount

# Download to stdout
az storage blob download \
  --container-name mycontainer \
  --name myfile.txt \
  --account-name mystorageaccount

# Download with overwrite
az storage blob download \
  --container-name mycontainer \
  --name myfile.txt \
  --file ~/myfile.txt \
  --overwrite \
  --account-name mystorageaccount
```

### Batch Download
```bash
# Download entire container
az storage blob download-batch \
  --destination ~/downloads \
  --source mycontainer \
  --account-name mystorageaccount

# Download with pattern
az storage blob download-batch \
  --destination ~/downloads \
  --source mycontainer \
  --pattern "*.jpg" \
  --account-name mystorageaccount

# Download specific prefix
az storage blob download-batch \
  --destination ~/downloads \
  --source mycontainer/images \
  --account-name mystorageaccount
```

### List Blobs
```bash
# List all blobs in container
az storage blob list \
  --container-name mycontainer \
  --account-name mystorageaccount \
  --output table

# List with prefix filter
az storage blob list \
  --container-name mycontainer \
  --prefix images/ \
  --account-name mystorageaccount

# List with metadata
az storage blob list \
  --container-name mycontainer \
  --include metadata \
  --account-name mystorageaccount
```

### Blob Properties and Metadata
```bash
# Show blob properties
az storage blob show \
  --container-name mycontainer \
  --name myfile.txt \
  --account-name mystorageaccount

# Update blob metadata
az storage blob metadata update \
  --container-name mycontainer \
  --name myfile.txt \
  --metadata version=2 updated=$(date) \
  --account-name mystorageaccount

# Set blob tier
az storage blob set-tier \
  --container-name mycontainer \
  --name myfile.txt \
  --tier Cool \
  --account-name mystorageaccount
```

## Blob Lifecycle Management

### Access Tiers
```bash
# Set blob to Hot tier
az storage blob set-tier \
  --container-name mycontainer \
  --name myfile.txt \
  --tier Hot \
  --account-name mystorageaccount

# Set blob to Cool tier
az storage blob set-tier \
  --container-name mycontainer \
  --name myfile.txt \
  --tier Cool \
  --account-name mystorageaccount

# Set blob to Archive tier
az storage blob set-tier \
  --container-name mycontainer \
  --name myfile.txt \
  --tier Archive \
  --account-name mystorageaccount
```

### Lifecycle Policy
```bash
# Create lifecycle policy JSON
cat > lifecycle-policy.json << 'EOF'
{
  "rules": [
    {
      "name": "moveToCool",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["logs/"]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 90
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          }
        }
      }
    }
  ]
}
EOF

# Set lifecycle policy
az storage account management-policy create \
  --account-name mystorageaccount \
  --resource-group myResourceGroup \
  --policy @lifecycle-policy.json
```

## Security and Access Control

### Shared Access Signatures (SAS)
```bash
# Generate account SAS token
az storage account generate-sas \
  --account-name mystorageaccount \
  --account-key $(az storage account keys list --account-name mystorageaccount --resource-group myResourceGroup --query '[0].value' -o tsv) \
  --expiry $(date -u -d "1 hour" '+%Y-%m-%dT%H:%MZ') \
  --permissions rwdlacup \
  --resource-types sco \
  --services b

# Generate container SAS token
az storage container generate-sas \
  --name mycontainer \
  --account-name mystorageaccount \
  --expiry $(date -u -d "1 day" '+%Y-%m-%dT%H:%MZ') \
  --permissions rwdl

# Generate blob SAS token
az storage blob generate-sas \
  --container-name mycontainer \
  --name myfile.txt \
  --account-name mystorageaccount \
  --expiry $(date -u -d "1 hour" '+%Y-%m-%dT%H:%MZ') \
  --permissions r
```

### Access Control Lists (ACL)
```bash
# Enable hierarchical namespace (Data Lake Gen2)
az storage account update \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --enable-hierarchical-namespace true

# Set ACL on directory
az storage fs access set \
  --path mydirectory \
  --file-system myfilesystem \
  --acl "user::rwx,group::r-x,other::---" \
  --account-name mystorageaccount
```

## Backup and Versioning

### Blob Versioning
```bash
# Enable blob versioning
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --resource-group myResourceGroup \
  --enable-versioning true

# List blob versions
az storage blob list \
  --container-name mycontainer \
  --account-name mystorageaccount \
  --include versions
```

### Point-in-Time Restore
```bash
# Enable point-in-time restore
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --resource-group myResourceGroup \
  --enable-restore-policy true \
  --restore-days 7

# Restore blobs to specific point in time
az storage blob restore \
  --account-name mystorageaccount \
  --resource-group myResourceGroup \
  --time-to-restore "2023-01-01T12:00:00Z" \
  --blob-ranges mycontainer
```

### Soft Delete
```bash
# Enable soft delete for blobs
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --resource-group myResourceGroup \
  --enable-delete-retention true \
  --delete-retention-days 7

# List deleted blobs
az storage blob list \
  --container-name mycontainer \
  --account-name mystorageaccount \
  --include deleted

# Undelete blob
az storage blob undelete \
  --container-name mycontainer \
  --name myfile.txt \
  --account-name mystorageaccount
```

## Performance and Optimization

### Block Blob Operations
```bash
# Upload large file in blocks
az storage blob upload \
  --file ~/largefile.zip \
  --container-name mycontainer \
  --name largefile.zip \
  --max-connections 8 \
  --account-name mystorageaccount

# Set blob content encoding
az storage blob update \
  --container-name mycontainer \
  --name myfile.js \
  --content-encoding gzip \
  --account-name mystorageaccount
```

### Copy Operations
```bash
# Copy blob within same account
az storage blob copy start \
  --source-container sourcecontainer \
  --source-blob sourcefile.txt \
  --destination-container destcontainer \
  --destination-blob destfile.txt \
  --account-name mystorageaccount

# Copy from URL
az storage blob copy start \
  --source-uri "https://example.com/file.txt" \
  --destination-container mycontainer \
  --destination-blob file.txt \
  --account-name mystorageaccount

# Check copy status
az storage blob show \
  --container-name mycontainer \
  --name file.txt \
  --account-name mystorageaccount \
  --query copy
```

## Monitoring and Logging

### Enable Diagnostics
```bash
# Enable storage analytics
az storage logging update \
  --account-name mystorageaccount \
  --log rwd \
  --retention 7 \
  --services b

# Enable metrics
az storage metrics update \
  --account-name mystorageaccount \
  --hour true \
  --minute false \
  --retention 7 \
  --services b
```

### Monitor Storage Usage
```bash
# Get storage account usage
az storage account show-usage --location eastus

# Get container usage
az storage blob list \
  --container-name mycontainer \
  --account-name mystorageaccount \
  --query "sum([].properties.contentLength)"
```

## Automation Scripts

### Backup Script
```bash
#!/bin/bash
# Automated backup script for blob storage

SOURCE_ACCOUNT="sourceaccount"
DEST_ACCOUNT="backupaccount"
CONTAINER="data"
DATE=$(date +%Y%m%d)

# Create backup container with date
az storage container create \
  --name "backup-$DATE" \
  --account-name $DEST_ACCOUNT

# Copy all blobs
az storage blob copy start-batch \
  --source-container $CONTAINER \
  --source-account-name $SOURCE_ACCOUNT \
  --destination-container "backup-$DATE" \
  --destination-account-name $DEST_ACCOUNT

echo "Backup completed to backup-$DATE container"
```

### Cleanup Script
```bash
#!/bin/bash
# Clean up old blobs based on age

ACCOUNT_NAME="mystorageaccount"
CONTAINER="logs"
DAYS_OLD=30

# Get account key
ACCOUNT_KEY=$(az storage account keys list --account-name $ACCOUNT_NAME --resource-group myResourceGroup --query '[0].value' -o tsv)

# Find and delete old blobs
az storage blob list \
  --container-name $CONTAINER \
  --account-name $ACCOUNT_NAME \
  --account-key $ACCOUNT_KEY \
  --query "[?properties.lastModified < '$(date -d "$DAYS_OLD days ago" -u +%Y-%m-%dT%H:%M:%SZ)'].name" \
  --output tsv | \
while read blob; do
  echo "Deleting old blob: $blob"
  az storage blob delete \
    --container-name $CONTAINER \
    --name "$blob" \
    --account-name $ACCOUNT_NAME \
    --account-key $ACCOUNT_KEY
done
```

## Troubleshooting

### Common Issues
```bash
# Check storage account status
az storage account show \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --query provisioningState

# Verify connectivity
az storage blob exists \
  --container-name mycontainer \
  --name testfile.txt \
  --account-name mystorageaccount

# Check permissions
az storage container show-permission \
  --name mycontainer \
  --account-name mystorageaccount
```

### Performance Diagnostics
```bash
# Check throttling
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --metric Transactions \
  --filter "ResponseType eq 'ClientThrottlingError'"

# Monitor request latency
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --metric SuccessE2ELatency
```

## Examples

### Complete Storage Setup
```bash
#!/bin/bash
# Complete blob storage setup with containers and sample data

RG_NAME="storage-demo-rg"
STORAGE_NAME="demostorage$(date +%s)"
LOCATION="eastus"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create storage account
az storage account create \
  --name $STORAGE_NAME \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --sku Standard_LRS \
  --kind StorageV2 \
  --access-tier Hot

# Get connection string
CONNECTION_STRING=$(az storage account show-connection-string \
  --name $STORAGE_NAME \
  --resource-group $RG_NAME \
  --query connectionString -o tsv)

# Create containers
az storage container create --name documents --connection-string "$CONNECTION_STRING"
az storage container create --name images --connection-string "$CONNECTION_STRING"
az storage container create --name backups --connection-string "$CONNECTION_STRING"

# Upload sample files
echo "Sample document content" > sample.txt
az storage blob upload \
  --file sample.txt \
  --container-name documents \
  --name sample.txt \
  --connection-string "$CONNECTION_STRING"

# Set lifecycle policy
cat > lifecycle.json << 'EOF'
{
  "rules": [
    {
      "name": "archiveOldBackups",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["backups/"]
        },
        "actions": {
          "baseBlob": {
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 30
            }
          }
        }
      }
    }
  ]
}
EOF

az storage account management-policy create \
  --account-name $STORAGE_NAME \
  --resource-group $RG_NAME \
  --policy @lifecycle.json

echo "Storage account '$STORAGE_NAME' created with containers and lifecycle policy!"
echo "Connection string: $CONNECTION_STRING"
```
