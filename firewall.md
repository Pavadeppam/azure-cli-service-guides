# Azure Firewall CLI Commands

## Overview
Azure Firewall is a managed, cloud-based network security service that protects your Azure Virtual Network resources. This document provides comprehensive Azure CLI commands for managing Azure Firewall.

---

## Azure Firewall Management

### Create Azure Firewall
```bash
# Create public IP for firewall
az network public-ip create \
  --resource-group myRG \
  --name myFirewallPublicIP \
  --sku Standard \
  --allocation-method Static

# Create firewall subnet
az network vnet subnet create \
  --resource-group myRG \
  --vnet-name myVNet \
  --name AzureFirewallSubnet \
  --address-prefixes 10.0.1.0/26

# Create Azure Firewall
az network firewall create \
  --resource-group myRG \
  --name myFirewall \
  --location eastus

# Configure firewall IP
az network firewall ip-config create \
  --resource-group myRG \
  --firewall-name myFirewall \
  --name myFirewallConfig \
  --public-ip-address myFirewallPublicIP \
  --vnet-name myVNet
```

### List and Show Firewalls
```bash
# List all firewalls
az network firewall list --output table

# Show firewall details
az network firewall show --resource-group myRG --name myFirewall

# Get firewall private IP
az network firewall show --resource-group myRG --name myFirewall --query "ipConfigurations[0].privateIpAddress" -o tsv
```

### Update and Delete Firewall
```bash
# Update firewall
az network firewall update \
  --resource-group myRG \
  --name myFirewall \
  --tags Environment=Production

# Delete firewall
az network firewall delete --resource-group myRG --name myFirewall
```

---

## Firewall Rules

### Application Rules
```bash
# Create application rule collection
az network firewall application-rule create \
  --resource-group myRG \
  --firewall-name myFirewall \
  --collection-name WebTraffic \
  --name AllowWeb \
  --source-addresses 10.0.0.0/16 \
  --protocols Http=80 Https=443 \
  --target-fqdns "*.microsoft.com" "*.azure.com" \
  --action Allow \
  --priority 100

# Add rule to existing collection
az network firewall application-rule create \
  --resource-group myRG \
  --firewall-name myFirewall \
  --collection-name WebTraffic \
  --name AllowGitHub \
  --source-addresses 10.0.0.0/16 \
  --protocols Https=443 \
  --target-fqdns "github.com" "*.github.com" \
  --action Allow
```

### Network Rules
```bash
# Create network rule collection
az network firewall network-rule create \
  --resource-group myRG \
  --firewall-name myFirewall \
  --collection-name NetworkTraffic \
  --name AllowDNS \
  --source-addresses 10.0.0.0/16 \
  --destination-addresses 8.8.8.8 1.1.1.1 \
  --destination-ports 53 \
  --protocols UDP \
  --action Allow \
  --priority 200

# Add SSH rule
az network firewall network-rule create \
  --resource-group myRG \
  --firewall-name myFirewall \
  --collection-name NetworkTraffic \
  --name AllowSSH \
  --source-addresses 192.168.1.0/24 \
  --destination-addresses 10.0.2.0/24 \
  --destination-ports 22 \
  --protocols TCP \
  --action Allow
```

### NAT Rules
```bash
# Create NAT rule collection
az network firewall nat-rule create \
  --resource-group myRG \
  --firewall-name myFirewall \
  --collection-name NATRules \
  --name WebServerNAT \
  --source-addresses "*" \
  --destination-addresses $(az network public-ip show --resource-group myRG --name myFirewallPublicIP --query ipAddress -o tsv) \
  --destination-ports 80 \
  --translated-address 10.0.2.10 \
  --translated-port 80 \
  --protocols TCP \
  --action Dnat \
  --priority 300
```

---

## Firewall Policies

### Create Firewall Policy
```bash
# Create firewall policy
az network firewall policy create \
  --resource-group myRG \
  --name myFirewallPolicy \
  --location eastus \
  --sku Premium

# Associate policy with firewall
az network firewall update \
  --resource-group myRG \
  --name myFirewall \
  --firewall-policy myFirewallPolicy
```

### Rule Collection Groups
```bash
# Create rule collection group
az network firewall policy rule-collection-group create \
  --resource-group myRG \
  --policy-name myFirewallPolicy \
  --name ApplicationRules \
  --priority 100

# Add application rule collection to group
az network firewall policy rule-collection-group collection add-filter-collection \
  --resource-group myRG \
  --policy-name myFirewallPolicy \
  --rule-collection-group-name ApplicationRules \
  --name WebAccess \
  --collection-priority 100 \
  --action Allow \
  --rule-name AllowWeb \
  --rule-type ApplicationRule \
  --source-addresses 10.0.0.0/16 \
  --protocols Http=80 Https=443 \
  --target-fqdns "*.microsoft.com"
```

---

## Monitoring and Diagnostics

### Enable Diagnostics
```bash
# Enable firewall diagnostics
az monitor diagnostic-settings create \
  --name myFirewallDiagnostics \
  --resource $(az network firewall show --resource-group myRG --name myFirewall --query id -o tsv) \
  --workspace myLogAnalyticsWorkspace \
  --logs '[
    {
      "category": "AzureFirewallApplicationRule",
      "enabled": true
    },
    {
      "category": "AzureFirewallNetworkRule", 
      "enabled": true
    }
  ]' \
  --metrics '[
    {
      "category": "AllMetrics",
      "enabled": true
    }
  ]'
```

### Firewall Metrics
```bash
# Get firewall metrics
az monitor metrics list \
  --resource $(az network firewall show --resource-group myRG --name myFirewall --query id -o tsv) \
  --metric "ApplicationRuleHit" \
  --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Create alert for high traffic
az monitor metrics alert create \
  --name "Firewall-HighTraffic" \
  --resource-group myRG \
  --scopes $(az network firewall show --resource-group myRG --name myFirewall --query id -o tsv) \
  --condition "avg DataProcessed > 1000000000" \
  --description "Alert when firewall processes high data volume" \
  --evaluation-frequency 5m \
  --window-size 15m \
  --severity 2
```

---

## Route Tables and UDRs

### Configure Routing
```bash
# Create route table
az network route-table create \
  --resource-group myRG \
  --name myRouteTable

# Create route to firewall
az network route-table route create \
  --resource-group myRG \
  --route-table-name myRouteTable \
  --name ToFirewall \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address $(az network firewall show --resource-group myRG --name myFirewall --query "ipConfigurations[0].privateIpAddress" -o tsv)

# Associate route table with subnet
az network vnet subnet update \
  --resource-group myRG \
  --vnet-name myVNet \
  --name mySubnet \
  --route-table myRouteTable
```

---

## Threat Intelligence

### Configure Threat Intelligence
```bash
# Enable threat intelligence (Premium SKU)
az network firewall policy update \
  --resource-group myRG \
  --name myFirewallPolicy \
  --threat-intel-mode Alert

# Configure custom threat intelligence
az network firewall policy update \
  --resource-group myRG \
  --name myFirewallPolicy \
  --threat-intel-mode Deny
```

---

## Automation Scripts

### Firewall Setup Script
```bash
#!/bin/bash
# Complete firewall setup

RESOURCE_GROUP="myRG"
FIREWALL_NAME="myFirewall"
VNET_NAME="myVNet"
LOCATION="eastus"

# Create public IP
az network public-ip create \
  --resource-group $RESOURCE_GROUP \
  --name ${FIREWALL_NAME}PublicIP \
  --sku Standard \
  --allocation-method Static

# Create firewall subnet
az network vnet subnet create \
  --resource-group $RESOURCE_GROUP \
  --vnet-name $VNET_NAME \
  --name AzureFirewallSubnet \
  --address-prefixes 10.0.1.0/26

# Create firewall
az network firewall create \
  --resource-group $RESOURCE_GROUP \
  --name $FIREWALL_NAME \
  --location $LOCATION

# Configure IP
az network firewall ip-config create \
  --resource-group $RESOURCE_GROUP \
  --firewall-name $FIREWALL_NAME \
  --name ${FIREWALL_NAME}Config \
  --public-ip-address ${FIREWALL_NAME}PublicIP \
  --vnet-name $VNET_NAME

# Basic rules
az network firewall application-rule create \
  --resource-group $RESOURCE_GROUP \
  --firewall-name $FIREWALL_NAME \
  --collection-name BasicWeb \
  --name AllowBasicWeb \
  --source-addresses 10.0.0.0/16 \
  --protocols Http=80 Https=443 \
  --target-fqdns "*.microsoft.com" "*.azure.com" \
  --action Allow \
  --priority 100

echo "Firewall $FIREWALL_NAME created successfully"
```

---

## Troubleshooting

### Common Issues
```bash
# Check firewall status
az network firewall show --resource-group myRG --name myFirewall --query "provisioningState"

# Test connectivity
az network watcher test-connectivity \
  --source-resource myVM \
  --dest-address 8.8.8.8 \
  --dest-port 53

# Check firewall logs
az monitor log-analytics query \
  --workspace myLogAnalyticsWorkspace \
  --analytics-query "AzureDiagnostics | where Category == 'AzureFirewallApplicationRule' | limit 10"

# Verify routing
az network route-table route list \
  --resource-group myRG \
  --route-table-name myRouteTable \
  --output table
```

---

## Best Practices

### Security Best Practices
1. **Use application rules** instead of network rules when possible
2. **Implement least privilege** access
3. **Enable threat intelligence**
4. **Regular rule review** and cleanup
5. **Use FQDN tags** for common services
6. **Monitor and alert** on firewall metrics
7. **Implement proper routing**

### Performance Best Practices
1. **Optimize rule order** (most specific first)
2. **Use rule collections** efficiently
3. **Monitor performance metrics**
4. **Consider Premium SKU** for advanced features
5. **Implement proper subnet sizing**

---

## Useful Links
- [Azure Firewall Documentation](https://docs.microsoft.com/en-us/azure/firewall/)
- [Azure CLI Firewall Commands](https://docs.microsoft.com/en-us/cli/azure/network/firewall)
- [Firewall Best Practices](https://docs.microsoft.com/en-us/azure/firewall/firewall-best-practices)
