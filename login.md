# Azure CLI Authentication and Login

## Overview
This document covers Azure CLI authentication methods, login procedures, and account management commands.

## Prerequisites
- Azure CLI installed (`az --version` to check)
- Valid Azure account

## Basic Login Commands

### Interactive Login
```bash
# Standard interactive login (opens browser)
az login

# Login to a specific tenant
az login --tenant <tenant-id>

# Login with specific username
az login --username <username>
```

### Service Principal Login
```bash
# Login with service principal using client secret
az login --service-principal \
  --username <app-id> \
  --password <client-secret> \
  --tenant <tenant-id>

# Login with service principal using certificate
az login --service-principal \
  --username <app-id> \
  --password <certificate-path> \
  --tenant <tenant-id>
```

### Managed Identity Login
```bash
# Login with system-assigned managed identity
az login --identity

# Login with user-assigned managed identity
az login --identity --username <client-id>
```

## Account Management

### View Current Account
```bash
# Show current logged-in account
az account show

# List all available subscriptions
az account list

# List subscriptions in table format
az account list --output table
```

### Subscription Management
```bash
# Set active subscription
az account set --subscription <subscription-id>

# Set subscription by name
az account set --subscription "My Subscription Name"

# Show current subscription
az account show --query name
```

### Logout
```bash
# Logout from current session
az logout

# Clear all cached credentials
az account clear
```

## Authentication Tokens

### Get Access Token
```bash
# Get access token for current account
az account get-access-token

# Get token for specific resource
az account get-access-token --resource https://management.azure.com/

# Get token with specific scope
az account get-access-token --scope https://graph.microsoft.com/.default
```

## Configuration

### Set Default Values
```bash
# Set default subscription
az config set defaults.subscription=<subscription-id>

# Set default resource group
az config set defaults.group=<resource-group-name>

# Set default location
az config set defaults.location=eastus
```

### View Configuration
```bash
# Show all configuration
az config list

# Show specific configuration
az config get defaults.subscription
```

## Troubleshooting

### Common Issues
```bash
# Check Azure CLI version
az --version

# Update Azure CLI
az upgrade

# Clear cache if having authentication issues
az cache purge

# Reset configuration to defaults
az config unset defaults
```

### Debug Authentication
```bash
# Enable debug logging
az login --debug

# Check token expiration
az account get-access-token --query expiresOn
```

## Best Practices

1. **Use Service Principals for Automation**
   - Create dedicated service principals for CI/CD pipelines
   - Use certificate-based authentication when possible

2. **Manage Subscriptions**
   - Always verify you're in the correct subscription before running commands
   - Use `az account show` to confirm current context

3. **Security**
   - Regularly rotate service principal secrets
   - Use managed identities when running on Azure resources
   - Logout from shared machines

4. **Configuration**
   - Set default values for frequently used parameters
   - Use configuration files for complex setups

## Environment Variables

```bash
# Set subscription via environment variable
export AZURE_SUBSCRIPTION_ID="your-subscription-id"

# Set service principal credentials
export AZURE_CLIENT_ID="your-app-id"
export AZURE_CLIENT_SECRET="your-client-secret"
export AZURE_TENANT_ID="your-tenant-id"
```

## Examples

### Complete Login Workflow
```bash
# 1. Login interactively
az login

# 2. List available subscriptions
az account list --output table

# 3. Set desired subscription
az account set --subscription "Production"

# 4. Verify current context
az account show --query "{name:name, id:id, tenantId:tenantId}"

# 5. Set default resource group and location
az config set defaults.group=my-rg defaults.location=eastus2
```

### Automation Script Login
```bash
#!/bin/bash
# Login with service principal for automation
az login --service-principal \
  --username $AZURE_CLIENT_ID \
  --password $AZURE_CLIENT_SECRET \
  --tenant $AZURE_TENANT_ID

# Set subscription
az account set --subscription $AZURE_SUBSCRIPTION_ID

# Verify login
az account show --output table
```
