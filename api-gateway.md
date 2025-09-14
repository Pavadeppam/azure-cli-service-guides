# Azure API Management CLI Commands

## Overview
Azure API Management (APIM) is a fully managed service that helps organizations publish, secure, transform, maintain, and monitor APIs. This document provides comprehensive Azure CLI commands for managing API Management instances and operations.

---

## API Management Service

### Create API Management Service
```bash
# Create API Management service (Developer tier)
az apim create \
  --name myAPIManagement \
  --resource-group myRG \
  --location eastus \
  --publisher-email admin@company.com \
  --publisher-name "Company Name" \
  --sku-name Developer \
  --sku-capacity 1

# Create API Management service (Premium tier with availability zones)
az apim create \
  --name myAPIManagement \
  --resource-group myRG \
  --location eastus \
  --publisher-email admin@company.com \
  --publisher-name "Company Name" \
  --sku-name Premium \
  --sku-capacity 1 \
  --enable-managed-identity true \
  --zones 1 2 3

# Create with custom domain and SSL certificate
az apim create \
  --name myAPIManagement \
  --resource-group myRG \
  --location eastus \
  --publisher-email admin@company.com \
  --publisher-name "Company Name" \
  --sku-name Standard \
  --sku-capacity 1 \
  --virtual-network External
```

### List and Show API Management Services
```bash
# List all API Management services
az apim list --output table

# List API Management services in resource group
az apim list --resource-group myRG --output table

# Show API Management service details
az apim show --name myAPIManagement --resource-group myRG

# Get API Management service URLs
az apim show --name myAPIManagement --resource-group myRG --query "{GatewayURL:gatewayUrl,ManagementURL:managementApiUrl,PortalURL:portalUrl}"
```

### Update API Management Service
```bash
# Update API Management service
az apim update \
  --name myAPIManagement \
  --resource-group myRG \
  --publisher-email newemail@company.com \
  --publisher-name "New Company Name"

# Scale API Management service
az apim update \
  --name myAPIManagement \
  --resource-group myRG \
  --sku-capacity 2

# Enable managed identity
az apim update \
  --name myAPIManagement \
  --resource-group myRG \
  --enable-managed-identity true
```

### Delete API Management Service
```bash
# Delete API Management service
az apim delete --name myAPIManagement --resource-group myRG --yes

# Delete with no wait
az apim delete --name myAPIManagement --resource-group myRG --yes --no-wait
```

---

## API Operations

### Create and Import APIs
```bash
# Create blank API
az apim api create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --display-name "My API" \
  --path "myapi" \
  --protocols https \
  --service-url "https://backend.company.com"

# Import API from OpenAPI specification
az apim api import \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id petstore \
  --display-name "Pet Store API" \
  --path "petstore" \
  --specification-format OpenApi \
  --specification-url "https://petstore.swagger.io/v2/swagger.json"

# Import API from WSDL
az apim api import \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id calculator \
  --display-name "Calculator API" \
  --path "calculator" \
  --specification-format Wsdl \
  --specification-url "http://www.dneonline.com/calculator.asmx?wsdl"

# Import API from file
az apim api import \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id fileapi \
  --display-name "File API" \
  --path "fileapi" \
  --specification-format OpenApi \
  --specification-path ./api-spec.json
```

### List and Show APIs
```bash
# List all APIs
az apim api list --resource-group myRG --service-name myAPIManagement --output table

# Show API details
az apim api show --resource-group myRG --service-name myAPIManagement --api-id myAPI

# Get API operations
az apim api operation list --resource-group myRG --service-name myAPIManagement --api-id myAPI --output table

# Show specific operation
az apim api operation show \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id get-users
```

### Update and Delete APIs
```bash
# Update API
az apim api update \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --display-name "Updated API Name" \
  --service-url "https://newbackend.company.com"

# Delete API
az apim api delete \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --delete-revisions true
```

---

## API Operations Management

### Create API Operations
```bash
# Create GET operation
az apim api operation create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id get-users \
  --display-name "Get Users" \
  --method GET \
  --url-template "/users"

# Create POST operation with parameters
az apim api operation create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id create-user \
  --display-name "Create User" \
  --method POST \
  --url-template "/users" \
  --description "Create a new user"

# Create operation with path parameters
az apim api operation create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id get-user \
  --display-name "Get User by ID" \
  --method GET \
  --url-template "/users/{id}"
```

### Update and Delete Operations
```bash
# Update operation
az apim api operation update \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id get-users \
  --display-name "Get All Users" \
  --description "Retrieve all users from the system"

# Delete operation
az apim api operation delete \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id get-users
```

---

## Products and Subscriptions

### Create and Manage Products
```bash
# Create product
az apim product create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --product-id starter \
  --display-name "Starter Plan" \
  --description "Basic API access plan" \
  --state published \
  --subscription-required true \
  --approval-required false

# Add API to product
az apim product api create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --product-id starter \
  --api-id myAPI

# List products
az apim product list --resource-group myRG --service-name myAPIManagement --output table

# Show product details
az apim product show --resource-group myRG --service-name myAPIManagement --product-id starter
```

### Manage Subscriptions
```bash
# Create subscription
az apim subscription create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --subscription-id user123-subscription \
  --display-name "User 123 Subscription" \
  --scope "/products/starter" \
  --user-id user123

# List subscriptions
az apim subscription list --resource-group myRG --service-name myAPIManagement --output table

# Show subscription details
az apim subscription show \
  --resource-group myRG \
  --service-name myAPIManagement \
  --subscription-id user123-subscription

# Regenerate subscription keys
az apim subscription regenerate-key \
  --resource-group myRG \
  --service-name myAPIManagement \
  --subscription-id user123-subscription \
  --key-type primary
```

---

## Policies

### API-Level Policies
```bash
# Set API-level policy
az apim api policy create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --policy-content '<policies>
    <inbound>
      <rate-limit calls="100" renewal-period="60" />
      <cors>
        <allowed-origins>
          <origin>*</origin>
        </allowed-origins>
        <allowed-methods>
          <method>GET</method>
          <method>POST</method>
        </allowed-methods>
      </cors>
    </inbound>
    <backend>
      <forward-request />
    </backend>
    <outbound />
    <on-error />
  </policies>'

# Get API policy
az apim api policy show --resource-group myRG --service-name myAPIManagement --api-id myAPI

# Delete API policy
az apim api policy delete --resource-group myRG --service-name myAPIManagement --api-id myAPI
```

### Operation-Level Policies
```bash
# Set operation-level policy
az apim api operation policy create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id get-users \
  --policy-content '<policies>
    <inbound>
      <rate-limit calls="10" renewal-period="60" />
      <cache-lookup vary-by-developer="false" vary-by-developer-groups="false" />
    </inbound>
    <backend>
      <forward-request />
    </backend>
    <outbound>
      <cache-store duration="300" />
    </outbound>
    <on-error />
  </policies>'

# Get operation policy
az apim api operation policy show \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --operation-id get-users
```

### Global Policies
```bash
# Set global policy
az apim policy create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --policy-content '<policies>
    <inbound>
      <ip-filter action="allow">
        <address-range from="192.168.1.1" to="192.168.1.255" />
      </ip-filter>
    </inbound>
    <backend>
      <forward-request />
    </backend>
    <outbound />
    <on-error />
  </policies>'

# Get global policy
az apim policy show --resource-group myRG --service-name myAPIManagement
```

---

## Users and Groups

### Manage Users
```bash
# Create user
az apim user create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --user-id user123 \
  --email user@company.com \
  --first-name John \
  --last-name Doe \
  --password "SecurePassword123!"

# List users
az apim user list --resource-group myRG --service-name myAPIManagement --output table

# Show user details
az apim user show --resource-group myRG --service-name myAPIManagement --user-id user123

# Update user
az apim user update \
  --resource-group myRG \
  --service-name myAPIManagement \
  --user-id user123 \
  --email newemail@company.com \
  --first-name Jane

# Delete user
az apim user delete --resource-group myRG --service-name myAPIManagement --user-id user123
```

### Manage Groups
```bash
# Create group
az apim group create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --group-id developers \
  --display-name "Developers" \
  --description "Developer group with extended access"

# List groups
az apim group list --resource-group myRG --service-name myAPIManagement --output table

# Add user to group
az apim group user create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --group-id developers \
  --user-id user123

# List group users
az apim group user list \
  --resource-group myRG \
  --service-name myAPIManagement \
  --group-id developers \
  --output table
```

---

## Backends and Named Values

### Manage Backends
```bash
# Create backend
az apim backend create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --backend-id backend1 \
  --url "https://backend.company.com" \
  --protocol http \
  --title "Primary Backend"

# List backends
az apim backend list --resource-group myRG --service-name myAPIManagement --output table

# Show backend details
az apim backend show --resource-group myRG --service-name myAPIManagement --backend-id backend1

# Update backend
az apim backend update \
  --resource-group myRG \
  --service-name myAPIManagement \
  --backend-id backend1 \
  --url "https://newbackend.company.com"
```

### Manage Named Values
```bash
# Create named value (property)
az apim nv create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --named-value-id BackendURL \
  --display-name "Backend URL" \
  --value "https://api.backend.com" \
  --secret false

# Create secret named value
az apim nv create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --named-value-id ApiKey \
  --display-name "API Key" \
  --value "secret-api-key-value" \
  --secret true

# List named values
az apim nv list --resource-group myRG --service-name myAPIManagement --output table

# Show named value
az apim nv show --resource-group myRG --service-name myAPIManagement --named-value-id BackendURL

# Update named value
az apim nv update \
  --resource-group myRG \
  --service-name myAPIManagement \
  --named-value-id BackendURL \
  --value "https://newapi.backend.com"
```

---

## Security and Authentication

### Certificates
```bash
# Upload certificate
az apim certificate create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --certificate-id mycert \
  --certificate-path ./certificate.pfx \
  --certificate-password "password"

# List certificates
az apim certificate list --resource-group myRG --service-name myAPIManagement --output table

# Show certificate details
az apim certificate show --resource-group myRG --service-name myAPIManagement --certificate-id mycert

# Delete certificate
az apim certificate delete --resource-group myRG --service-name myAPIManagement --certificate-id mycert
```

### Identity Providers
```bash
# Configure Azure AD identity provider
az apim identity-provider create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --identity-provider-name aad \
  --client-id "azure-ad-app-id" \
  --client-secret "azure-ad-app-secret" \
  --authority "https://login.microsoftonline.com/tenant-id"

# List identity providers
az apim identity-provider list --resource-group myRG --service-name myAPIManagement --output table

# Show identity provider
az apim identity-provider show \
  --resource-group myRG \
  --service-name myAPIManagement \
  --identity-provider-name aad
```

---

## Networking and Custom Domains

### Virtual Network Integration
```bash
# Update API Management to use virtual network
az apim update \
  --name myAPIManagement \
  --resource-group myRG \
  --virtual-network External \
  --virtual-network-configuration subnet="/subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Network/virtualNetworks/myVNet/subnets/apim-subnet"

# Configure internal virtual network
az apim update \
  --name myAPIManagement \
  --resource-group myRG \
  --virtual-network Internal \
  --virtual-network-configuration subnet="/subscriptions/{sub}/resourceGroups/myRG/providers/Microsoft.Network/virtualNetworks/myVNet/subnets/apim-subnet"
```

### Custom Domains
```bash
# Configure custom domain for gateway
az apim hostname create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --hostname-type Proxy \
  --hostname "api.company.com" \
  --certificate-path ./api-cert.pfx \
  --certificate-password "password"

# Configure custom domain for developer portal
az apim hostname create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --hostname-type Portal \
  --hostname "portal.company.com" \
  --certificate-path ./portal-cert.pfx \
  --certificate-password "password"

# List custom domains
az apim hostname list --resource-group myRG --service-name myAPIManagement --output table
```

---

## Monitoring and Diagnostics

### Diagnostic Settings
```bash
# Enable diagnostic logging
az monitor diagnostic-settings create \
  --name myAPIMDiagnostics \
  --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) \
  --workspace myLogAnalyticsWorkspace \
  --logs '[
    {
      "category": "GatewayLogs",
      "enabled": true,
      "retentionPolicy": {
        "enabled": true,
        "days": 90
      }
    },
    {
      "category": "WebSocketConnectionLogs",
      "enabled": true,
      "retentionPolicy": {
        "enabled": true,
        "days": 90
      }
    }
  ]' \
  --metrics '[
    {
      "category": "Gateway Requests",
      "enabled": true,
      "retentionPolicy": {
        "enabled": true,
        "days": 90
      }
    }
  ]'

# List diagnostic settings
az monitor diagnostic-settings list \
  --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv)
```

### Metrics and Alerts
```bash
# Get API Management metrics
az monitor metrics list \
  --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) \
  --metric "Requests" \
  --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ') \
  --end-time $(date -u '+%Y-%m-%dT%H:%MZ')

# Create alert for high request count
az monitor metrics alert create \
  --name "APIM-HighRequestCount" \
  --resource-group myRG \
  --scopes $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) \
  --condition "avg Requests > 1000" \
  --description "Alert when request count is high" \
  --evaluation-frequency 5m \
  --window-size 15m \
  --severity 2

# Create alert for failed requests
az monitor metrics alert create \
  --name "APIM-FailedRequests" \
  --resource-group myRG \
  --scopes $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) \
  --condition "avg FailedRequests > 10" \
  --description "Alert when failed requests exceed threshold" \
  --evaluation-frequency 5m \
  --window-size 15m \
  --severity 1
```

---

## Developer Portal

### Portal Configuration
```bash
# Get portal settings
az apim portal-config show --resource-group myRG --service-name myAPIManagement

# Enable portal
az apim portal-config update \
  --resource-group myRG \
  --service-name myAPIManagement \
  --portal-enabled true

# Configure portal delegation
az apim portal-config update \
  --resource-group myRG \
  --service-name myAPIManagement \
  --delegation-enabled true \
  --delegation-url "https://company.com/delegation" \
  --delegation-validation-key "validation-key"
```

### Portal Content Management
```bash
# Publish portal content
az apim portal publish --resource-group myRG --service-name myAPIManagement

# Get portal revision
az apim portal-revision show --resource-group myRG --service-name myAPIManagement

# Create portal revision
az apim portal-revision create \
  --resource-group myRG \
  --service-name myAPIManagement \
  --description "Updated portal content"
```

---

## Backup and Restore

### Service Backup
```bash
# Backup API Management service
az apim backup \
  --resource-group myRG \
  --name myAPIManagement \
  --backup-name "apim-backup-$(date +%Y%m%d)" \
  --storage-account-name mystorageaccount \
  --storage-account-container backups \
  --storage-account-key $(az storage account keys list --account-name mystorageaccount --query '[0].value' -o tsv)

# Restore API Management service
az apim restore \
  --resource-group myRG \
  --name myAPIManagement \
  --backup-name "apim-backup-20231201" \
  --storage-account-name mystorageaccount \
  --storage-account-container backups \
  --storage-account-key $(az storage account keys list --account-name mystorageaccount --query '[0].value' -o tsv)
```

### Configuration Export/Import
```bash
# Export API configuration
az apim api export \
  --resource-group myRG \
  --service-name myAPIManagement \
  --api-id myAPI \
  --format openapi+json \
  --export-path ./api-export.json

# Export all APIs
az apim api list --resource-group myRG --service-name myAPIManagement --query "[].name" -o tsv | while read api; do
  az apim api export \
    --resource-group myRG \
    --service-name myAPIManagement \
    --api-id $api \
    --format openapi+json \
    --export-path ./${api}-export.json
done
```

---

## Automation Scripts

### API Management Setup Script
```bash
#!/bin/bash
# Complete API Management setup script

RESOURCE_GROUP="myRG"
APIM_NAME="myAPIManagement"
LOCATION="eastus"
PUBLISHER_EMAIL="admin@company.com"
PUBLISHER_NAME="Company Name"

# Create API Management service
az apim create \
  --name $APIM_NAME \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --publisher-email $PUBLISHER_EMAIL \
  --publisher-name "$PUBLISHER_NAME" \
  --sku-name Developer \
  --sku-capacity 1

# Wait for deployment to complete
echo "Waiting for API Management service to be ready..."
az apim wait --name $APIM_NAME --resource-group $RESOURCE_GROUP --created

# Create starter product
az apim product create \
  --resource-group $RESOURCE_GROUP \
  --service-name $APIM_NAME \
  --product-id starter \
  --display-name "Starter Plan" \
  --description "Basic API access plan" \
  --state published \
  --subscription-required true \
  --approval-required false

# Create unlimited product
az apim product create \
  --resource-group $RESOURCE_GROUP \
  --service-name $APIM_NAME \
  --product-id unlimited \
  --display-name "Unlimited Plan" \
  --description "Unlimited API access plan" \
  --state published \
  --subscription-required true \
  --approval-required true

# Enable diagnostic logging
az monitor diagnostic-settings create \
  --name "${APIM_NAME}-diagnostics" \
  --resource $(az apim show --name $APIM_NAME --resource-group $RESOURCE_GROUP --query id -o tsv) \
  --workspace myLogAnalyticsWorkspace \
  --logs '[{"category": "GatewayLogs", "enabled": true}]' \
  --metrics '[{"category": "Gateway Requests", "enabled": true}]'

echo "API Management service $APIM_NAME created successfully"
```

### API Deployment Script
```bash
#!/bin/bash
# API deployment automation script

RESOURCE_GROUP="myRG"
APIM_NAME="myAPIManagement"
API_ID="petstore"
API_SPEC_URL="https://petstore.swagger.io/v2/swagger.json"

# Import API from OpenAPI spec
az apim api import \
  --resource-group $RESOURCE_GROUP \
  --service-name $APIM_NAME \
  --api-id $API_ID \
  --display-name "Pet Store API" \
  --path "petstore" \
  --specification-format OpenApi \
  --specification-url $API_SPEC_URL

# Add API to products
az apim product api create \
  --resource-group $RESOURCE_GROUP \
  --service-name $APIM_NAME \
  --product-id starter \
  --api-id $API_ID

az apim product api create \
  --resource-group $RESOURCE_GROUP \
  --service-name $APIM_NAME \
  --product-id unlimited \
  --api-id $API_ID

# Apply rate limiting policy
az apim api policy create \
  --resource-group $RESOURCE_GROUP \
  --service-name $APIM_NAME \
  --api-id $API_ID \
  --policy-content '<policies>
    <inbound>
      <rate-limit calls="100" renewal-period="60" />
      <cors>
        <allowed-origins><origin>*</origin></allowed-origins>
        <allowed-methods><method>*</method></allowed-methods>
        <allowed-headers><header>*</header></allowed-headers>
      </cors>
    </inbound>
    <backend><forward-request /></backend>
    <outbound />
    <on-error />
  </policies>'

echo "API $API_ID deployed successfully to $APIM_NAME"
```

---

## Troubleshooting

### Common Issues and Solutions

#### Service Connectivity Issues
```bash
# Check API Management service status
az apim show --name myAPIManagement --resource-group myRG --query "provisioningState"

# Test gateway connectivity
curl -I https://myapimanagement.azure-api.net

# Check backend connectivity
az apim backend show --resource-group myRG --service-name myAPIManagement --backend-id backend1

# Test API endpoint
curl -H "Ocp-Apim-Subscription-Key: your-subscription-key" \
  https://myapimanagement.azure-api.net/petstore/pet/1
```

#### Performance Issues
```bash
# Check API Management metrics
az monitor metrics list \
  --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) \
  --metric "Requests,Duration,BackendDuration" \
  --start-time $(date -u -d "1 hour ago" '+%Y-%m-%dT%H:%MZ')

# Check for throttling
az monitor metrics list \
  --resource $(az apim show --name myAPIManagement --resource-group myRG --query id -o tsv) \
  --metric "FailedRequests" \
  --filter "ResultType eq 'Throttled'"

# Review gateway logs
az monitor log-analytics query \
  --workspace myLogAnalyticsWorkspace \
  --analytics-query "ApiManagementGatewayLogs | where TimeGenerated > ago(1h) | where ResponseCode >= 400"
```

#### Authentication Issues
```bash
# Check subscription key
az apim subscription show \
  --resource-group myRG \
  --service-name myAPIManagement \
  --subscription-id user123-subscription

# Verify user access
az apim user show --resource-group myRG --service-name myAPIManagement --user-id user123

# Check product access
az apim product api list \
  --resource-group myRG \
  --service-name myAPIManagement \
  --product-id starter
```

---

## Best Practices

### Security Best Practices
1. **Use subscription keys for API access control**
2. **Implement proper CORS policies**
3. **Use HTTPS for all API endpoints**
4. **Implement rate limiting and throttling**
5. **Use managed identities for backend authentication**
6. **Regularly rotate subscription keys**
7. **Implement IP filtering when appropriate**
8. **Use certificate-based authentication for sensitive APIs**

### Performance Best Practices
1. **Implement caching policies for frequently accessed data**
2. **Use compression for large responses**
3. **Optimize backend service performance**
4. **Monitor and alert on key metrics**
5. **Use appropriate pricing tiers for workload**
6. **Implement circuit breaker patterns**
7. **Use connection pooling for backend services**

### Operational Best Practices
1. **Regular backup of API Management configuration**
2. **Use infrastructure as code for deployments**
3. **Implement comprehensive monitoring and logging**
4. **Use staging environments for testing**
5. **Document APIs thoroughly**
6. **Implement proper versioning strategies**
7. **Regular security audits and reviews**
8. **Use named values for configuration management**

### Cost Optimization
1. **Choose appropriate pricing tier**
2. **Monitor usage patterns**
3. **Implement efficient caching strategies**
4. **Regular cleanup of unused resources**
5. **Use reserved capacity for predictable workloads**
6. **Monitor and optimize data transfer costs**

---

## Useful Links
- [Azure API Management Documentation](https://docs.microsoft.com/en-us/azure/api-management/)
- [API Management REST API Reference](https://docs.microsoft.com/en-us/rest/api/apimanagement/)
- [Azure CLI API Management Commands](https://docs.microsoft.com/en-us/cli/azure/apim)
- [API Management Best Practices](https://docs.microsoft.com/en-us/azure/api-management/api-management-howto-policies)
- [API Management Pricing](https://azure.microsoft.com/en-us/pricing/details/api-management/)
