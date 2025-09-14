# Azure Resource Groups Management

## Overview
Resource Groups are containers that hold related resources for an Azure solution. This document covers creating, managing, and organizing Azure Resource Groups using Azure CLI.

## Prerequisites
- Azure CLI installed and logged in
- Appropriate permissions to create/manage resource groups

## Basic Resource Group Operations

### Create Resource Group
```bash
# Create a new resource group
az group create --name myResourceGroup --location eastus

# Create with tags
az group create \
  --name myResourceGroup \
  --location eastus \
  --tags environment=dev project=webapp
```

### List Resource Groups
```bash
# List all resource groups
az group list

# List in table format
az group list --output table

# List with specific columns
az group list --query "[].{Name:name, Location:location, Status:properties.provisioningState}"
```

### Show Resource Group Details
```bash
# Show specific resource group
az group show --name myResourceGroup

# Show with specific properties
az group show --name myResourceGroup --query "{name:name, location:location, tags:tags}"
```

### Update Resource Group
```bash
# Add or update tags
az group update --name myResourceGroup --tags environment=production owner=team1

# Remove all tags
az group update --name myResourceGroup --remove tags
```

### Delete Resource Group
```bash
# Delete resource group (prompts for confirmation)
az group delete --name myResourceGroup

# Delete without confirmation
az group delete --name myResourceGroup --yes

# Delete and don't wait for completion
az group delete --name myResourceGroup --yes --no-wait
```

## Resource Management within Groups

### List Resources in Group
```bash
# List all resources in a resource group
az resource list --resource-group myResourceGroup

# List in table format
az resource list --resource-group myResourceGroup --output table

# List specific resource types
az resource list --resource-group myResourceGroup --resource-type "Microsoft.Compute/virtualMachines"
```

### Move Resources Between Groups
```bash
# Move resources to another resource group
az resource move \
  --destination-group myNewResourceGroup \
  --ids /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myVM
```

## Resource Group Locks

### Create Locks
```bash
# Create read-only lock
az lock create \
  --name myLock \
  --resource-group myResourceGroup \
  --lock-type ReadOnly \
  --notes "Prevent accidental deletion"

# Create delete lock
az lock create \
  --name deleteLock \
  --resource-group myResourceGroup \
  --lock-type CanNotDelete
```

### Manage Locks
```bash
# List locks on resource group
az lock list --resource-group myResourceGroup

# Delete lock
az lock delete --name myLock --resource-group myResourceGroup
```

## Resource Group Deployments

### Deploy ARM Template
```bash
# Deploy ARM template to resource group
az deployment group create \
  --resource-group myResourceGroup \
  --template-file template.json \
  --parameters @parameters.json

# Deploy with inline parameters
az deployment group create \
  --resource-group myResourceGroup \
  --template-file template.json \
  --parameters storageAccountName=mystorageaccount
```

### Validate Deployment
```bash
# Validate ARM template
az deployment group validate \
  --resource-group myResourceGroup \
  --template-file template.json \
  --parameters @parameters.json
```

### List Deployments
```bash
# List deployments in resource group
az deployment group list --resource-group myResourceGroup

# Show specific deployment
az deployment group show \
  --resource-group myResourceGroup \
  --name myDeployment
```

## Resource Group Policies

### Assign Policy
```bash
# Assign built-in policy to resource group
az policy assignment create \
  --name "Require tags" \
  --scope "/subscriptions/{subscription-id}/resourceGroups/myResourceGroup" \
  --policy "/providers/Microsoft.Authorization/policyDefinitions/{policy-id}"
```

### List Policy Assignments
```bash
# List policy assignments for resource group
az policy assignment list \
  --scope "/subscriptions/{subscription-id}/resourceGroups/myResourceGroup"
```

## Cost Management

### View Resource Group Costs
```bash
# Get cost analysis for resource group (requires Cost Management API)
az consumption usage list \
  --start-date 2023-01-01 \
  --end-date 2023-01-31 \
  --scope "/subscriptions/{subscription-id}/resourceGroups/myResourceGroup"
```

## Tagging Strategies

### Bulk Tag Operations
```bash
# Tag all resources in a resource group
az resource list --resource-group myResourceGroup --query "[].id" --output tsv | \
xargs -I {} az resource tag --tags environment=prod --ids {}

# Remove tags from all resources
az resource list --resource-group myResourceGroup --query "[].id" --output tsv | \
xargs -I {} az resource update --remove tags.environment --ids {}
```

### Query by Tags
```bash
# Find resource groups by tag
az group list --tag environment=production

# Find resources by tag across all resource groups
az resource list --tag environment=production
```

## Monitoring and Diagnostics

### Activity Logs
```bash
# Get activity logs for resource group
az monitor activity-log list \
  --resource-group myResourceGroup \
  --start-time 2023-01-01T00:00:00Z \
  --end-time 2023-01-02T00:00:00Z
```

### Resource Health
```bash
# Check resource health in resource group
az resource list --resource-group myResourceGroup --query "[].{Name:name, Type:type, Health:properties.health}"
```

## Best Practices

### Naming Conventions
```bash
# Example naming convention: {environment}-{application}-{region}-rg
az group create --name prod-webapp-eastus-rg --location eastus

# Use consistent tagging
az group create \
  --name prod-webapp-eastus-rg \
  --location eastus \
  --tags \
    environment=production \
    application=webapp \
    owner=team1 \
    costcenter=12345 \
    project=ecommerce
```

### Resource Organization
```bash
# Create resource groups by environment
az group create --name dev-resources-rg --location eastus
az group create --name test-resources-rg --location eastus
az group create --name prod-resources-rg --location eastus

# Create resource groups by application
az group create --name webapp-frontend-rg --location eastus
az group create --name webapp-backend-rg --location eastus
az group create --name webapp-data-rg --location eastus
```

## Automation Scripts

### Bulk Resource Group Creation
```bash
#!/bin/bash
# Create multiple resource groups with consistent naming

ENVIRONMENTS=("dev" "test" "prod")
APPLICATIONS=("webapp" "api" "database")
LOCATION="eastus"

for env in "${ENVIRONMENTS[@]}"; do
  for app in "${APPLICATIONS[@]}"; do
    RG_NAME="${env}-${app}-${LOCATION}-rg"
    echo "Creating resource group: $RG_NAME"
    
    az group create \
      --name $RG_NAME \
      --location $LOCATION \
      --tags \
        environment=$env \
        application=$app \
        created-by=automation \
        created-date=$(date +%Y-%m-%d)
  done
done
```

### Cleanup Script
```bash
#!/bin/bash
# Delete all resource groups with specific tag

TAG_KEY="environment"
TAG_VALUE="dev"

echo "Finding resource groups with tag $TAG_KEY=$TAG_VALUE"
RG_LIST=$(az group list --tag $TAG_KEY=$TAG_VALUE --query "[].name" --output tsv)

for rg in $RG_LIST; do
  echo "Deleting resource group: $rg"
  az group delete --name $rg --yes --no-wait
done
```

## Troubleshooting

### Common Issues
```bash
# Check if resource group exists
az group exists --name myResourceGroup

# Verify permissions
az role assignment list --scope "/subscriptions/{subscription-id}/resourceGroups/myResourceGroup"

# Check resource group limits
az vm list-usage --location eastus
```

### Error Resolution
```bash
# Force delete stuck resource group
az group delete --name myResourceGroup --force-deletion-types Microsoft.Compute/virtualMachines

# Check deployment errors
az deployment group list --resource-group myResourceGroup --query "[?properties.provisioningState=='Failed']"
```

## Examples

### Complete Resource Group Setup
```bash
# 1. Create resource group with proper tags
az group create \
  --name myapp-prod-eastus-rg \
  --location eastus \
  --tags \
    environment=production \
    application=myapp \
    owner=devteam \
    costcenter=12345

# 2. Apply resource lock
az lock create \
  --name production-lock \
  --resource-group myapp-prod-eastus-rg \
  --lock-type CanNotDelete \
  --notes "Prevent accidental deletion of production resources"

# 3. Verify setup
az group show --name myapp-prod-eastus-rg
az lock list --resource-group myapp-prod-eastus-rg
```
