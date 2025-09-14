# Azure Logic Apps Management

## Overview
This document covers creating, managing, and operating Azure Logic Apps using Azure CLI. Logic Apps provide a way to automate workflows and integrate apps, data, systems, and services across enterprises or organizations.

## Prerequisites
- Azure CLI installed and logged in
- Resource group created
- Appropriate permissions for Logic Apps operations

## Logic App Operations

### Create Logic App
```bash
# Create basic Logic App
az logic workflow create \
  --resource-group myResourceGroup \
  --location eastus \
  --name myLogicApp \
  --definition '{
    "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
    "contentVersion": "1.0.0.0",
    "triggers": {},
    "actions": {}
  }'

# Create Logic App with tags
az logic workflow create \
  --resource-group myResourceGroup \
  --location eastus \
  --name myLogicApp \
  --tags environment=production owner=admin \
  --definition @workflow-definition.json
```

### List Logic Apps
```bash
# List all Logic Apps in resource group
az logic workflow list --resource-group myResourceGroup --output table

# List all Logic Apps in subscription
az logic workflow list --output table

# Show specific Logic App
az logic workflow show --resource-group myResourceGroup --name myLogicApp
```

### Update Logic App
```bash
# Update Logic App definition
az logic workflow update \
  --resource-group myResourceGroup \
  --name myLogicApp \
  --definition @updated-workflow.json

# Update Logic App state
az logic workflow update \
  --resource-group myResourceGroup \
  --name myLogicApp \
  --state Disabled
```

## Workflow Definition Management

### Basic HTTP Trigger Workflow
```bash
# Create workflow definition file
cat > http-trigger-workflow.json << 'EOF'
{
  "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "triggers": {
    "manual": {
      "type": "Request",
      "kind": "Http",
      "inputs": {
        "schema": {
          "type": "object",
          "properties": {
            "name": {
              "type": "string"
            },
            "email": {
              "type": "string"
            }
          }
        }
      }
    }
  },
  "actions": {
    "Response": {
      "type": "Response",
      "kind": "Http",
      "inputs": {
        "statusCode": 200,
        "body": {
          "message": "Hello @{triggerBody()['name']}, your email @{triggerBody()['email']} has been processed."
        }
      },
      "runAfter": {}
    }
  }
}
EOF

# Create Logic App with HTTP trigger
az logic workflow create \
  --resource-group myResourceGroup \
  --location eastus \
  --name httpTriggerLogicApp \
  --definition @http-trigger-workflow.json
```

### Timer Trigger Workflow
```bash
# Create timer-based workflow
cat > timer-workflow.json << 'EOF'
{
  "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "triggers": {
    "Recurrence": {
      "type": "Recurrence",
      "recurrence": {
        "frequency": "Day",
        "interval": 1,
        "timeZone": "UTC",
        "startTime": "2023-01-01T09:00:00Z"
      }
    }
  },
  "actions": {
    "HTTP_Action": {
      "type": "Http",
      "inputs": {
        "method": "GET",
        "uri": "https://api.example.com/daily-report"
      },
      "runAfter": {}
    }
  }
}
EOF

# Create Logic App with timer trigger
az logic workflow create \
  --resource-group myResourceGroup \
  --location eastus \
  --name timerLogicApp \
  --definition @timer-workflow.json
```

## Run History and Monitoring

### View Run History
```bash
# List workflow runs
az logic workflow run list \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --output table

# Show specific run
az logic workflow run show \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --name {run-id}

# List runs with filter
az logic workflow run list \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --filter "status eq 'Failed'"
```

### Action History
```bash
# List actions for a specific run
az logic workflow run action list \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --run-name {run-id}

# Show specific action
az logic workflow run action show \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --run-name {run-id} \
  --action-name {action-name}
```

### Trigger History
```bash
# List trigger history
az logic workflow trigger history list \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --trigger-name manual

# Show specific trigger history
az logic workflow trigger history show \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --trigger-name manual \
  --history-name {history-id}
```

## Trigger Management

### Manual Trigger Operations
```bash
# Run Logic App manually
az logic workflow trigger run \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --trigger-name manual

# Get trigger callback URL
az logic workflow trigger list-callback-url \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --trigger-name manual
```

### Trigger Configuration
```bash
# Show trigger details
az logic workflow trigger show \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --trigger-name manual

# List all triggers
az logic workflow trigger list \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp
```

## Integration Account

### Create Integration Account
```bash
# Create basic integration account
az logic integration-account create \
  --resource-group myResourceGroup \
  --location eastus \
  --name myIntegrationAccount \
  --sku Standard

# Create with tags
az logic integration-account create \
  --resource-group myResourceGroup \
  --location eastus \
  --name myIntegrationAccount \
  --sku Standard \
  --tags environment=production team=integration
```

### Integration Account Artifacts

#### Maps
```bash
# Create map
az logic integration-account map create \
  --resource-group myResourceGroup \
  --integration-account-name myIntegrationAccount \
  --name myMap \
  --map-type Xslt \
  --content-type application/xml \
  --content @transform.xslt

# List maps
az logic integration-account map list \
  --resource-group myResourceGroup \
  --integration-account-name myIntegrationAccount
```

#### Schemas
```bash
# Create schema
az logic integration-account schema create \
  --resource-group myResourceGroup \
  --integration-account-name myIntegrationAccount \
  --name mySchema \
  --schema-type Xml \
  --content-type application/xml \
  --content @schema.xsd

# List schemas
az logic integration-account schema list \
  --resource-group myResourceGroup \
  --integration-account-name myIntegrationAccount
```

#### Partners
```bash
# Create partner
az logic integration-account partner create \
  --resource-group myResourceGroup \
  --integration-account-name myIntegrationAccount \
  --name myPartner \
  --partner-type B2B \
  --content '{
    "b2b": {
      "businessIdentities": [
        {
          "qualifier": "AS2Identity",
          "value": "Partner1"
        }
      ]
    }
  }'
```

## Connectors and API Connections

### List Available Connectors
```bash
# List managed connectors
az logic connector list --location eastus

# Show specific connector
az logic connector show \
  --location eastus \
  --connector-name office365
```

### Create API Connection
```bash
# Create Office 365 connection
az resource create \
  --resource-group myResourceGroup \
  --resource-type Microsoft.Web/connections \
  --name office365Connection \
  --properties '{
    "displayName": "Office 365 Connection",
    "api": {
      "id": "/subscriptions/{subscription-id}/providers/Microsoft.Web/locations/eastus/managedApis/office365"
    }
  }'

# Create SQL Server connection
az resource create \
  --resource-group myResourceGroup \
  --resource-type Microsoft.Web/connections \
  --name sqlConnection \
  --properties '{
    "displayName": "SQL Server Connection",
    "api": {
      "id": "/subscriptions/{subscription-id}/providers/Microsoft.Web/locations/eastus/managedApis/sql"
    },
    "parameterValues": {
      "server": "myserver.database.windows.net",
      "database": "mydatabase",
      "username": "myuser",
      "password": "mypassword"
    }
  }'
```

## Complex Workflow Examples

### Email Processing Workflow
```bash
# Create email processing workflow
cat > email-processing-workflow.json << 'EOF'
{
  "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "$connections": {
      "defaultValue": {},
      "type": "Object"
    }
  },
  "triggers": {
    "When_a_new_email_arrives": {
      "type": "ApiConnection",
      "inputs": {
        "host": {
          "connection": {
            "name": "@parameters('$connections')['office365']['connectionId']"
          }
        },
        "method": "get",
        "path": "/Mail/OnNewEmail",
        "queries": {
          "folderPath": "Inbox",
          "importance": "Any"
        }
      },
      "recurrence": {
        "frequency": "Minute",
        "interval": 5
      }
    }
  },
  "actions": {
    "Condition": {
      "type": "If",
      "expression": {
        "and": [
          {
            "contains": [
              "@triggerBody()?['Subject']",
              "Invoice"
            ]
          }
        ]
      },
      "actions": {
        "Create_item": {
          "type": "ApiConnection",
          "inputs": {
            "host": {
              "connection": {
                "name": "@parameters('$connections')['sharepointonline']['connectionId']"
              }
            },
            "method": "post",
            "path": "/datasets/@{encodeURIComponent(encodeURIComponent('https://mycompany.sharepoint.com/sites/finance'))}/tables/@{encodeURIComponent(encodeURIComponent('Invoices'))}/items",
            "body": {
              "Title": "@triggerBody()?['Subject']",
              "Sender": "@triggerBody()?['From']",
              "ReceivedDate": "@triggerBody()?['DateTimeReceived']"
            }
          }
        }
      }
    }
  }
}
EOF

# Create the workflow
az logic workflow create \
  --resource-group myResourceGroup \
  --location eastus \
  --name emailProcessingApp \
  --definition @email-processing-workflow.json
```

### Data Processing Pipeline
```bash
# Create data processing workflow
cat > data-pipeline-workflow.json << 'EOF'
{
  "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "triggers": {
    "Recurrence": {
      "type": "Recurrence",
      "recurrence": {
        "frequency": "Hour",
        "interval": 1
      }
    }
  },
  "actions": {
    "Get_blob_content": {
      "type": "ApiConnection",
      "inputs": {
        "host": {
          "connection": {
            "name": "@parameters('$connections')['azureblob']['connectionId']"
          }
        },
        "method": "get",
        "path": "/datasets/default/files/@{encodeURIComponent(encodeURIComponent('data/input.csv'))}/content"
      }
    },
    "Parse_CSV": {
      "type": "ParseJson",
      "inputs": {
        "content": "@body('Get_blob_content')",
        "schema": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "id": {"type": "string"},
              "name": {"type": "string"},
              "value": {"type": "number"}
            }
          }
        }
      },
      "runAfter": {
        "Get_blob_content": ["Succeeded"]
      }
    },
    "For_each_record": {
      "type": "Foreach",
      "foreach": "@body('Parse_CSV')",
      "actions": {
        "Insert_into_SQL": {
          "type": "ApiConnection",
          "inputs": {
            "host": {
              "connection": {
                "name": "@parameters('$connections')['sql']['connectionId']"
              }
            },
            "method": "post",
            "path": "/datasets/default/tables/@{encodeURIComponent(encodeURIComponent('[dbo].[ProcessedData]'))}/items",
            "body": {
              "ID": "@items('For_each_record')['id']",
              "Name": "@items('For_each_record')['name']",
              "Value": "@items('For_each_record')['value']",
              "ProcessedDate": "@utcnow()"
            }
          }
        }
      },
      "runAfter": {
        "Parse_CSV": ["Succeeded"]
      }
    }
  }
}
EOF

# Create the data pipeline
az logic workflow create \
  --resource-group myResourceGroup \
  --location eastus \
  --name dataPipelineApp \
  --definition @data-pipeline-workflow.json
```

## Security and Access Control

### Managed Identity
```bash
# Enable system-assigned managed identity
az logic workflow identity assign \
  --resource-group myResourceGroup \
  --name myLogicApp

# Create user-assigned managed identity
az identity create \
  --name myLogicAppIdentity \
  --resource-group myResourceGroup

# Assign user-assigned identity
az logic workflow identity assign \
  --resource-group myResourceGroup \
  --name myLogicApp \
  --user-assigned /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.ManagedIdentity/userAssignedIdentities/myLogicAppIdentity
```

### Access Policies
```bash
# Create access policy for Logic App
az logic workflow access-policy create \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --access-policy-name myAccessPolicy \
  --principal-id {user-or-service-principal-id} \
  --principal-type User \
  --rights Read,Write
```

## Monitoring and Diagnostics

### Enable Diagnostics
```bash
# Create Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group myResourceGroup \
  --workspace-name logicAppWorkspace

# Enable diagnostic settings
az monitor diagnostic-settings create \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Logic/workflows/myLogicApp \
  --name myLogicAppDiagnostics \
  --workspace /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.OperationalInsights/workspaces/logicAppWorkspace \
  --logs '[{"category":"WorkflowRuntime","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'
```

### Performance Monitoring
```bash
# Get workflow metrics
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Logic/workflows/myLogicApp \
  --metric RunsStarted \
  --start-time 2023-01-01T00:00:00Z \
  --end-time 2023-01-02T00:00:00Z

# Monitor failed runs
az monitor metrics list \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Logic/workflows/myLogicApp \
  --metric RunsFailed
```

## Backup and Version Control

### Export Workflow Definition
```bash
# Export workflow definition
az logic workflow show \
  --resource-group myResourceGroup \
  --name myLogicApp \
  --query definition > workflow-backup.json

# Export with parameters
az logic workflow show \
  --resource-group myResourceGroup \
  --name myLogicApp \
  --query '{definition:definition,parameters:parameters}' > complete-workflow-backup.json
```

### Version Management
```bash
# Create new version of workflow
az logic workflow update \
  --resource-group myResourceGroup \
  --name myLogicApp \
  --definition @workflow-v2.json

# List workflow versions (through run history)
az logic workflow run list \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --query "[].{Name:name,Status:status,StartTime:startTime,Version:workflow.version}"
```

## Troubleshooting

### Common Issues
```bash
# Check workflow status
az logic workflow show \
  --resource-group myResourceGroup \
  --name myLogicApp \
  --query state

# Validate workflow definition
az logic workflow validate \
  --resource-group myResourceGroup \
  --location eastus \
  --definition @workflow-definition.json

# Check failed runs
az logic workflow run list \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --filter "status eq 'Failed'" \
  --top 10
```

### Debug Workflow Runs
```bash
# Get detailed run information
az logic workflow run show \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --name {run-id} \
  --query '{status:status,error:error,outputs:outputs}'

# Check action outputs
az logic workflow run action show \
  --resource-group myResourceGroup \
  --workflow-name myLogicApp \
  --run-name {run-id} \
  --action-name {action-name} \
  --query '{status:status,outputs:outputs,error:error}'
```

## Automation Scripts

### Logic App Deployment Script
```bash
#!/bin/bash
# Deploy Logic App with connections

RG_NAME="logic-apps-rg"
LOCATION="eastus"
LOGIC_APP_NAME="automated-workflow"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create API connections
az resource create \
  --resource-group $RG_NAME \
  --resource-type Microsoft.Web/connections \
  --name office365Connection \
  --properties '{
    "displayName": "Office 365 Connection",
    "api": {
      "id": "/subscriptions/'$(az account show --query id -o tsv)'/providers/Microsoft.Web/locations/'$LOCATION'/managedApis/office365"
    }
  }'

# Create Logic App
az logic workflow create \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --name $LOGIC_APP_NAME \
  --definition @workflow-definition.json

# Enable diagnostics
az monitor diagnostic-settings create \
  --resource /subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG_NAME/providers/Microsoft.Logic/workflows/$LOGIC_APP_NAME \
  --name diagnostics \
  --workspace /subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG_NAME/providers/Microsoft.OperationalInsights/workspaces/logicAppWorkspace \
  --logs '[{"category":"WorkflowRuntime","enabled":true}]'

echo "Logic App '$LOGIC_APP_NAME' deployed successfully!"
```

### Bulk Logic App Management
```bash
#!/bin/bash
# Manage multiple Logic Apps

RG_NAME="logic-apps-rg"
ACTION=${1:-"list"} # list, start, stop, delete

case $ACTION in
  "list")
    echo "Listing all Logic Apps in $RG_NAME:"
    az logic workflow list --resource-group $RG_NAME --output table
    ;;
  "start")
    echo "Starting all Logic Apps in $RG_NAME:"
    az logic workflow list --resource-group $RG_NAME --query "[].name" -o tsv | \
    while read workflow; do
      echo "Starting $workflow..."
      az logic workflow update --resource-group $RG_NAME --name $workflow --state Enabled
    done
    ;;
  "stop")
    echo "Stopping all Logic Apps in $RG_NAME:"
    az logic workflow list --resource-group $RG_NAME --query "[].name" -o tsv | \
    while read workflow; do
      echo "Stopping $workflow..."
      az logic workflow update --resource-group $RG_NAME --name $workflow --state Disabled
    done
    ;;
  "status")
    echo "Status of all Logic Apps in $RG_NAME:"
    az logic workflow list --resource-group $RG_NAME --query "[].{Name:name,State:state,Location:location}" --output table
    ;;
  *)
    echo "Usage: $0 [list|start|stop|status]"
    ;;
esac
```

## Examples

### Complete B2B Integration Setup
```bash
#!/bin/bash
# Complete B2B integration setup with Logic Apps

RG_NAME="b2b-integration-rg"
LOCATION="eastus"
INTEGRATION_ACCOUNT="b2bIntegrationAccount"
LOGIC_APP_NAME="b2bProcessor"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create integration account
az logic integration-account create \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --name $INTEGRATION_ACCOUNT \
  --sku Standard

# Create trading partner
az logic integration-account partner create \
  --resource-group $RG_NAME \
  --integration-account-name $INTEGRATION_ACCOUNT \
  --name TradingPartner1 \
  --partner-type B2B \
  --content '{
    "b2b": {
      "businessIdentities": [
        {
          "qualifier": "AS2Identity",
          "value": "Partner1"
        }
      ]
    }
  }'

# Create Logic App for B2B processing
cat > b2b-workflow.json << 'EOF'
{
  "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "triggers": {
    "manual": {
      "type": "Request",
      "kind": "Http"
    }
  },
  "actions": {
    "Transform_XML": {
      "type": "Xslt",
      "inputs": {
        "content": "@triggerBody()",
        "map": {
          "source": "LogicApp"
        }
      }
    },
    "Send_AS2_Message": {
      "type": "AS2Encode",
      "inputs": {
        "message": {
          "body": "@body('Transform_XML')"
        }
      },
      "runAfter": {
        "Transform_XML": ["Succeeded"]
      }
    }
  }
}
EOF

az logic workflow create \
  --resource-group $RG_NAME \
  --location $LOCATION \
  --name $LOGIC_APP_NAME \
  --definition @b2b-workflow.json \
  --integration-account /subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG_NAME/providers/Microsoft.Logic/integrationAccounts/$INTEGRATION_ACCOUNT

echo "B2B integration setup completed!"
echo "Integration Account: $INTEGRATION_ACCOUNT"
echo "Logic App: $LOGIC_APP_NAME"

# Cleanup
rm b2b-workflow.json
```
