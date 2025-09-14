# Azure Functions Management

## Overview
This document covers creating, managing, and deploying Azure Functions using Azure CLI. Azure Functions is a serverless compute service that enables you to run code on-demand without managing infrastructure.

## Prerequisites
- Azure CLI installed and logged in
- Azure Functions Core Tools installed
- Resource group created
- Storage account (required for function apps)

## Function App Operations

### Create Function App
```bash
# Create consumption plan function app
az functionapp create \
  --resource-group myResourceGroup \
  --consumption-plan-location eastus \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4 \
  --name myFunctionApp \
  --storage-account mystorageaccount

# Create with dedicated App Service plan
az appservice plan create \
  --name myAppServicePlan \
  --resource-group myResourceGroup \
  --sku B1 \
  --is-linux

az functionapp create \
  --resource-group myResourceGroup \
  --plan myAppServicePlan \
  --runtime python \
  --runtime-version 3.9 \
  --functions-version 4 \
  --name myPythonFunctionApp \
  --storage-account mystorageaccount \
  --os-type Linux
```

### Function App with Advanced Configuration
```bash
# Create function app with Application Insights
az extension add --name application-insights

az monitor app-insights component create \
  --app myFunctionAppInsights \
  --location eastus \
  --resource-group myResourceGroup

az functionapp create \
  --resource-group myResourceGroup \
  --consumption-plan-location eastus \
  --runtime dotnet \
  --runtime-version 6 \
  --functions-version 4 \
  --name myDotNetFunctionApp \
  --storage-account mystorageaccount \
  --app-insights myFunctionAppInsights \
  --app-insights-key $(az monitor app-insights component show --app myFunctionAppInsights --resource-group myResourceGroup --query instrumentationKey -o tsv)
```

### List Function Apps
```bash
# List all function apps in resource group
az functionapp list --resource-group myResourceGroup --output table

# List all function apps in subscription
az functionapp list --output table

# Show specific function app
az functionapp show --name myFunctionApp --resource-group myResourceGroup
```

## Function Management

### List Functions
```bash
# List functions in function app
az functionapp function list --name myFunctionApp --resource-group myResourceGroup

# Show function details
az functionapp function show \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --function-name HttpTrigger1
```

### Function Keys
```bash
# Get function keys
az functionapp function keys list \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --function-name HttpTrigger1

# Get master key
az functionapp keys list \
  --name myFunctionApp \
  --resource-group myResourceGroup

# Create new function key
az functionapp function keys set \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --function-name HttpTrigger1 \
  --key-name mykey \
  --key-value mySecretKey123
```

## Configuration and Settings

### Application Settings
```bash
# Set application settings
az functionapp config appsettings set \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --settings \
    "CUSTOM_SETTING=value1" \
    "DATABASE_URL=server=myserver;database=mydb" \
    "API_KEY=secretkey123"

# List application settings
az functionapp config appsettings list \
  --name myFunctionApp \
  --resource-group myResourceGroup

# Delete application setting
az functionapp config appsettings delete \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --setting-names CUSTOM_SETTING
```

### Connection Strings
```bash
# Set connection string
az functionapp config connection-string set \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --connection-string-type SQLServer \
  --settings mydb="Server=myserver;Database=mydb;User Id=user;Password=pass;"

# List connection strings
az functionapp config connection-string list \
  --name myFunctionApp \
  --resource-group myResourceGroup
```

### CORS Configuration
```bash
# Set CORS allowed origins
az functionapp cors add \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --allowed-origins https://mywebsite.com https://localhost:3000

# List CORS settings
az functionapp cors show \
  --name myFunctionApp \
  --resource-group myResourceGroup

# Remove CORS origin
az functionapp cors remove \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --allowed-origins https://localhost:3000
```

## Deployment

### Deploy from Local Project
```bash
# Initialize new function project locally
func init myFunctionProject --worker-runtime node --language javascript
cd myFunctionProject

# Create new function
func new --name HttpTrigger --template "HTTP trigger" --authlevel anonymous

# Deploy to Azure
func azure functionapp publish myFunctionApp

# Deploy with build
func azure functionapp publish myFunctionApp --build remote
```

### Deploy from ZIP
```bash
# Create deployment package
zip -r function-app.zip . -x "*.git*" "node_modules/*" ".vscode/*"

# Deploy ZIP package
az functionapp deployment source config-zip \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --src function-app.zip
```

### Deploy from GitHub
```bash
# Configure GitHub deployment
az functionapp deployment source config \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --repo-url https://github.com/username/my-function-app \
  --branch main \
  --manual-integration

# Configure with GitHub Actions
az functionapp deployment github-actions add \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --repo https://github.com/username/my-function-app \
  --branch main \
  --login-with-github
```

## Scaling and Performance

### Scaling Configuration
```bash
# Set always-on for dedicated plans
az functionapp config set \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --always-on true

# Configure scale settings for premium plan
az functionapp plan update \
  --name myPremiumPlan \
  --resource-group myResourceGroup \
  --max-burst 20 \
  --min-instances 2
```

### Premium Plan
```bash
# Create premium plan
az functionapp plan create \
  --resource-group myResourceGroup \
  --name myPremiumPlan \
  --location eastus \
  --sku EP1 \
  --is-linux

# Create function app on premium plan
az functionapp create \
  --resource-group myResourceGroup \
  --plan myPremiumPlan \
  --runtime python \
  --runtime-version 3.9 \
  --functions-version 4 \
  --name myPremiumFunctionApp \
  --storage-account mystorageaccount \
  --os-type Linux
```

## Monitoring and Diagnostics

### Application Insights Integration
```bash
# Enable Application Insights
az functionapp config appsettings set \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --settings "APPINSIGHTS_INSTRUMENTATIONKEY=$(az monitor app-insights component show --app myFunctionAppInsights --resource-group myResourceGroup --query instrumentationKey -o tsv)"

# Configure sampling
az functionapp config appsettings set \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --settings "APPINSIGHTS_SAMPLING_PERCENTAGE=50"
```

### Log Streaming
```bash
# Stream logs in real-time
az functionapp log tail --name myFunctionApp --resource-group myResourceGroup

# Download logs
az functionapp log download \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --log-file function-logs.zip
```

### Diagnostic Settings
```bash
# Enable diagnostic logs
az monitor diagnostic-settings create \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Web/sites/myFunctionApp \
  --name myDiagnosticSetting \
  --workspace /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.OperationalInsights/workspaces/myLogAnalyticsWorkspace \
  --logs '[{"category":"FunctionAppLogs","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'
```

## Security

### Managed Identity
```bash
# Enable system-assigned managed identity
az functionapp identity assign \
  --name myFunctionApp \
  --resource-group myResourceGroup

# Create user-assigned managed identity
az identity create \
  --name myFunctionIdentity \
  --resource-group myResourceGroup

# Assign user-assigned identity to function app
az functionapp identity assign \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --identities /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.ManagedIdentity/userAssignedIdentities/myFunctionIdentity
```

### Key Vault Integration
```bash
# Create Key Vault
az keyvault create \
  --name myFunctionKeyVault \
  --resource-group myResourceGroup \
  --location eastus

# Add secret to Key Vault
az keyvault secret set \
  --vault-name myFunctionKeyVault \
  --name DatabasePassword \
  --value "MySecretPassword123!"

# Grant function app access to Key Vault
FUNCTION_PRINCIPAL_ID=$(az functionapp identity show --name myFunctionApp --resource-group myResourceGroup --query principalId -o tsv)

az keyvault set-policy \
  --name myFunctionKeyVault \
  --object-id $FUNCTION_PRINCIPAL_ID \
  --secret-permissions get

# Reference Key Vault secret in app settings
az functionapp config appsettings set \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --settings "DatabasePassword=@Microsoft.KeyVault(VaultName=myFunctionKeyVault;SecretName=DatabasePassword)"
```

### Authentication and Authorization
```bash
# Enable Azure AD authentication
az functionapp auth update \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --enabled true \
  --action LoginWithAzureActiveDirectory \
  --aad-client-id {client-id} \
  --aad-client-secret {client-secret} \
  --aad-tenant-id {tenant-id}

# Configure allowed external redirect URLs
az functionapp auth update \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --aad-allowed-token-audiences "https://myapp.azurewebsites.net"
```

## Networking

### Virtual Network Integration
```bash
# Create virtual network and subnet
az network vnet create \
  --resource-group myResourceGroup \
  --name myVNet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name mySubnet \
  --subnet-prefix 10.0.1.0/24

# Enable VNet integration (Premium plan required)
az functionapp vnet-integration add \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --vnet myVNet \
  --subnet mySubnet
```

### Private Endpoints
```bash
# Create private endpoint subnet
az network vnet subnet create \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name privateEndpointSubnet \
  --address-prefixes 10.0.2.0/24

# Create private endpoint
az network private-endpoint create \
  --resource-group myResourceGroup \
  --name myFunctionAppPrivateEndpoint \
  --vnet-name myVNet \
  --subnet privateEndpointSubnet \
  --private-connection-resource-id /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Web/sites/myFunctionApp \
  --group-id sites \
  --connection-name myFunctionAppConnection
```

## Backup and Disaster Recovery

### Backup Configuration
```bash
# Create storage account for backups
az storage account create \
  --name mybackupstorage \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Standard_LRS

# Configure backup
az functionapp config backup create \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --storage-account-url "https://mybackupstorage.blob.core.windows.net/backups" \
  --frequency-interval 1 \
  --frequency-unit Day \
  --retention-period-in-days 30 \
  --backup-name DailyBackup
```

### Slot Management
```bash
# Create deployment slot
az functionapp deployment slot create \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --slot staging

# Deploy to slot
func azure functionapp publish myFunctionApp --slot staging

# Swap slots
az functionapp deployment slot swap \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --slot staging \
  --target-slot production
```

## Different Runtime Examples

### Node.js Function App
```bash
# Create Node.js function app
az functionapp create \
  --resource-group myResourceGroup \
  --consumption-plan-location eastus \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4 \
  --name myNodeFunctionApp \
  --storage-account mystorageaccount

# Local development
mkdir my-node-functions && cd my-node-functions
func init . --worker-runtime node --language javascript
func new --name HttpTrigger --template "HTTP trigger"
```

### Python Function App
```bash
# Create Python function app
az functionapp create \
  --resource-group myResourceGroup \
  --consumption-plan-location eastus \
  --runtime python \
  --runtime-version 3.9 \
  --functions-version 4 \
  --name myPythonFunctionApp \
  --storage-account mystorageaccount \
  --os-type Linux

# Local development
mkdir my-python-functions && cd my-python-functions
func init . --worker-runtime python
func new --name HttpTrigger --template "HTTP trigger"
```

### .NET Function App
```bash
# Create .NET function app
az functionapp create \
  --resource-group myResourceGroup \
  --consumption-plan-location eastus \
  --runtime dotnet \
  --runtime-version 6 \
  --functions-version 4 \
  --name myDotNetFunctionApp \
  --storage-account mystorageaccount

# Local development
mkdir my-dotnet-functions && cd my-dotnet-functions
func init . --worker-runtime dotnet
func new --name HttpTrigger --template "HTTP trigger"
```

## Troubleshooting

### Common Issues
```bash
# Check function app status
az functionapp show \
  --name myFunctionApp \
  --resource-group myResourceGroup \
  --query state

# Restart function app
az functionapp restart \
  --name myFunctionApp \
  --resource-group myResourceGroup

# Check deployment status
az functionapp deployment list-publishing-credentials \
  --name myFunctionApp \
  --resource-group myResourceGroup

# Validate function app configuration
az functionapp config show \
  --name myFunctionApp \
  --resource-group myResourceGroup
```

### Performance Diagnostics
```bash
# Check function execution metrics
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Web/sites/myFunctionApp \
  --metric FunctionExecutionCount \
  --start-time 2023-01-01T00:00:00Z \
  --end-time 2023-01-02T00:00:00Z

# Check function execution duration
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Web/sites/myFunctionApp \
  --metric FunctionExecutionUnits
```

## Automation Scripts

### Function App Deployment Pipeline
```bash
#!/bin/bash
# Complete function app deployment script

RG_NAME="function-app-rg"
STORAGE_NAME="funcappstorage$(date +%s)"
FUNCTION_APP_NAME="myapp-functions"
LOCATION="eastus"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create storage account
az storage account create \
  --name $STORAGE_NAME \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --sku Standard_LRS

# Create Application Insights
az monitor app-insights component create \
  --app $FUNCTION_APP_NAME-insights \
  --location $LOCATION \
  --resource-group $RG_NAME

# Create function app
az functionapp create \
  --resource-group $RG_NAME \
  --consumption-plan-location $LOCATION \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4 \
  --name $FUNCTION_APP_NAME \
  --storage-account $STORAGE_NAME \
  --app-insights $FUNCTION_APP_NAME-insights

# Configure application settings
az functionapp config appsettings set \
  --name $FUNCTION_APP_NAME \
  --resource-group $RG_NAME \
  --settings \
    "NODE_ENV=production" \
    "WEBSITE_NODE_DEFAULT_VERSION=~18"

# Deploy function code (assumes local project exists)
if [ -d "./function-code" ]; then
  cd function-code
  func azure functionapp publish $FUNCTION_APP_NAME
  cd ..
fi

echo "Function app '$FUNCTION_APP_NAME' deployed successfully!"
echo "URL: https://$FUNCTION_APP_NAME.azurewebsites.net"
```

### Multi-Environment Setup
```bash
#!/bin/bash
# Create function apps for different environments

ENVIRONMENTS=("dev" "staging" "prod")
BASE_NAME="myapp"
RG_NAME="function-apps-rg"
LOCATION="eastus"

for env in "${ENVIRONMENTS[@]}"; do
  STORAGE_NAME="${BASE_NAME}${env}storage$(date +%s)"
  FUNCTION_APP_NAME="${BASE_NAME}-${env}-functions"
  
  echo "Creating $env environment..."
  
  # Create storage account
  az storage account create \
    --name $STORAGE_NAME \
    --resource-group $RG_NAME \
    --location $LOCATION \
    --sku Standard_LRS
  
  # Determine plan type based on environment
  if [ "$env" = "prod" ]; then
    # Create premium plan for production
    PLAN_NAME="${BASE_NAME}-${env}-plan"
    az functionapp plan create \
      --resource-group $RG_NAME \
      --name $PLAN_NAME \
      --location $LOCATION \
      --sku EP1
    
    az functionapp create \
      --resource-group $RG_NAME \
      --plan $PLAN_NAME \
      --runtime node \
      --runtime-version 18 \
      --functions-version 4 \
      --name $FUNCTION_APP_NAME \
      --storage-account $STORAGE_NAME
  else
    # Use consumption plan for dev/staging
    az functionapp create \
      --resource-group $RG_NAME \
      --consumption-plan-location $LOCATION \
      --runtime node \
      --runtime-version 18 \
      --functions-version 4 \
      --name $FUNCTION_APP_NAME \
      --storage-account $STORAGE_NAME
  fi
  
  # Set environment-specific settings
  az functionapp config appsettings set \
    --name $FUNCTION_APP_NAME \
    --resource-group $RG_NAME \
    --settings \
      "ENVIRONMENT=$env" \
      "NODE_ENV=$env"
  
  echo "$env environment created: $FUNCTION_APP_NAME"
done

echo "All environments created successfully!"
```

## Examples

### Event-Driven Function Setup
```bash
#!/bin/bash
# Create function app with Event Grid and Service Bus triggers

RG_NAME="event-functions-rg"
STORAGE_NAME="eventfuncstorage$(date +%s)"
FUNCTION_APP_NAME="event-processor"
SERVICE_BUS_NAME="eventprocessing$(date +%s)"
LOCATION="eastus"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create storage account
az storage account create \
  --name $STORAGE_NAME \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --sku Standard_LRS

# Create Service Bus namespace
az servicebus namespace create \
  --resource-group $RG_NAME \
  --name $SERVICE_BUS_NAME \
  --location $LOCATION

# Create Service Bus queue
az servicebus queue create \
  --resource-group $RG_NAME \
  --namespace-name $SERVICE_BUS_NAME \
  --name events

# Create function app
az functionapp create \
  --resource-group $RG_NAME \
  --consumption-plan-location $LOCATION \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4 \
  --name $FUNCTION_APP_NAME \
  --storage-account $STORAGE_NAME

# Get Service Bus connection string
SB_CONNECTION=$(az servicebus namespace authorization-rule keys list \
  --resource-group $RG_NAME \
  --namespace-name $SERVICE_BUS_NAME \
  --name RootManageSharedAccessKey \
  --query primaryConnectionString -o tsv)

# Configure Service Bus connection
az functionapp config appsettings set \
  --name $FUNCTION_APP_NAME \
  --resource-group $RG_NAME \
  --settings "ServiceBusConnection=$SB_CONNECTION"

echo "Event-driven function app setup completed!"
echo "Function App: $FUNCTION_APP_NAME"
echo "Service Bus: $SERVICE_BUS_NAME"
```
