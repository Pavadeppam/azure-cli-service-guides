# Azure CLI Daily Activities Guide

## Overview
This document provides commonly used Azure CLI commands for daily maintenance, debugging, routine work, and real time scenario scenarios. Commands are organized by role (Developer, DevOps, SRE, Auditor) and resource type.

---

## Subscription-Level Daily Commands

### Morning Health Check
```bash
# Check current subscription and context
az account show --output table

# List all subscriptions and their status
az account list --output table

# Check subscription quotas and usage
az vm list-usage --location eastus --output table
az network list-usages --location eastus --output table

# Check cost and billing
az consumption usage list --start-date $(date -d "7 days ago" +%Y-%m-%d) --end-date $(date +%Y-%m-%d) --output table

# Overall resource health check
az resource list --query "length([?kind!=''])" --output tsv
```

### Resource Overview Commands
```bash
# Count resources by type
az resource list --query "group_by([].type, &[0])" --output table

# List all resource groups and their status
az group list --query "[].{Name:name,Location:location,Status:properties.provisioningState}" --output table

# Check for failed deployments
az deployment group list --resource-group myRG --query "[?properties.provisioningState=='Failed']" --output table

# List all locks across subscription
az lock list --output table
```

---

## Developer Daily Commands

### Application Development & Testing

#### Function Apps
```bash
# Daily function app health check
az functionapp list --query "[].{Name:name,State:state,Location:location}" --output table

# Check function app logs
az functionapp log tail --name myFunctionApp --resource-group myRG

# List function keys for testing
az functionapp function keys list --name myFunctionApp --resource-group myRG --function-name HttpTrigger

# Deploy latest code
func azure functionapp publish myFunctionApp --build remote

# Check application settings
az functionapp config appsettings list --name myFunctionApp --resource-group myRG --output table
```

#### Storage Development
```bash
# Quick storage account status
az storage account list --query "[].{Name:name,Status:statusOfPrimary,Location:location}" --output table

# List containers and their public access
az storage container list --account-name mystorageaccount --query "[].{Name:name,PublicAccess:properties.publicAccess}" --output table

# Upload test files
az storage blob upload --file test.txt --container-name testcontainer --name test.txt --account-name mystorageaccount

# Generate SAS token for testing
az storage container generate-sas --name testcontainer --account-name mystorageaccount --expiry $(date -u -d "1 hour" '+%Y-%m-%dT%H:%MZ') --permissions r

# Check blob access logs
az storage logging show --account-name mystorageaccount --services b
```

#### Virtual Machine Development
```bash
# List development VMs and their status
az vm list --query "[?tags.environment=='dev'].{Name:name,Status:powerState,Size:hardwareProfile.vmSize}" --output table

# Quick SSH to development VM
VM_IP=$(az vm show --resource-group myRG --name myDevVM --show-details --query publicIps -o tsv)
ssh azureuser@$VM_IP

# Run commands on VM for testing
az vm run-command invoke --resource-group myRG --name myDevVM --command-id RunShellScript --scripts "ps aux | grep nginx"

# Check VM extensions status
az vm extension list --resource-group myRG --vm-name myDevVM --output table
```

#### Key Vault Development
```bash
# Get secrets for application development
az keyvault secret show --vault-name myKeyVault --name DatabaseConnectionString --query value -o tsv

# List available secrets for development
az keyvault secret list --vault-name myKeyVault --query "[].name" --output table

# Create development secrets
az keyvault secret set --vault-name myKeyVault --name DevApiKey --value "dev-api-key-value"

# Test Key Vault connectivity
az keyvault secret show --vault-name myKeyVault --name testSecret --query value -o tsv

# Get certificate for SSL development
az keyvault certificate download --vault-name myKeyVault --name DevCertificate --file dev-cert.crt
```

#### API Management Development
```bash
# Check API Management service status
az apim show --name myAPIManagement --resource-group myRG --query "{Status:provisioningState,GatewayURL:gatewayUrl}"

# List available APIs for development
az apim api list --resource-group myRG --service-name myAPIManagement --query "[].{Name:displayName,Path:path,ID:name}" --output table

# Test API endpoint with subscription key
SUBSCRIPTION_KEY=$(az apim subscription show --resource-group myRG --service-name myAPIManagement --subscription-id dev-subscription --query primaryKey -o tsv)
curl -H "Ocp-Apim-Subscription-Key: $SUBSCRIPTION_KEY" https://myapimanagement.azure-api.net/api/test

# Get API operations for development
az apim api operation list --resource-group myRG --service-name myAPIManagement --api-id myAPI --output table

# Create development subscription
az apim subscription create --resource-group myRG --service-name myAPIManagement --subscription-id dev-$(whoami) --display-name "Dev Subscription for $(whoami)" --scope "/products/starter"
```

#### Azure DNS Development
```bash
# Check DNS zones for development domains
az network dns zone list --query "[?contains(name, 'dev') || contains(name, 'test')].{Name:name,Status:provisioningState}" --output table

# Test DNS resolution for development domains
nslookup dev-api.company.com
dig dev-api.company.com A +short

# Create development DNS records
az network dns record-set a create --resource-group myRG --zone-name dev.company.com --name api --ttl 300
az network dns record-set a add-record --resource-group myRG --zone-name dev.company.com --record-set-name api --ipv4-address 10.0.1.100

# Check private DNS zones for internal development
az network private-dns zone list --query "[].{Name:name,Links:length(virtualNetworkLinks)}" --output table

# Test internal DNS resolution
az vm run-command invoke --resource-group myRG --name myDevVM --command-id RunShellScript --scripts "nslookup dev-db.internal.local"
```

#### Azure Firewall Development
```bash
# Check firewall status for development environment
az network firewall show --resource-group myRG --name myDevFirewall --query "{Status:provisioningState,PrivateIP:ipConfigurations[0].privateIpAddress}"

# Test connectivity through firewall
az network watcher test-connectivity --source-resource myDevVM --dest-address 8.8.8.8 --dest-port 53

# Check firewall rules affecting development traffic
az network firewall application-rule list --resource-group myRG --firewall-name myDevFirewall --collection-name DevWebTraffic --output table

# Verify development subnet routing through firewall
az network route-table route list --resource-group myRG --route-table-name myDevRouteTable --output table

# Test specific application access through firewall
curl -I https://api.github.com --connect-timeout 10
```

### Real Time Scenario Questions - Developer Role

**Q: How do you quickly check if your function app is running and accessible?**
```bash
# Check function app status and get URL
az functionapp show --resource-group myRG --name myFunctionApp --query "{State:state,URL:defaultHostName}"

# Test function endpoint
curl -X POST https://myfunctionapp.azurewebsites.net/api/HttpTrigger?code=$(az functionapp function keys list --resource-group myRG --name myFunctionApp --function-name HttpTrigger --query default -o tsv)
```

**Q: How do you debug a failing storage operation?**
```bash
# Check storage account accessibility
az storage account show --name mystorageaccount --query "{Status:statusOfPrimary,Encryption:encryption.services.blob.enabled}"

# Test connectivity
az storage blob exists --container-name mycontainer --name testfile.txt --account-name mystorageaccount

# Check recent operations
az monitor activity-log list --resource-group myRG --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ') --query "[?resourceId contains 'mystorageaccount']"
```

---

## DevOps Daily Commands

### Deployment & Infrastructure Management

#### CI/CD Pipeline Support
```bash
# Check deployment status across resource groups
az deployment group list --query "[].{Name:name,State:properties.provisioningState,Timestamp:properties.timestamp}" --output table

# Validate ARM templates before deployment
az deployment group validate --resource-group myRG --template-file template.json --parameters @parameters.json

# Create deployment with what-if analysis
az deployment group what-if --resource-group myRG --template-file template.json --parameters @parameters.json

# Monitor ongoing deployments
az deployment group list --resource-group myRG --query "[?properties.provisioningState=='Running']" --output table
```

#### AKS Operations
```bash
# Daily AKS cluster health check
az aks list --query "[].{Name:name,Status:provisioningState,Version:kubernetesVersion,Nodes:agentPoolProfiles[0].count}" --output table

# Get cluster credentials
az aks get-credentials --resource-group myRG --name myAKSCluster --overwrite-existing

# Check node status
kubectl get nodes -o wide

# Check cluster autoscaler status
az aks show --resource-group myRG --name myAKSCluster --query "agentPoolProfiles[].{Name:name,AutoScale:enableAutoScaling,Min:minCount,Max:maxCount}"

# Update cluster if needed
az aks get-upgrades --resource-group myRG --name myAKSCluster --output table
```

#### Key Vault Operations
```bash
# Check Key Vault health and access
az keyvault list --query "[].{Name:name,Status:properties.provisioningState,Location:location}" --output table

# Verify Key Vault access policies
az keyvault show --name myKeyVault --query "properties.accessPolicies[].{ObjectId:objectId,Permissions:permissions}"

# Rotate secrets as part of deployment
az keyvault secret set --vault-name myKeyVault --name ApiKey --value $(openssl rand -base64 32)

# Update application settings with Key Vault references
az webapp config appsettings set --name myWebApp --resource-group myRG --settings DatabaseConnection="@Microsoft.KeyVault(VaultName=myKeyVault;SecretName=DatabaseConnectionString)"

# Backup critical secrets before deployment
az keyvault secret backup --vault-name myKeyVault --name CriticalSecret --file critical-secret-backup.blob
```

#### API Management Operations
```bash
# Check API Management service health
az apim list --query "[].{Name:name,Status:provisioningState,Location:location}" --output table

# Deploy API from OpenAPI specification
az apim api import --resource-group myRG --service-name myAPIManagement --api-id newapi --display-name "New API" --path "newapi" --specification-format OpenApi --specification-url "https://api.company.com/swagger.json"

# Update API policies for deployment
az apim api policy create --resource-group myRG --service-name myAPIManagement --api-id myAPI --policy-content '<policies><inbound><rate-limit calls="1000" renewal-period="60" /></inbound><backend><forward-request /></backend><outbound /><on-error /></policies>'

# Add API to products
az apim product api create --resource-group myRG --service-name myAPIManagement --product-id production --api-id myAPI

# Backup API Management configuration
az apim backup --resource-group myRG --name myAPIManagement --backup-name "apim-backup-$(date +%Y%m%d)" --storage-account-name mystorageaccount --storage-account-container backups --storage-account-key $(az storage account keys list --account-name mystorageaccount --query '[0].value' -o tsv)
```

#### Azure DNS Operations
```bash
# Check DNS zones health and status
az network dns zone list --query "[].{Name:name,Status:provisioningState,Records:numberOfRecordSets}" --output table

# Deploy DNS records for new services
az network dns record-set a create --resource-group myRG --zone-name company.com --name new-service --ttl 300
az network dns record-set a add-record --resource-group myRG --zone-name company.com --record-set-name new-service --ipv4-address 10.0.2.100

# Update DNS records for deployments
az network dns record-set a remove-record --resource-group myRG --zone-name company.com --record-set-name api --ipv4-address 10.0.1.50
az network dns record-set a add-record --resource-group myRG --zone-name company.com --record-set-name api --ipv4-address 10.0.2.50

# Backup DNS zone configuration
az network dns zone export --resource-group myRG --name company.com --file-name "company.com-backup-$(date +%Y%m%d).zone"

# Verify DNS propagation after changes
dig api.company.com @ns1-01.azure-dns.com +short
```

#### Azure Firewall Operations
```bash
# Check firewall health and status
az network firewall list --query "[].{Name:name,Status:provisioningState,Location:location}" --output table

# Deploy firewall rules for new services
az network firewall application-rule create --resource-group myRG --firewall-name myFirewall --collection-name ProductionWeb --name AllowNewService --source-addresses 10.0.0.0/16 --protocols Https=443 --target-fqdns "newservice.company.com" --action Allow

# Update firewall routing for deployments
az network route-table route update --resource-group myRG --route-table-name myRouteTable --name DefaultRoute --next-hop-ip-address $(az network firewall show --resource-group myRG --name myFirewall --query "ipConfigurations[0].privateIpAddress" -o tsv)

# Backup firewall configuration
az network firewall show --resource-group myRG --name myFirewall > "firewall-config-backup-$(date +%Y%m%d).json"

# Verify firewall rule deployment
az network firewall application-rule list --resource-group myRG --firewall-name myFirewall --collection-name ProductionWeb --output table
```

#### Infrastructure Scaling
```bash
# Check VM scale sets status
az vmss list --query "[].{Name:name,Capacity:sku.capacity,Status:provisioningState}" --output table

# Scale out/in based on demand
az vmss scale --resource-group myRG --name myVMSS --new-capacity 5

# Check autoscale rules
az monitor autoscale list --resource-group myRG --output table

# Monitor scaling events
az monitor activity-log list --resource-group myRG --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ') --query "[?operationName.value contains 'scale']"
```

### Real Time Scenario Questions - DevOps Role

**Q: How do you perform a zero-downtime deployment for a web application?**
```bash
# Create deployment slot
az webapp deployment slot create --resource-group myRG --name myWebApp --slot staging

# Deploy to staging slot
az webapp deployment source config-zip --resource-group myRG --name myWebApp --slot staging --src app.zip

# Warm up staging slot
curl https://mywebapp-staging.azurewebsites.net/health

# Swap slots for zero downtime
az webapp deployment slot swap --resource-group myRG --name myWebApp --slot staging --target-slot production
```

**Q: How do you troubleshoot a failed AKS deployment?**
```bash
# Check cluster status
az aks show --resource-group myRG --name myAKSCluster --query "{Status:provisioningState,PowerState:powerState.code}"

# Get cluster events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check node conditions
kubectl describe nodes

# Verify pod status
kubectl get pods --all-namespaces -o wide
```

---

## SRE Daily Commands

### Monitoring & Incident Response

#### System Health Monitoring
```bash
# Check all critical services status
az vm list --query "[?tags.criticality=='high'].{Name:name,Status:powerState,Location:location}" --output table

# Monitor resource utilization
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM --metric "Percentage CPU" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Check for alerts
az monitor alert list --resource-group myRG --query "[?properties.enabled].{Name:name,Condition:properties.condition.allOf[0].metricName}" --output table

# Review recent incidents
az monitor activity-log list --start-time $(date -u -d "24 hours ago" '+%Y-%m-%dT%H:%MZ') --query "[?level=='Error']" --output table
```

#### Performance Analysis
```bash
# Database performance check
az sql db show-usage --resource-group myRG --server myServer --name myDB

# Storage performance metrics
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Storage/storageAccounts/mystorageaccount --metric "Transactions"

# Network latency check
az network watcher test-connectivity --source-resource myVM --dest-address google.com --dest-port 80

# Application insights query
az monitor app-insights query --app myAppInsights --analytics-query "requests | where timestamp > ago(1h) | summarize count() by resultCode"
```

#### Incident Response
```bash
# Quick resource restart
az vm restart --resource-group myRG --name myVM --no-wait

# Scale up during incidents
az vmss scale --resource-group myRG --name myVMSS --new-capacity 10

# Check backup status during recovery
az backup job list --resource-group myRG --vault-name myVault --output table

# Enable diagnostic logging
az monitor diagnostic-settings create --resource /subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM --name diagnostics --workspace myLogAnalytics --logs '[{"category":"Administrative","enabled":true}]'
```

#### Key Vault Monitoring
```bash
# Monitor Key Vault access patterns
az monitor metrics list --resource $(az keyvault show --name myKeyVault --query id -o tsv) --metric "ServiceApiHit" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Check for failed Key Vault operations
az monitor activity-log list --resource-group myRG --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ') --query "[?resourceId contains 'keyVault' && level=='Error']"

# Monitor Key Vault latency
az monitor metrics list --resource $(az keyvault show --name myKeyVault --query id -o tsv) --metric "ServiceApiLatency"

# Check Key Vault availability
az keyvault show --name myKeyVault --query "properties.provisioningState"

# Review Key Vault audit logs
az monitor diagnostic-settings list --resource $(az keyvault show --name myKeyVault --query id -o tsv)
```

#### API Management Monitoring
```bash
# Monitor API Management request metrics
az monitor metrics list --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) --metric "Requests" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Check for failed API requests
az monitor metrics list --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) --metric "FailedRequests" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Monitor API latency
az monitor metrics list --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) --metric "Duration" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Check API Management service availability
az apim show --name myAPIManagement --resource-group myRG --query "provisioningState"

# Review API gateway logs
az monitor log-analytics query --workspace myLogAnalyticsWorkspace --analytics-query "ApiManagementGatewayLogs | where TimeGenerated > ago(1h) | where ResponseCode >= 400"
```

#### Azure DNS Monitoring
```bash
# Monitor DNS query metrics
az monitor metrics list --resource $(az network dns zone show --resource-group myRG --name company.com --query id -o tsv) --metric "QueryVolume" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Check DNS zone health
az network dns zone show --resource-group myRG --name company.com --query "{Name:name,Status:provisioningState,Records:numberOfRecordSets}"

# Test DNS resolution from multiple servers
for server in 8.8.8.8 1.1.1.1 208.67.222.222; do echo "Testing $server:"; dig @$server www.company.com A +short; done

# Monitor DNS propagation
dig www.company.com @ns1-01.azure-dns.com +short
dig www.company.com @ns2-01.azure-dns.net +short

# Check private DNS zone status
az network private-dns zone list --query "[].{Name:name,Status:provisioningState,VNetLinks:length(virtualNetworkLinks)}" --output table
```

#### Azure Firewall Monitoring
```bash
# Monitor firewall traffic metrics
az monitor metrics list --resource $(az network firewall show --resource-group myRG --name myFirewall --query id -o tsv) --metric "ApplicationRuleHit" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Check firewall data processing
az monitor metrics list --resource $(az network firewall show --resource-group myRG --name myFirewall --query id -o tsv) --metric "DataProcessed" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Monitor firewall health status
az network firewall show --resource-group myRG --name myFirewall --query "{Status:provisioningState,ThreatIntel:threatIntelMode}"

# Check for blocked traffic patterns
az monitor log-analytics query --workspace myLogAnalyticsWorkspace --analytics-query "AzureDiagnostics | where Category == 'AzureFirewallApplicationRule' | where Action == 'Deny' | summarize count() by TargetUrl | top 10 by count_"

# Monitor firewall performance
az monitor metrics list --resource $(az network firewall show --resource-group myRG --name myFirewall --query id -o tsv) --metric "FirewallHealth" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')
```

### Real Time Scenario Questions - SRE Role

**Q: How do you handle a sudden spike in traffic that's causing performance issues?**
```bash
# Check current load
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM --metric "Percentage CPU"

# Scale out immediately
az vmss scale --resource-group myRG --name myVMSS --new-capacity 15

# Enable autoscaling for future
az monitor autoscale create --resource-group myRG --resource myVMSS --resource-type Microsoft.Compute/virtualMachineScaleSets --name autoscale --min-count 3 --max-count 20 --count 5

# Monitor the scaling action
az monitor activity-log list --resource-group myRG --start-time $(date -u -d "10 minutes ago" '+%Y-%m-%dT%H:%MZ') --query "[?operationName.value contains 'scale']"
```

**Q: How do you investigate and resolve a storage performance issue?**
```bash
# Check storage metrics
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Storage/storageAccounts/mystorageaccount --metric "SuccessE2ELatency"

# Check for throttling
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Storage/storageAccounts/mystorageaccount --metric "Transactions" --filter "ResponseType eq 'ClientThrottlingError'"

# Review storage logs
az storage logging show --account-name mystorageaccount --services b

# Check storage tier and upgrade if needed
az storage account show --name mystorageaccount --query "sku.name"
az storage account update --name mystorageaccount --sku Premium_LRS
```

---

## Auditor Daily Commands

### Compliance & Security Checks

#### Security Posture Assessment
```bash
# Check for unencrypted resources
az vm list --query "[?storageProfile.osDisk.encryptionSettings==null].{Name:name,ResourceGroup:resourceGroup}" --output table

# Review RBAC assignments
az role assignment list --all --query "[].{Principal:principalName,Role:roleDefinitionName,Scope:scope}" --output table

# Check for public storage accounts
az storage account list --query "[?allowBlobPublicAccess].{Name:name,PublicAccess:allowBlobPublicAccess}" --output table

# Review network security groups
az network nsg list --query "[].{Name:name,Rules:length(securityRules)}" --output table

# Check Key Vault access policies
az keyvault list --query "[].{Name:name,Location:location}" --output table

# Audit Key Vault security settings
az keyvault show --name myKeyVault --query "{SoftDelete:properties.enableSoftDelete,PurgeProtection:properties.enablePurgeProtection,NetworkAccess:properties.networkAcls.defaultAction}"

# Review Key Vault access policies for compliance
az keyvault show --name myKeyVault --query "properties.accessPolicies[].{ObjectId:objectId,Permissions:permissions.secrets}" --output table

# Audit API Management security settings
az apim show --name myAPIManagement --resource-group myRG --query "{VirtualNetwork:virtualNetworkType,CustomDomains:length(hostnameConfigurations),ManagedIdentity:identity.type}"

# Check API subscription key security
az apim subscription list --resource-group myRG --service-name myAPIManagement --query "[].{Name:displayName,State:state,Scope:scope}" --output table

# Review API policies for security compliance
az apim api list --resource-group myRG --service-name myAPIManagement --query "[].name" -o tsv | head -5 | while read api; do echo "API: $api"; az apim api policy show --resource-group myRG --service-name myAPIManagement --api-id $api --query "value" -o tsv 2>/dev/null || echo "No policy set"; done

# Audit DNS zone security and configuration
az network dns zone list --query "[].{Name:name,Status:provisioningState,NameServers:length(nameServers)}" --output table

# Check DNS record types for security compliance
az network dns record-set list --resource-group myRG --zone-name company.com --query "[].{Name:name,Type:type,TTL:ttl}" --output table

# Verify private DNS zones are properly secured
az network private-dns zone list --query "[].{Name:name,VNetLinks:length(virtualNetworkLinks),AutoRegistration:virtualNetworkLinks[?registrationEnabled].name}" --output table

# Check for wildcard DNS records (security risk)
az network dns record-set list --resource-group myRG --zone-name company.com --query "[?name=='*'].{Name:name,Type:type,Records:length(aRecords)}" --output table

# Audit Azure Firewall security configuration
az network firewall show --resource-group myRG --name myFirewall --query "{Status:provisioningState,ThreatIntel:threatIntelMode,SKU:sku.tier}"

# Check firewall rule collections for security compliance
az network firewall application-rule list --resource-group myRG --firewall-name myFirewall --output table

# Verify firewall network rules
az network firewall network-rule list --resource-group myRG --firewall-name myFirewall --output table

# Check for overly permissive firewall rules
az network firewall application-rule list --resource-group myRG --firewall-name myFirewall --query "[?sourceAddresses[0]=='*'].{Collection:name,Rule:rules[0].name,Sources:sourceAddresses}" --output table

# Audit firewall routing configuration
az network route-table list --query "[].{Name:name,Routes:length(routes),Subnets:length(subnets)}" --output table
```

#### Compliance Reporting
```bash
# Generate resource inventory
az resource list --query "[].{Name:name,Type:type,Location:location,ResourceGroup:resourceGroup}" --output csv > resource_inventory.csv

# Check backup compliance
az backup protection show --resource-group myRG --vault-name myVault --container-name myVM --item-name myVM --query "protectionState"

# Review diagnostic settings
az monitor diagnostic-settings list --resource-type Microsoft.Compute/virtualMachines --query "[].{Resource:name,LogsEnabled:length(logs[?enabled])}" --output table

# Check for resource locks
az lock list --query "[].{Resource:resourceName,Type:level,Notes:notes}" --output table
```

#### Cost Analysis
```bash
# Daily cost analysis
az consumption usage list --start-date $(date -d "1 day ago" +%Y-%m-%d) --end-date $(date +%Y-%m-%d) --output table

# Resource group cost breakdown
az consumption usage list --start-date $(date -d "30 days ago" +%Y-%m-%d) --query "group_by([].{ResourceGroup:instanceName,Cost:pretaxCost}, &ResourceGroup)" --output table

# Identify unused resources
az vm list --query "[?powerState=='VM deallocated'].{Name:name,ResourceGroup:resourceGroup}" --output table

# Check for unattached disks
az disk list --query "[?diskState=='Unattached'].{Name:name,Size:diskSizeGb,Cost:sku.name}" --output table
```

### Interview Questions - Auditor Role

**Q: How do you verify that all VMs have backup enabled?**
```bash
# List all VMs
az vm list --query "[].{Name:name,ResourceGroup:resourceGroup}" --output table

# Check backup status for each VM
az backup protection show --resource-group myRG --vault-name myVault --container-name myVM --item-name myVM --query "{VM:containerName,BackupEnabled:protectionState,LastBackup:lastBackupTime}"

# Generate compliance report
az vm list --query "[].name" -o tsv | while read vm; do
  echo "Checking backup for VM: $vm"
  az backup protection show --resource-group myRG --vault-name myVault --container-name $vm --item-name $vm 2>/dev/null || echo "No backup configured for $vm"
done
```

**Q: How do you audit network security configurations?**
```bash
# Check all NSGs and their rules
az network nsg list --query "[].{Name:name,ResourceGroup:resourceGroup}" --output table

# Review security rules for each NSG
az network nsg rule list --resource-group myRG --nsg-name myNSG --query "[].{Name:name,Priority:priority,Access:access,Direction:direction,SourcePort:sourcePortRange,DestPort:destinationPortRange}" --output table

# Check for overly permissive rules
az network nsg rule list --resource-group myRG --nsg-name myNSG --query "[?sourceAddressPrefix=='*' && access=='Allow'].{Name:name,Ports:destinationPortRange}" --output table

# Verify private endpoints
az network private-endpoint list --resource-group myRG --query "[].{Name:name,State:privateLinkServiceConnections[0].privateLinkServiceConnectionState.status}" --output table
```

---

## Resource-Specific Debugging Commands

### Virtual Machines
```bash
# VM boot diagnostics
az vm boot-diagnostics get-boot-log --resource-group myRG --name myVM

# VM performance counters
az vm run-command invoke --resource-group myRG --name myVM --command-id RunShellScript --scripts "top -n 1 -b"

# Network connectivity test
az vm run-command invoke --resource-group myRG --name myVM --command-id RunShellScript --scripts "ping -c 4 google.com"

# Disk usage check
az vm run-command invoke --resource-group myRG --name myVM --command-id RunShellScript --scripts "df -h"
```

### Storage Accounts
```bash
# Storage account health
az storage account check-name --name mystorageaccount

# Container access test
az storage container exists --name mycontainer --account-name mystorageaccount

# Blob operations test
az storage blob upload --file test.txt --container-name mycontainer --name test.txt --account-name mystorageaccount --overwrite

# Storage metrics
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Storage/storageAccounts/mystorageaccount --metric "UsedCapacity"
```

### AKS Clusters
```bash
# Cluster connectivity
az aks get-credentials --resource-group myRG --name myAKSCluster
kubectl cluster-info

# Node status
kubectl get nodes -o wide
kubectl describe nodes

# Pod debugging
kubectl get pods --all-namespaces -o wide
kubectl logs -f deployment/myapp

# Service connectivity
kubectl get services
kubectl port-forward service/myservice 8080:80
```

### Key Vault
```bash
# Test Key Vault connectivity
az keyvault secret show --vault-name myKeyVault --name testSecret --query value -o tsv

# Check Key Vault access
az keyvault list --query "[].{Name:name,Status:properties.provisioningState}" --output table

# Verify secret retrieval
az keyvault secret list --vault-name myKeyVault --query "[].{Name:name,Enabled:attributes.enabled}" --output table

# Test certificate access
az keyvault certificate list --vault-name myKeyVault --output table

# Check Key Vault network connectivity
nslookup myKeyVault.vault.azure.net

# Verify Key Vault permissions
az keyvault show --name myKeyVault --query "properties.accessPolicies[?objectId=='$(az ad signed-in-user show --query objectId -o tsv)']"
```

### API Management
```bash
# Test API Management gateway connectivity
curl -I https://myapimanagement.azure-api.net

# Check API Management service status
az apim show --name myAPIManagement --resource-group myRG --query "{Status:provisioningState,GatewayURL:gatewayUrl}"

# List APIs and their health
az apim api list --resource-group myRG --service-name myAPIManagement --query "[].{Name:displayName,Path:path,Protocols:protocols}" --output table

# Test API endpoint with subscription key
SUBSCRIPTION_KEY=$(az apim subscription show --resource-group myRG --service-name myAPIManagement --subscription-id test-subscription --query primaryKey -o tsv)
curl -H "Ocp-Apim-Subscription-Key: $SUBSCRIPTION_KEY" https://myapimanagement.azure-api.net/api/health

# Check backend connectivity
az apim backend list --resource-group myRG --service-name myAPIManagement --query "[].{Name:title,URL:url,Protocol:protocol}" --output table

# Verify API policies are applied
az apim api policy show --resource-group myRG --service-name myAPIManagement --api-id myAPI --query "value" -o tsv
```

### Azure DNS
```bash
# Test DNS zone availability
az network dns zone show --resource-group myRG --name company.com --query "{Name:name,Status:provisioningState}"

# Check DNS resolution
nslookup www.company.com
dig www.company.com A +short

# Test DNS from Azure name servers
dig www.company.com @ns1-01.azure-dns.com +short

# Verify private DNS zones
az network private-dns zone list --query "[].{Name:name,Status:provisioningState}" --output table

# Test private DNS resolution from VM
az vm run-command invoke --resource-group myRG --name myVM --command-id RunShellScript --scripts "nslookup internal.company.local"

# Check DNS record consistency
az network dns record-set list --resource-group myRG --zone-name company.com --query "[].{Name:name,Type:type,TTL:ttl}" --output table
```

### Azure Firewall
```bash
# Test firewall connectivity and status
az network firewall show --resource-group myRG --name myFirewall --query "{Status:provisioningState,PrivateIP:ipConfigurations[0].privateIpAddress}"

# Check firewall rule effectiveness
az network watcher test-connectivity --source-resource myVM --dest-address 8.8.8.8 --dest-port 53

# Verify firewall routing
az network route-table route list --resource-group myRG --route-table-name myRouteTable --query "[?name=='DefaultRoute'].{Name:name,NextHop:nextHopIpAddress}" --output table

# Test application connectivity through firewall
curl -I https://www.microsoft.com --connect-timeout 10

# Check firewall logs for recent activity
az monitor log-analytics query --workspace myLogAnalyticsWorkspace --analytics-query "AzureDiagnostics | where Category == 'AzureFirewallApplicationRule' | where TimeGenerated > ago(1h) | limit 10"

# Verify firewall health metrics
az monitor metrics list --resource $(az network firewall show --resource-group myRG --name myFirewall --query id -o tsv) --metric "FirewallHealth" --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')
```

---

## Routine Maintenance Scripts

### Daily Health Check Script
```bash
#!/bin/bash
# Daily Azure Health Check

echo "=== Azure Daily Health Check - $(date) ==="

# Subscription check
echo "Current Subscription:"
az account show --query "{Name:name,State:state}" --output table

# Resource health
echo "Resource Groups Status:"
az group list --query "[].{Name:name,Status:properties.provisioningState}" --output table

# VM Status
echo "Virtual Machines Status:"
az vm list --query "[].{Name:name,Status:powerState,Location:location}" --output table

# Storage Status
echo "Storage Accounts Status:"
az storage account list --query "[].{Name:name,Status:statusOfPrimary}" --output table

# Recent Failures
echo "Recent Failed Operations:"
az monitor activity-log list --start-time $(date -u -d "24 hours ago" '+%Y-%m-%dT%H:%MZ') --query "[?level=='Error'].{Time:eventTimestamp,Operation:operationName.value,Status:status.value}" --output table

echo "=== Health Check Complete ==="
```

### Weekly Maintenance Script
```bash
#!/bin/bash
# Weekly Azure Maintenance

echo "=== Weekly Maintenance - $(date) ==="

# Update VM extensions
az vm extension list --resource-group myRG --vm-name myVM --query "[].{Name:name,Version:typeHandlerVersion}" --output table

# Check for available updates
az vm assess-patches --resource-group myRG --name myVM

# Backup verification
az backup job list --resource-group myRG --vault-name myVault --start-time $(date -u -d "7 days ago" '+%Y-%m-%dT%H:%MZ') --query "[].{Name:entityFriendlyName,Status:status,StartTime:startTime}" --output table

# Cost analysis
az consumption usage list --start-date $(date -d "7 days ago" +%Y-%m-%d) --end-date $(date +%Y-%m-%d) --query "sum([].pretaxCost)"

echo "=== Weekly Maintenance Complete ==="
```

### Emergency Response Checklist
```bash
# 1. Assess the situation
az resource list --query "[?kind!=''].{Name:name,Type:type,Status:properties.provisioningState}" --output table

# 2. Check for active alerts
az monitor alert list --query "[?properties.enabled && properties.condition.allOf[0].threshold].{Name:name,Metric:properties.condition.allOf[0].metricName}" --output table

# 3. Scale critical services
az vmss scale --resource-group myRG --name criticalVMSS --new-capacity 10

# 4. Enable additional logging
az monitor diagnostic-settings create --resource /subscriptions/{sub}/resourceGroups/myRG --name emergency-logs --workspace myLogAnalytics --logs '[{"category":"Administrative","enabled":true}]'

# 5. Document incident
echo "Incident: $(date)" >> incident_log.txt
az monitor activity-log list --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ') >> incident_log.txt
```

---

## Interview Scenario Questions

### Scenario 1: Production Outage
**Question**: "Our production website is down. Walk me through your troubleshooting process."

**Answer with Commands**:
```bash
# 1. Check overall service health
az webapp show --resource-group prodRG --name prodWebApp --query "{State:state,Status:availabilityState}"

# 2. Check recent deployments
az webapp deployment list --resource-group prodRG --name prodWebApp --query "[0].{Status:status,Time:startTime}"

# 3. Check application logs
az webapp log tail --resource-group prodRG --name prodWebApp

# 4. Check underlying infrastructure
az vm list --resource-group prodRG --query "[].{Name:name,Status:powerState}" --output table

# 5. Check network connectivity
az network watcher test-connectivity --source-resource prodVM --dest-address prodWebApp.azurewebsites.net --dest-port 443

# 6. Immediate mitigation - restart if needed
az webapp restart --resource-group prodRG --name prodWebApp
```

### Scenario 2: Performance Degradation
**Question**: "Users are reporting slow response times. How do you investigate?"

**Answer with Commands**:
```bash
# 1. Check application metrics
az monitor app-insights query --app prodAppInsights --analytics-query "requests | where timestamp > ago(1h) | summarize avg(duration) by bin(timestamp, 5m)"

# 2. Check infrastructure metrics
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/prodRG/providers/Microsoft.Compute/virtualMachines/prodVM --metric "Percentage CPU"

# 3. Check database performance
az sql db show-usage --resource-group prodRG --server prodServer --name prodDB

# 4. Check storage latency
az monitor metrics list --resource /subscriptions/{sub}/resourceGroups/prodRG/providers/Microsoft.Storage/storageAccounts/prodstorage --metric "SuccessE2ELatency"

# 5. Scale if needed
az appservice plan update --resource-group prodRG --name prodPlan --sku P2V2
```

### Scenario 3: Security Incident
**Question**: "We suspect unauthorized access. What's your immediate response?"

**Answer with Commands**:
```bash
# 1. Check recent login activities
az monitor activity-log list --start-time $(date -u -d "24 hours ago" '+%Y-%m-%dT%H:%MZ') --query "[?operationName.value contains 'Sign-in']"

# 2. Review RBAC changes
az monitor activity-log list --start-time $(date -u -d "24 hours ago" '+%Y-%m-%dT%H:%MZ') --query "[?operationName.value contains 'roleAssignment']"

# 3. Check for unusual resource access
az monitor activity-log list --start-time $(date -u -d "24 hours ago" '+%Y-%m-%dT%H:%MZ') --query "[?level=='Warning' || level=='Error']"

# 4. Rotate keys immediately
az storage account keys renew --resource-group myRG --name mystorageaccount --key key1

# 5. Enable additional monitoring
az monitor diagnostic-settings create --resource /subscriptions/{sub} --name security-audit --workspace securityLogAnalytics --logs '[{"category":"Administrative","enabled":true},{"category":"Security","enabled":true}]'
```

This comprehensive guide provides role-specific daily commands, debugging procedures, and real time scenario scenarios that cover the most common Azure CLI operations used by different teams in enterprise environments.
