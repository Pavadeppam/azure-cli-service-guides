# Azure Virtual Network, Subnet, Private Endpoint & DNS Management

## Overview
This document covers creating and managing Azure Virtual Networks (VNets), Subnets, Private Endpoints, and DNS zones using Azure CLI.

## Prerequisites
- Azure CLI installed and logged in
- Resource group created
- Appropriate permissions for networking operations

## Virtual Network Operations

### Create Virtual Network
```bash
# Create basic VNet
az network vnet create \
  --resource-group myResourceGroup \
  --name myVNet \
  --address-prefix 10.0.0.0/16 \
  --location eastus

# Create VNet with multiple address spaces
az network vnet create \
  --resource-group myResourceGroup \
  --name myVNet \
  --address-prefixes 10.0.0.0/16 172.16.0.0/12 \
  --location eastus \
  --tags environment=production owner=admin
```

### List and Show VNets
```bash
# List all VNets in resource group
az network vnet list --resource-group myResourceGroup --output table

# Show specific VNet
az network vnet show --resource-group myResourceGroup --name myVNet

# List VNets in subscription
az network vnet list --output table
```

### Update VNet
```bash
# Add address prefix
az network vnet update \
  --resource-group myResourceGroup \
  --name myVNet \
  --address-prefixes 10.0.0.0/16 192.168.0.0/16

# Update tags
az network vnet update \
  --resource-group myResourceGroup \
  --name myVNet \
  --tags environment=staging updated=$(date)
```

## Subnet Operations

### Create Subnets
```bash
# Create basic subnet
az network vnet subnet create \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name mySubnet \
  --address-prefix 10.0.1.0/24

# Create subnet with service endpoints
az network vnet subnet create \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name privateSubnet \
  --address-prefix 10.0.2.0/24 \
  --service-endpoints Microsoft.Storage Microsoft.KeyVault

# Create subnet with delegation
az network vnet subnet create \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name appServiceSubnet \
  --address-prefix 10.0.3.0/24 \
  --delegations Microsoft.Web/serverFarms
```

### Subnet Management
```bash
# List subnets
az network vnet subnet list \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --output table

# Show subnet details
az network vnet subnet show \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name mySubnet

# Update subnet
az network vnet subnet update \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name mySubnet \
  --service-endpoints Microsoft.Sql
```

## Network Security Groups (NSG)

### Create NSG
```bash
# Create NSG
az network nsg create \
  --resource-group myResourceGroup \
  --name myNSG \
  --location eastus

# Create NSG rule
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myNSG \
  --name AllowSSH \
  --protocol Tcp \
  --priority 1000 \
  --destination-port-range 22 \
  --access Allow \
  --direction Inbound
```

### Associate NSG
```bash
# Associate NSG with subnet
az network vnet subnet update \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name mySubnet \
  --network-security-group myNSG

# Associate NSG with network interface
az network nic update \
  --resource-group myResourceGroup \
  --name myNIC \
  --network-security-group myNSG
```

## Private Endpoints

### Create Private Endpoint
```bash
# Create private endpoint for storage account
az network private-endpoint create \
  --resource-group myResourceGroup \
  --name storagePrivateEndpoint \
  --vnet-name myVNet \
  --subnet privateSubnet \
  --private-connection-resource-id /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --group-id blob \
  --connection-name storageConnection

# Create private endpoint for SQL Database
az network private-endpoint create \
  --resource-group myResourceGroup \
  --name sqlPrivateEndpoint \
  --vnet-name myVNet \
  --subnet privateSubnet \
  --private-connection-resource-id /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Sql/servers/mysqlserver \
  --group-id sqlServer \
  --connection-name sqlConnection
```

### Private Endpoint DNS Integration
```bash
# Create private DNS zone
az network private-dns zone create \
  --resource-group myResourceGroup \
  --name privatelink.blob.core.windows.net

# Link DNS zone to VNet
az network private-dns link vnet create \
  --resource-group myResourceGroup \
  --zone-name privatelink.blob.core.windows.net \
  --name myDNSLink \
  --virtual-network myVNet \
  --registration-enabled false

# Create DNS zone group for private endpoint
az network private-endpoint dns-zone-group create \
  --resource-group myResourceGroup \
  --endpoint-name storagePrivateEndpoint \
  --name MyZoneGroup \
  --private-dns-zone privatelink.blob.core.windows.net \
  --zone-name blob
```

## DNS Management

### Public DNS Zones
```bash
# Create public DNS zone
az network dns zone create \
  --resource-group myResourceGroup \
  --name example.com

# Create A record
az network dns record-set a add-record \
  --resource-group myResourceGroup \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 1.2.3.4

# Create CNAME record
az network dns record-set cname set-record \
  --resource-group myResourceGroup \
  --zone-name example.com \
  --record-set-name blog \
  --cname www.example.com
```

### Private DNS Zones
```bash
# Create private DNS zone
az network private-dns zone create \
  --resource-group myResourceGroup \
  --name internal.company.com

# Create A record in private zone
az network private-dns record-set a add-record \
  --resource-group myResourceGroup \
  --zone-name internal.company.com \
  --record-set-name server1 \
  --ipv4-address 10.0.1.10

# Link private DNS zone to VNet
az network private-dns link vnet create \
  --resource-group myResourceGroup \
  --zone-name internal.company.com \
  --name companyVNetLink \
  --virtual-network myVNet \
  --registration-enabled true
```

## VNet Peering

### Create VNet Peering
```bash
# Create peering from VNet1 to VNet2
az network vnet peering create \
  --resource-group myResourceGroup \
  --name VNet1-to-VNet2 \
  --vnet-name myVNet1 \
  --remote-vnet /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myVNet2 \
  --allow-vnet-access \
  --allow-forwarded-traffic

# Create reverse peering from VNet2 to VNet1
az network vnet peering create \
  --resource-group myResourceGroup \
  --name VNet2-to-VNet1 \
  --vnet-name myVNet2 \
  --remote-vnet /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myVNet1 \
  --allow-vnet-access \
  --allow-forwarded-traffic
```

## Load Balancers

### Create Load Balancer
```bash
# Create public IP for load balancer
az network public-ip create \
  --resource-group myResourceGroup \
  --name myLBPublicIP \
  --sku Standard

# Create load balancer
az network lb create \
  --resource-group myResourceGroup \
  --name myLoadBalancer \
  --sku Standard \
  --public-ip-address myLBPublicIP \
  --frontend-ip-name myFrontEnd \
  --backend-pool-name myBackEndPool

# Create health probe
az network lb probe create \
  --resource-group myResourceGroup \
  --lb-name myLoadBalancer \
  --name myHealthProbe \
  --protocol tcp \
  --port 80

# Create load balancing rule
az network lb rule create \
  --resource-group myResourceGroup \
  --lb-name myLoadBalancer \
  --name myHTTPRule \
  --protocol tcp \
  --frontend-port 80 \
  --backend-port 80 \
  --frontend-ip-name myFrontEnd \
  --backend-pool-name myBackEndPool \
  --probe-name myHealthProbe
```

## Application Gateway

### Create Application Gateway
```bash
# Create public IP for Application Gateway
az network public-ip create \
  --resource-group myResourceGroup \
  --name myAGPublicIP \
  --allocation-method Static \
  --sku Standard

# Create Application Gateway
az network application-gateway create \
  --resource-group myResourceGroup \
  --name myAppGateway \
  --location eastus \
  --capacity 2 \
  --sku Standard_v2 \
  --public-ip-address myAGPublicIP \
  --vnet-name myVNet \
  --subnet appGatewaySubnet \
  --servers 10.0.1.10 10.0.1.11
```

## Route Tables

### Create Route Table
```bash
# Create route table
az network route-table create \
  --resource-group myResourceGroup \
  --name myRouteTable

# Create route
az network route-table route create \
  --resource-group myResourceGroup \
  --name toFirewall \
  --route-table-name myRouteTable \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.0.2.4

# Associate route table with subnet
az network vnet subnet update \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name mySubnet \
  --route-table myRouteTable
```

## Examples

### Complete Network Setup
```bash
#!/bin/bash
# Complete network infrastructure setup

RG_NAME="network-infrastructure-rg"
LOCATION="eastus"
VNET_NAME="hub-vnet"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create hub VNet
az network vnet create \
  --resource-group $RG_NAME \
  --name $VNET_NAME \
  --address-prefix 10.0.0.0/16 \
  --location $LOCATION

# Create subnets
az network vnet subnet create \
  --resource-group $RG_NAME \
  --vnet-name $VNET_NAME \
  --name GatewaySubnet \
  --address-prefix 10.0.1.0/27

az network vnet subnet create \
  --resource-group $RG_NAME \
  --vnet-name $VNET_NAME \
  --name AzureFirewallSubnet \
  --address-prefix 10.0.2.0/26

az network vnet subnet create \
  --resource-group $RG_NAME \
  --vnet-name $VNET_NAME \
  --name workloadSubnet \
  --address-prefix 10.0.3.0/24

# Create NSG for workload subnet
az network nsg create \
  --resource-group $RG_NAME \
  --name workloadNSG

# Create NSG rules
az network nsg rule create \
  --resource-group $RG_NAME \
  --nsg-name workloadNSG \
  --name AllowHTTP \
  --protocol Tcp \
  --priority 1000 \
  --destination-port-range 80 \
  --access Allow

# Associate NSG with subnet
az network vnet subnet update \
  --resource-group $RG_NAME \
  --vnet-name $VNET_NAME \
  --name workloadSubnet \
  --network-security-group workloadNSG

echo "Network infrastructure created successfully!"
```

This documentation provides comprehensive Azure CLI commands for managing virtual networks, subnets, private endpoints, and DNS. The examples show real-world scenarios for setting up secure network architectures in Azure.
