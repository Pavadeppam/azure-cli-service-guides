# Azure Key Vault CLI Commands

## Overview
Azure Key Vault is a cloud service for securely storing and accessing secrets, keys, and certificates. This document provides comprehensive Azure CLI commands for managing Key Vault resources.

---

## Key Vault Management

### Create Key Vault
```bash
# Create a new Key Vault
az keyvault create \
  --name myKeyVault \
  --resource-group myRG \
  --location eastus \
  --sku standard \
  --enabled-for-deployment true \
  --enabled-for-template-deployment true \
  --enabled-for-disk-encryption true

# Create Key Vault with specific access policies
az keyvault create \
  --name myKeyVault \
  --resource-group myRG \
  --location eastus \
  --sku premium \
  --retention-days 90 \
  --enable-soft-delete true \
  --enable-purge-protection true
```

### List and Show Key Vaults
```bash
# List all Key Vaults in subscription
az keyvault list --output table

# List Key Vaults in resource group
az keyvault list --resource-group myRG --output table

# Show Key Vault details
az keyvault show --name myKeyVault --resource-group myRG

# Get Key Vault URI
az keyvault show --name myKeyVault --query properties.vaultUri -o tsv
```

### Update Key Vault
```bash
# Update Key Vault properties
az keyvault update \
  --name myKeyVault \
  --resource-group myRG \
  --enabled-for-deployment true \
  --enabled-for-template-deployment true

# Enable soft delete
az keyvault update \
  --name myKeyVault \
  --resource-group myRG \
  --enable-soft-delete true \
  --retention-days 90

# Enable purge protection
az keyvault update \
  --name myKeyVault \
  --resource-group myRG \
  --enable-purge-protection true
```

### Delete Key Vault
```bash
# Delete Key Vault (soft delete)
az keyvault delete --name myKeyVault --resource-group myRG

# List deleted Key Vaults
az keyvault list-deleted

# Recover deleted Key Vault
az keyvault recover --name myKeyVault --location eastus

# Purge deleted Key Vault (permanent)
az keyvault purge --name myKeyVault --location eastus
```

---

## Access Policies

### Manage Access Policies
```bash
# Set access policy for user
az keyvault set-policy \
  --name myKeyVault \
  --upn user@domain.com \
  --secret-permissions get list set delete backup restore recover purge \
  --key-permissions get list create delete backup restore recover purge \
  --certificate-permissions get list create delete managecontacts getissuers listissuers setissuers deleteissuers manageissuers recover purge

# Set access policy for service principal
az keyvault set-policy \
  --name myKeyVault \
  --spn http://myapp \
  --secret-permissions get list \
  --key-permissions get list

# Set access policy for managed identity
az keyvault set-policy \
  --name myKeyVault \
  --object-id $(az identity show --name myManagedIdentity --resource-group myRG --query principalId -o tsv) \
  --secret-permissions get list

# Remove access policy
az keyvault delete-policy \
  --name myKeyVault \
  --upn user@domain.com
```

### List Access Policies
```bash
# Show all access policies
az keyvault show --name myKeyVault --query properties.accessPolicies

# Show specific user's permissions
az keyvault show --name myKeyVault --query "properties.accessPolicies[?objectId=='user-object-id']"
```

---

## Secrets Management

### Create and Update Secrets
```bash
# Create a secret
az keyvault secret set \
  --vault-name myKeyVault \
  --name mySecret \
  --value "MySecretValue"

# Create secret with expiration
az keyvault secret set \
  --vault-name myKeyVault \
  --name mySecret \
  --value "MySecretValue" \
  --expires $(date -d "+1 year" '+%Y-%m-%dT%H:%M:%SZ')

# Create secret from file
az keyvault secret set \
  --vault-name myKeyVault \
  --name mySecret \
  --file secret.txt

# Create secret with content type
az keyvault secret set \
  --vault-name myKeyVault \
  --name mySecret \
  --value "MySecretValue" \
  --description "Database password" \
  --tags Environment=Production Application=WebApp
```

### Retrieve Secrets
```bash
# Get secret value
az keyvault secret show \
  --vault-name myKeyVault \
  --name mySecret \
  --query value -o tsv

# Get secret with metadata
az keyvault secret show \
  --vault-name myKeyVault \
  --name mySecret

# Get specific version of secret
az keyvault secret show \
  --vault-name myKeyVault \
  --name mySecret \
  --version version-id

# Download secret to file
az keyvault secret download \
  --vault-name myKeyVault \
  --name mySecret \
  --file downloaded-secret.txt
```

### List and Manage Secrets
```bash
# List all secrets
az keyvault secret list --vault-name myKeyVault --output table

# List secret versions
az keyvault secret list-versions --vault-name myKeyVault --name mySecret

# List deleted secrets
az keyvault secret list-deleted --vault-name myKeyVault

# Delete secret
az keyvault secret delete --vault-name myKeyVault --name mySecret

# Recover deleted secret
az keyvault secret recover --vault-name myKeyVault --name mySecret

# Purge deleted secret
az keyvault secret purge --vault-name myKeyVault --name mySecret

# Backup secret
az keyvault secret backup --vault-name myKeyVault --name mySecret --file secret-backup.blob

# Restore secret
az keyvault secret restore --vault-name myKeyVault --file secret-backup.blob
```

---

## Keys Management

### Create and Import Keys
```bash
# Create RSA key
az keyvault key create \
  --vault-name myKeyVault \
  --name myKey \
  --kty RSA \
  --size 2048

# Create EC key
az keyvault key create \
  --vault-name myKeyVault \
  --name myECKey \
  --kty EC \
  --curve P-256

# Import key from file
az keyvault key import \
  --vault-name myKeyVault \
  --name myImportedKey \
  --pem-file key.pem

# Create HSM-protected key
az keyvault key create \
  --vault-name myKeyVault \
  --name myHSMKey \
  --kty RSA-HSM \
  --size 2048 \
  --protection hsm
```

### Key Operations
```bash
# List keys
az keyvault key list --vault-name myKeyVault --output table

# Show key details
az keyvault key show --vault-name myKeyVault --name myKey

# List key versions
az keyvault key list-versions --vault-name myKeyVault --name myKey

# Encrypt data
az keyvault key encrypt \
  --vault-name myKeyVault \
  --name myKey \
  --algorithm RSA-OAEP \
  --value "PlainTextToEncrypt"

# Decrypt data
az keyvault key decrypt \
  --vault-name myKeyVault \
  --name myKey \
  --algorithm RSA-OAEP \
  --value "EncryptedValue"

# Sign data
az keyvault key sign \
  --vault-name myKeyVault \
  --name myKey \
  --algorithm RS256 \
  --value "DataToSign"

# Verify signature
az keyvault key verify \
  --vault-name myKeyVault \
  --name myKey \
  --algorithm RS256 \
  --value "DataToVerify" \
  --signature "SignatureValue"
```

### Key Lifecycle Management
```bash
# Delete key
az keyvault key delete --vault-name myKeyVault --name myKey

# List deleted keys
az keyvault key list-deleted --vault-name myKeyVault

# Recover deleted key
az keyvault key recover --vault-name myKeyVault --name myKey

# Purge deleted key
az keyvault key purge --vault-name myKeyVault --name myKey

# Backup key
az keyvault key backup --vault-name myKeyVault --name myKey --file key-backup.blob

# Restore key
az keyvault key restore --vault-name myKeyVault --file key-backup.blob
```

---

## Certificates Management

### Create Certificates
```bash
# Create self-signed certificate
az keyvault certificate create \
  --vault-name myKeyVault \
  --name myCert \
  --policy '{
    "issuerParameters": {
      "name": "Self"
    },
    "keyProperties": {
      "exportable": true,
      "keySize": 2048,
      "keyType": "RSA",
      "reuseKey": false
    },
    "secretProperties": {
      "contentType": "application/x-pkcs12"
    },
    "x509CertificateProperties": {
      "subject": "CN=mydomain.com",
      "validityInMonths": 12,
      "subjectAlternativeNames": {
        "dnsNames": ["mydomain.com", "www.mydomain.com"]
      }
    }
  }'

# Import certificate from file
az keyvault certificate import \
  --vault-name myKeyVault \
  --name myCert \
  --file certificate.pfx \
  --password "certificatePassword"
```

### Certificate Operations
```bash
# List certificates
az keyvault certificate list --vault-name myKeyVault --output table

# Show certificate
az keyvault certificate show --vault-name myKeyVault --name myCert

# Download certificate
az keyvault certificate download \
  --vault-name myKeyVault \
  --name myCert \
  --file certificate.crt

# Get certificate policy
az keyvault certificate get-default-policy

# Update certificate policy
az keyvault certificate set-attributes \
  --vault-name myKeyVault \
  --name myCert \
  --enabled true
```

### Certificate Lifecycle
```bash
# Delete certificate
az keyvault certificate delete --vault-name myKeyVault --name myCert

# List deleted certificates
az keyvault certificate list-deleted --vault-name myKeyVault

# Recover deleted certificate
az keyvault certificate recover --vault-name myKeyVault --name myCert

# Purge deleted certificate
az keyvault certificate purge --vault-name myKeyVault --name myCert
```

---

## Security and Compliance

### Network Security
```bash
# Configure firewall rules
az keyvault network-rule add \
  --name myKeyVault \
  --resource-group myRG \
  --ip-address 203.0.113.0/24

# Add virtual network rule
az keyvault network-rule add \
  --name myKeyVault \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet

# Set default action
az keyvault update \
  --name myKeyVault \
  --resource-group myRG \
  --default-action Deny

# List network rules
az keyvault network-rule list --name myKeyVault --resource-group myRG
```

### Private Endpoints
```bash
# Create private endpoint
az network private-endpoint create \
  --name myKeyVaultPE \
  --resource-group myRG \
  --vnet-name myVNet \
  --subnet mySubnet \
  --private-connection-resource-id $(az keyvault show --name myKeyVault --query id -o tsv) \
  --group-ids vault \
  --connection-name myKeyVaultConnection

# Create private DNS zone
az network private-dns zone create \
  --resource-group myRG \
  --name privatelink.vaultcore.azure.net

# Link DNS zone to VNet
az network private-dns link vnet create \
  --resource-group myRG \
  --zone-name privatelink.vaultcore.azure.net \
  --name myKeyVaultDNSLink \
  --virtual-network myVNet \
  --registration-enabled false
```

---

## Monitoring and Logging

### Diagnostic Settings
```bash
# Enable diagnostic logging
az monitor diagnostic-settings create \
  --name myKeyVaultDiagnostics \
  --resource $(az keyvault show --name myKeyVault --query id -o tsv) \
  --workspace myLogAnalyticsWorkspace \
  --logs '[
    {
      "category": "AuditEvent",
      "enabled": true,
      "retentionPolicy": {
        "enabled": true,
        "days": 90
      }
    }
  ]' \
  --metrics '[
    {
      "category": "AllMetrics",
      "enabled": true,
      "retentionPolicy": {
        "enabled": true,
        "days": 90
      }
    }
  ]'

# List diagnostic settings
az monitor diagnostic-settings list \
  --resource $(az keyvault show --name myKeyVault --query id -o tsv)
```

### Metrics and Alerts
```bash
# Get Key Vault metrics
az monitor metrics list \
  --resource $(az keyvault show --name myKeyVault --query id -o tsv) \
  --metric "ServiceApiHit" \
  --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ') \
  --end-time $(date -u '+%Y-%m-%dT%H:%MZ')

# Create alert rule
az monitor metrics alert create \
  --name "KeyVault-HighLatency" \
  --resource-group myRG \
  --scopes $(az keyvault show --name myKeyVault --query id -o tsv) \
  --condition "avg ServiceApiLatency > 1000" \
  --description "Alert when Key Vault latency is high" \
  --evaluation-frequency 5m \
  --window-size 15m \
  --severity 2
```

---

## Integration with Applications

### Managed Identity Integration
```bash
# Assign managed identity to VM
az vm identity assign --name myVM --resource-group myRG

# Get managed identity principal ID
PRINCIPAL_ID=$(az vm identity show --name myVM --resource-group myRG --query principalId -o tsv)

# Grant Key Vault access to managed identity
az keyvault set-policy \
  --name myKeyVault \
  --object-id $PRINCIPAL_ID \
  --secret-permissions get list
```

### Application Integration Examples
```bash
# Example: Get connection string from Key Vault for application
CONNECTION_STRING=$(az keyvault secret show \
  --vault-name myKeyVault \
  --name DatabaseConnectionString \
  --query value -o tsv)

# Example: Set application setting with Key Vault reference
az webapp config appsettings set \
  --name myWebApp \
  --resource-group myRG \
  --settings DatabaseConnection="@Microsoft.KeyVault(VaultName=myKeyVault;SecretName=DatabaseConnectionString)"

# Example: Configure Function App with Key Vault reference
az functionapp config appsettings set \
  --name myFunctionApp \
  --resource-group myRG \
  --settings ApiKey="@Microsoft.KeyVault(VaultName=myKeyVault;SecretName=ApiKey)"
```

---

## Backup and Recovery

### Key Vault Backup
```bash
# Backup entire Key Vault (using Azure Backup)
az backup vault create \
  --name myBackupVault \
  --resource-group myRG \
  --location eastus

# Configure backup policy
az backup policy create \
  --vault-name myBackupVault \
  --resource-group myRG \
  --name KeyVaultPolicy \
  --policy '{
    "schedulePolicy": {
      "schedulePolicyType": "SimpleSchedulePolicy",
      "scheduleRunFrequency": "Daily",
      "scheduleRunTimes": ["2022-01-01T02:00:00Z"]
    },
    "retentionPolicy": {
      "retentionPolicyType": "LongTermRetentionPolicy",
      "dailySchedule": {
        "retentionTimes": ["2022-01-01T02:00:00Z"],
        "retentionDuration": {
          "count": 30,
          "durationType": "Days"
        }
      }
    }
  }'
```

### Individual Item Backup
```bash
# Backup all secrets
az keyvault secret list --vault-name myKeyVault --query "[].name" -o tsv | while read secret; do
  az keyvault secret backup --vault-name myKeyVault --name $secret --file "${secret}-backup.blob"
done

# Backup all keys
az keyvault key list --vault-name myKeyVault --query "[].name" -o tsv | while read key; do
  az keyvault key backup --vault-name myKeyVault --name $key --file "${key}-backup.blob"
done

# Backup all certificates
az keyvault certificate list --vault-name myKeyVault --query "[].name" -o tsv | while read cert; do
  az keyvault certificate backup --vault-name myKeyVault --name $cert --file "${cert}-backup.blob"
done
```

---

## Automation Scripts

### Key Vault Setup Script
```bash
#!/bin/bash
# Complete Key Vault setup with security best practices

RESOURCE_GROUP="myRG"
KEY_VAULT_NAME="myKeyVault"
LOCATION="eastus"

# Create Key Vault with security features
az keyvault create \
  --name $KEY_VAULT_NAME \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku premium \
  --enable-soft-delete true \
  --enable-purge-protection true \
  --retention-days 90 \
  --default-action Deny

# Configure network access
az keyvault network-rule add \
  --name $KEY_VAULT_NAME \
  --resource-group $RESOURCE_GROUP \
  --ip-address $(curl -s ifconfig.me)/32

# Enable logging
az monitor diagnostic-settings create \
  --name "${KEY_VAULT_NAME}-diagnostics" \
  --resource $(az keyvault show --name $KEY_VAULT_NAME --query id -o tsv) \
  --workspace myLogAnalyticsWorkspace \
  --logs '[{"category": "AuditEvent", "enabled": true}]' \
  --metrics '[{"category": "AllMetrics", "enabled": true}]'

echo "Key Vault $KEY_VAULT_NAME created successfully with security best practices"
```

### Secret Rotation Script
```bash
#!/bin/bash
# Automated secret rotation script

KEY_VAULT_NAME="myKeyVault"
SECRET_NAME="DatabasePassword"

# Generate new password
NEW_PASSWORD=$(openssl rand -base64 32)

# Update secret with new value
az keyvault secret set \
  --vault-name $KEY_VAULT_NAME \
  --name $SECRET_NAME \
  --value $NEW_PASSWORD \
  --expires $(date -d "+90 days" '+%Y-%m-%dT%H:%M:%SZ')

# Update application configuration
az webapp config appsettings set \
  --name myWebApp \
  --resource-group myRG \
  --settings DatabasePassword="@Microsoft.KeyVault(VaultName=$KEY_VAULT_NAME;SecretName=$SECRET_NAME)"

echo "Secret $SECRET_NAME rotated successfully"
```

---

## Troubleshooting

### Common Issues and Solutions

#### Access Denied Errors
```bash
# Check current user permissions
az ad signed-in-user show --query objectId -o tsv

# Verify access policy
az keyvault show --name myKeyVault --query "properties.accessPolicies[?objectId=='your-object-id']"

# Check if Key Vault exists and is accessible
az keyvault list --query "[?name=='myKeyVault']"
```

#### Network Connectivity Issues
```bash
# Test Key Vault connectivity
nslookup myKeyVault.vault.azure.net

# Check firewall rules
az keyvault network-rule list --name myKeyVault --resource-group myRG

# Test from specific IP
az keyvault secret show --vault-name myKeyVault --name testSecret --query value -o tsv
```

#### Performance Issues
```bash
# Check Key Vault metrics
az monitor metrics list \
  --resource $(az keyvault show --name myKeyVault --query id -o tsv) \
  --metric "ServiceApiLatency,ServiceApiHit" \
  --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Monitor throttling
az monitor metrics list \
  --resource $(az keyvault show --name myKeyVault --query id -o tsv) \
  --metric "ServiceApiResult" \
  --filter "ResultType eq 'Throttled'"
```

---

## Best Practices

### Security Best Practices
1. **Enable soft delete and purge protection**
2. **Use managed identities instead of service principals**
3. **Implement network restrictions**
4. **Enable comprehensive logging**
5. **Use separate Key Vaults for different environments**
6. **Implement proper RBAC and access policies**
7. **Regular secret rotation**
8. **Use HSM-backed keys for sensitive operations**

### Operational Best Practices
1. **Regular backups of critical secrets and keys**
2. **Monitor access patterns and set up alerts**
3. **Use descriptive naming conventions**
4. **Implement automated secret rotation**
5. **Regular access policy reviews**
6. **Use tags for resource organization**
7. **Implement disaster recovery procedures**

### Cost Optimization
1. **Use Standard tier unless HSM features are required**
2. **Monitor transaction costs**
3. **Implement efficient caching strategies**
4. **Regular cleanup of unused secrets and keys**
5. **Use resource tags for cost tracking**

---

## Useful Links
- [Azure Key Vault Documentation](https://docs.microsoft.com/en-us/azure/key-vault/)
- [Key Vault REST API Reference](https://docs.microsoft.com/en-us/rest/api/keyvault/)
- [Azure CLI Key Vault Commands](https://docs.microsoft.com/en-us/cli/azure/keyvault)
- [Key Vault Best Practices](https://docs.microsoft.com/en-us/azure/key-vault/general/best-practices)
