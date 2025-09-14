# Azure DNS CLI Commands

## Overview
Azure DNS is a hosting service for DNS domains that provides name resolution using Microsoft Azure infrastructure. This document provides comprehensive Azure CLI commands for managing DNS zones, records, and related operations.

---

## DNS Zones Management

### Create DNS Zones
```bash
# Create public DNS zone
az network dns zone create \
  --resource-group myRG \
  --name example.com

# Create DNS zone with tags
az network dns zone create \
  --resource-group myRG \
  --name example.com \
  --tags Environment=Production Owner=NetworkTeam

# Create private DNS zone
az network private-dns zone create \
  --resource-group myRG \
  --name internal.company.com

# Create private DNS zone with virtual network link
az network private-dns zone create \
  --resource-group myRG \
  --name internal.company.com
az network private-dns link vnet create \
  --resource-group myRG \
  --zone-name internal.company.com \
  --name myVNetLink \
  --virtual-network myVNet \
  --registration-enabled true
```

### List and Show DNS Zones
```bash
# List all public DNS zones
az network dns zone list --output table

# List DNS zones in resource group
az network dns zone list --resource-group myRG --output table

# Show DNS zone details
az network dns zone show --resource-group myRG --name example.com

# Get DNS zone name servers
az network dns zone show --resource-group myRG --name example.com --query nameServers

# List private DNS zones
az network private-dns zone list --output table

# Show private DNS zone details
az network private-dns zone show --resource-group myRG --name internal.company.com
```

### Update and Delete DNS Zones
```bash
# Update DNS zone tags
az network dns zone update \
  --resource-group myRG \
  --name example.com \
  --tags Environment=Production Owner=NetworkTeam CostCenter=IT

# Delete public DNS zone
az network dns zone delete --resource-group myRG --name example.com --yes

# Delete private DNS zone
az network private-dns zone delete --resource-group myRG --name internal.company.com --yes
```

---

## DNS Records Management

### A Records
```bash
# Create A record
az network dns record-set a create \
  --resource-group myRG \
  --zone-name example.com \
  --name www

az network dns record-set a add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 192.168.1.10

# Create A record with TTL
az network dns record-set a create \
  --resource-group myRG \
  --zone-name example.com \
  --name api \
  --ttl 300

az network dns record-set a add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name api \
  --ipv4-address 192.168.1.20

# Add multiple A records
az network dns record-set a add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 192.168.1.11

# Remove A record
az network dns record-set a remove-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 192.168.1.10
```

### AAAA Records (IPv6)
```bash
# Create AAAA record
az network dns record-set aaaa create \
  --resource-group myRG \
  --zone-name example.com \
  --name www

az network dns record-set aaaa add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name www \
  --ipv6-address 2001:db8::1

# Update AAAA record TTL
az network dns record-set aaaa update \
  --resource-group myRG \
  --zone-name example.com \
  --name www \
  --set ttl=600
```

### CNAME Records
```bash
# Create CNAME record
az network dns record-set cname create \
  --resource-group myRG \
  --zone-name example.com \
  --name blog

az network dns record-set cname set-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name blog \
  --cname www.example.com

# Update CNAME record
az network dns record-set cname set-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name blog \
  --cname newblog.example.com
```

### MX Records
```bash
# Create MX record
az network dns record-set mx create \
  --resource-group myRG \
  --zone-name example.com \
  --name "@"

az network dns record-set mx add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name "@" \
  --exchange mail.example.com \
  --preference 10

# Add backup MX record
az network dns record-set mx add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name "@" \
  --exchange backup-mail.example.com \
  --preference 20
```

### TXT Records
```bash
# Create TXT record
az network dns record-set txt create \
  --resource-group myRG \
  --zone-name example.com \
  --name "@"

az network dns record-set txt add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name "@" \
  --value "v=spf1 include:_spf.google.com ~all"

# Add DKIM TXT record
az network dns record-set txt create \
  --resource-group myRG \
  --zone-name example.com \
  --name "selector1._domainkey"

az network dns record-set txt add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name "selector1._domainkey" \
  --value "k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQC..."

# Add domain verification TXT record
az network dns record-set txt add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name "@" \
  --value "google-site-verification=abcdef123456"
```

### SRV Records
```bash
# Create SRV record
az network dns record-set srv create \
  --resource-group myRG \
  --zone-name example.com \
  --name "_sip._tcp"

az network dns record-set srv add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name "_sip._tcp" \
  --priority 10 \
  --weight 60 \
  --port 5060 \
  --target sip.example.com
```

### NS Records
```bash
# Create NS record for subdomain delegation
az network dns record-set ns create \
  --resource-group myRG \
  --zone-name example.com \
  --name subdomain

az network dns record-set ns add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name subdomain \
  --nsdname ns1.subdomain.example.com

az network dns record-set ns add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name subdomain \
  --nsdname ns2.subdomain.example.com
```

### PTR Records (Reverse DNS)
```bash
# Create reverse DNS zone
az network dns zone create \
  --resource-group myRG \
  --name 1.168.192.in-addr.arpa

# Create PTR record
az network dns record-set ptr create \
  --resource-group myRG \
  --zone-name 1.168.192.in-addr.arpa \
  --name 10

az network dns record-set ptr add-record \
  --resource-group myRG \
  --zone-name 1.168.192.in-addr.arpa \
  --record-set-name 10 \
  --ptrdname www.example.com
```

---

## Private DNS Zones

### Private DNS Zone Management
```bash
# Create private DNS zone
az network private-dns zone create \
  --resource-group myRG \
  --name contoso.local

# Link private DNS zone to virtual network
az network private-dns link vnet create \
  --resource-group myRG \
  --zone-name contoso.local \
  --name myVNetLink \
  --virtual-network myVNet \
  --registration-enabled true

# List virtual network links
az network private-dns link vnet list \
  --resource-group myRG \
  --zone-name contoso.local \
  --output table

# Update virtual network link
az network private-dns link vnet update \
  --resource-group myRG \
  --zone-name contoso.local \
  --name myVNetLink \
  --registration-enabled false

# Delete virtual network link
az network private-dns link vnet delete \
  --resource-group myRG \
  --zone-name contoso.local \
  --name myVNetLink \
  --yes
```

### Private DNS Records
```bash
# Create A record in private DNS zone
az network private-dns record-set a create \
  --resource-group myRG \
  --zone-name contoso.local \
  --name server1

az network private-dns record-set a add-record \
  --resource-group myRG \
  --zone-name contoso.local \
  --record-set-name server1 \
  --ipv4-address 10.0.1.10

# Create CNAME record in private DNS zone
az network private-dns record-set cname create \
  --resource-group myRG \
  --zone-name contoso.local \
  --name database

az network private-dns record-set cname set-record \
  --resource-group myRG \
  --zone-name contoso.local \
  --record-set-name database \
  --cname server1.contoso.local

# List private DNS records
az network private-dns record-set list \
  --resource-group myRG \
  --zone-name contoso.local \
  --output table
```

---

## DNS Record Operations

### List and Query Records
```bash
# List all record sets in a zone
az network dns record-set list \
  --resource-group myRG \
  --zone-name example.com \
  --output table

# List specific record type
az network dns record-set a list \
  --resource-group myRG \
  --zone-name example.com \
  --output table

# Show specific record set
az network dns record-set a show \
  --resource-group myRG \
  --zone-name example.com \
  --name www

# Query DNS record externally
nslookup www.example.com
dig www.example.com A
dig @8.8.8.8 example.com MX
```

### Update Record Properties
```bash
# Update record TTL
az network dns record-set a update \
  --resource-group myRG \
  --zone-name example.com \
  --name www \
  --set ttl=600

# Update record metadata
az network dns record-set a update \
  --resource-group myRG \
  --zone-name example.com \
  --name www \
  --set metadata.owner=webteam metadata.environment=production
```

### Delete Records
```bash
# Delete specific record from record set
az network dns record-set a remove-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 192.168.1.10

# Delete entire record set
az network dns record-set a delete \
  --resource-group myRG \
  --zone-name example.com \
  --name www \
  --yes

# Delete private DNS record set
az network private-dns record-set a delete \
  --resource-group myRG \
  --zone-name contoso.local \
  --name server1 \
  --yes
```

---

## DNS Zone Import and Export

### Export DNS Zone
```bash
# Export DNS zone to file
az network dns zone export \
  --resource-group myRG \
  --name example.com \
  --file-name example.com.zone

# Export with specific format
az network dns zone export \
  --resource-group myRG \
  --name example.com \
  --file-name example.com.txt
```

### Import DNS Zone
```bash
# Import DNS zone from file
az network dns zone import \
  --resource-group myRG \
  --name example.com \
  --file-name example.com.zone

# Import and replace existing records
az network dns zone import \
  --resource-group myRG \
  --name example.com \
  --file-name example.com.zone \
  --replace
```

---

## DNS Monitoring and Diagnostics

### DNS Analytics and Metrics
```bash
# Enable DNS analytics (requires Log Analytics workspace)
az monitor diagnostic-settings create \
  --name dns-analytics \
  --resource $(az network dns zone show --resource-group myRG --name example.com --query id -o tsv) \
  --workspace myLogAnalyticsWorkspace \
  --logs '[
    {
      "category": "QueryLogs",
      "enabled": true,
      "retentionPolicy": {
        "enabled": true,
        "days": 90
      }
    }
  ]'

# Query DNS metrics
az monitor metrics list \
  --resource $(az network dns zone show --resource-group myRG --name example.com --query id -o tsv) \
  --metric "QueryVolume" \
  --start-time $(date -u -d "24 hours ago" '+%Y-%m-%dT%H:%MZ') \
  --end-time $(date -u '+%Y-%m-%dT%H:%MZ')

# Create alert for high query volume
az monitor metrics alert create \
  --name "DNS-HighQueryVolume" \
  --resource-group myRG \
  --scopes $(az network dns zone show --resource-group myRG --name example.com --query id -o tsv) \
  --condition "avg QueryVolume > 10000" \
  --description "Alert when DNS query volume is high" \
  --evaluation-frequency 5m \
  --window-size 15m \
  --severity 2
```

### DNS Health Checks
```bash
# Test DNS resolution
nslookup www.example.com
dig www.example.com
host www.example.com

# Test from specific DNS server
nslookup www.example.com 8.8.8.8
dig @1.1.1.1 www.example.com

# Test reverse DNS
nslookup 192.168.1.10
dig -x 192.168.1.10

# Check DNS propagation
dig www.example.com @ns1-01.azure-dns.com
dig www.example.com @ns2-01.azure-dns.net
dig www.example.com @ns3-01.azure-dns.org
dig www.example.com @ns4-01.azure-dns.info
```

---

## Traffic Manager Integration

### Traffic Manager Profiles
```bash
# Create Traffic Manager profile
az network traffic-manager profile create \
  --resource-group myRG \
  --name myTrafficManager \
  --routing-method Performance \
  --unique-dns-name myapp-tm \
  --ttl 30 \
  --protocol HTTP \
  --port 80 \
  --path "/"

# Add endpoint to Traffic Manager
az network traffic-manager endpoint create \
  --resource-group myRG \
  --profile-name myTrafficManager \
  --name endpoint1 \
  --type azureEndpoints \
  --target-resource-id $(az network public-ip show --resource-group myRG --name myPublicIP --query id -o tsv) \
  --weight 100 \
  --priority 1

# Create CNAME record pointing to Traffic Manager
az network dns record-set cname set-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name app \
  --cname myapp-tm.trafficmanager.net
```

---

## DNS Security

### DNS Security Extensions (DNSSEC)
```bash
# Note: Azure DNS does not currently support DNSSEC signing
# However, you can configure DNSSEC for delegated subdomains

# Create NS records for DNSSEC-enabled subdomain
az network dns record-set ns create \
  --resource-group myRG \
  --zone-name example.com \
  --name secure

az network dns record-set ns add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name secure \
  --nsdname ns1.dnssec-provider.com

# Add DS record for DNSSEC chain of trust
az network dns record-set ds create \
  --resource-group myRG \
  --zone-name example.com \
  --name secure

az network dns record-set ds add-record \
  --resource-group myRG \
  --zone-name example.com \
  --record-set-name secure \
  --key-tag 12345 \
  --algorithm 7 \
  --digest-type 1 \
  --digest "1234567890ABCDEF"
```

### DNS Filtering and Protection
```bash
# Configure custom DNS servers for VNet (for DNS filtering)
az network vnet update \
  --resource-group myRG \
  --name myVNet \
  --dns-servers 168.63.129.16 8.8.8.8

# Create private DNS zone for blocking domains
az network private-dns zone create \
  --resource-group myRG \
  --name blocked.local

# Link to VNet
az network private-dns link vnet create \
  --resource-group myRG \
  --zone-name blocked.local \
  --name blockVNetLink \
  --virtual-network myVNet \
  --registration-enabled false

# Add A record pointing to sinkhole
az network private-dns record-set a create \
  --resource-group myRG \
  --zone-name blocked.local \
  --name malicious-site

az network private-dns record-set a add-record \
  --resource-group myRG \
  --zone-name blocked.local \
  --record-set-name malicious-site \
  --ipv4-address 127.0.0.1
```

---

## Automation Scripts

### DNS Zone Setup Script
```bash
#!/bin/bash
# Complete DNS zone setup script

RESOURCE_GROUP="myRG"
DOMAIN_NAME="example.com"
WEB_IP="192.168.1.10"
MAIL_SERVER="mail.example.com"

# Create DNS zone
az network dns zone create \
  --resource-group $RESOURCE_GROUP \
  --name $DOMAIN_NAME \
  --tags Environment=Production

echo "Created DNS zone: $DOMAIN_NAME"

# Create A record for www
az network dns record-set a create \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --name www \
  --ttl 300

az network dns record-set a add-record \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --record-set-name www \
  --ipv4-address $WEB_IP

# Create A record for root domain
az network dns record-set a create \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --name "@" \
  --ttl 300

az network dns record-set a add-record \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --record-set-name "@" \
  --ipv4-address $WEB_IP

# Create MX record
az network dns record-set mx create \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --name "@" \
  --ttl 3600

az network dns record-set mx add-record \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --record-set-name "@" \
  --exchange $MAIL_SERVER \
  --preference 10

# Create CNAME records
az network dns record-set cname create \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --name mail \
  --ttl 300

az network dns record-set cname set-record \
  --resource-group $RESOURCE_GROUP \
  --zone-name $DOMAIN_NAME \
  --record-set-name mail \
  --cname $MAIL_SERVER

# Display name servers
echo "DNS Zone created successfully!"
echo "Configure your domain registrar with these name servers:"
az network dns zone show --resource-group $RESOURCE_GROUP --name $DOMAIN_NAME --query nameServers -o table
```

### DNS Health Check Script
```bash
#!/bin/bash
# DNS health check and monitoring script

DOMAIN="example.com"
EXPECTED_IP="192.168.1.10"
DNS_SERVERS=("8.8.8.8" "1.1.1.1" "208.67.222.222")

echo "=== DNS Health Check for $DOMAIN ==="
echo "Expected IP: $EXPECTED_IP"
echo

# Test resolution from multiple DNS servers
for dns_server in "${DNS_SERVERS[@]}"; do
    echo "Testing DNS server: $dns_server"
    result=$(dig @$dns_server $DOMAIN A +short | head -1)
    
    if [ "$result" = "$EXPECTED_IP" ]; then
        echo "✓ $dns_server: $result (OK)"
    else
        echo "✗ $dns_server: $result (MISMATCH)"
    fi
done

echo

# Test Azure DNS servers
echo "Testing Azure DNS servers:"
azure_ns=$(az network dns zone show --resource-group myRG --name $DOMAIN --query nameServers[0] -o tsv)
result=$(dig @$azure_ns $DOMAIN A +short | head -1)

if [ "$result" = "$EXPECTED_IP" ]; then
    echo "✓ Azure DNS: $result (OK)"
else
    echo "✗ Azure DNS: $result (MISMATCH)"
fi

# Test different record types
echo
echo "Testing different record types:"
echo "A record: $(dig $DOMAIN A +short)"
echo "MX record: $(dig $DOMAIN MX +short)"
echo "TXT record: $(dig $DOMAIN TXT +short)"
echo "NS record: $(dig $DOMAIN NS +short)"

# Test reverse DNS
echo
echo "Testing reverse DNS:"
dig -x $EXPECTED_IP +short
```

### Bulk DNS Record Management
```bash
#!/bin/bash
# Bulk DNS record creation script

RESOURCE_GROUP="myRG"
ZONE_NAME="example.com"
RECORDS_FILE="dns_records.csv"

# CSV format: name,type,value,ttl
# Example: www,A,192.168.1.10,300
# Example: mail,CNAME,mail.provider.com,300

while IFS=',' read -r name type value ttl; do
    # Skip header line
    if [ "$name" = "name" ]; then
        continue
    fi
    
    echo "Creating $type record: $name -> $value"
    
    case $type in
        "A")
            az network dns record-set a create \
              --resource-group $RESOURCE_GROUP \
              --zone-name $ZONE_NAME \
              --name "$name" \
              --ttl $ttl
            
            az network dns record-set a add-record \
              --resource-group $RESOURCE_GROUP \
              --zone-name $ZONE_NAME \
              --record-set-name "$name" \
              --ipv4-address "$value"
            ;;
        "CNAME")
            az network dns record-set cname create \
              --resource-group $RESOURCE_GROUP \
              --zone-name $ZONE_NAME \
              --name "$name" \
              --ttl $ttl
            
            az network dns record-set cname set-record \
              --resource-group $RESOURCE_GROUP \
              --zone-name $ZONE_NAME \
              --record-set-name "$name" \
              --cname "$value"
            ;;
        "TXT")
            az network dns record-set txt create \
              --resource-group $RESOURCE_GROUP \
              --zone-name $ZONE_NAME \
              --name "$name" \
              --ttl $ttl
            
            az network dns record-set txt add-record \
              --resource-group $RESOURCE_GROUP \
              --zone-name $ZONE_NAME \
              --record-set-name "$name" \
              --value "$value"
            ;;
    esac
    
done < "$RECORDS_FILE"

echo "Bulk DNS record creation completed!"
```

---

## Troubleshooting

### Common DNS Issues

#### DNS Resolution Problems
```bash
# Check if DNS zone exists
az network dns zone show --resource-group myRG --name example.com

# Verify name servers
az network dns zone show --resource-group myRG --name example.com --query nameServers

# Test DNS resolution
nslookup www.example.com
dig www.example.com A

# Check DNS propagation
dig www.example.com @ns1-01.azure-dns.com
dig www.example.com @8.8.8.8

# Test from different locations
curl -s "https://www.whatsmydns.net/api/query?server=world&type=A&query=www.example.com"
```

#### Record Management Issues
```bash
# List all records in zone
az network dns record-set list --resource-group myRG --zone-name example.com --output table

# Check specific record
az network dns record-set a show --resource-group myRG --zone-name example.com --name www

# Verify record syntax
dig www.example.com A +trace

# Check TTL values
dig www.example.com A | grep -E "^www"
```

#### Private DNS Issues
```bash
# Check private DNS zone
az network private-dns zone show --resource-group myRG --name contoso.local

# Verify VNet links
az network private-dns link vnet list --resource-group myRG --zone-name contoso.local --output table

# Test private DNS resolution from VM
az vm run-command invoke \
  --resource-group myRG \
  --name myVM \
  --command-id RunShellScript \
  --scripts "nslookup server1.contoso.local"
```

#### Performance Issues
```bash
# Check DNS query metrics
az monitor metrics list \
  --resource $(az network dns zone show --resource-group myRG --name example.com --query id -o tsv) \
  --metric "QueryVolume" \
  --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Monitor DNS latency
dig www.example.com | grep "Query time"

# Test from multiple locations
for server in 8.8.8.8 1.1.1.1 208.67.222.222; do
    echo "Testing $server:"
    dig @$server www.example.com | grep "Query time"
done
```

---

## Best Practices

### DNS Configuration Best Practices
1. **Use appropriate TTL values** (300s for frequently changing records, 3600s+ for stable records)
2. **Implement redundancy** with multiple A records or MX records
3. **Use CNAME records** for aliases and subdomain management
4. **Regular backup** of DNS configurations
5. **Monitor DNS query patterns** and performance
6. **Use private DNS zones** for internal resources
7. **Implement proper naming conventions**
8. **Regular DNS health checks**

### Security Best Practices
1. **Restrict DNS zone management** using RBAC
2. **Monitor DNS changes** with activity logs
3. **Use private DNS** for internal services
4. **Implement DNS filtering** for security
5. **Regular security audits** of DNS configurations
6. **Use managed identities** for automated DNS management
7. **Monitor for DNS hijacking** attempts

### Performance Best Practices
1. **Optimize TTL values** based on change frequency
2. **Use geographically distributed** name servers
3. **Monitor DNS query performance**
4. **Implement DNS caching** strategies
5. **Use Traffic Manager** for global load balancing
6. **Regular performance testing**
7. **Monitor DNS propagation** times

### Operational Best Practices
1. **Automate DNS deployments** using scripts or ARM templates
2. **Implement change management** processes
3. **Regular backup and export** of DNS zones
4. **Monitor DNS health** continuously
5. **Document DNS architecture** and dependencies
6. **Use tags** for resource organization
7. **Implement disaster recovery** procedures

---

## Useful Links
- [Azure DNS Documentation](https://docs.microsoft.com/en-us/azure/dns/)
- [Azure Private DNS Documentation](https://docs.microsoft.com/en-us/azure/dns/private-dns-overview)
- [Azure CLI DNS Commands](https://docs.microsoft.com/en-us/cli/azure/network/dns)
- [DNS Best Practices](https://docs.microsoft.com/en-us/azure/dns/dns-best-practices)
- [Azure DNS Pricing](https://azure.microsoft.com/en-us/pricing/details/dns/)
