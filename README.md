# Azure CLI Service Guides

A comprehensive, service-wise collection of **Azure CLI (`az`) commands** with step-by-step documentation, examples, and automation scripts.  
Covers **Compute, Storage, Networking, Security, Application Services, and Operations** — everything you need for day-to-day Azure resource management.

## 📁 Project Structure

```
azure-cli-service-guides/
├── README.md                           # This file - project overview
├── login.md                           # Azure authentication and login
├── resource-group.md                  # Resource group management
├── windows-vm.md                      # Windows Virtual Machine operations
├── linux-vm.md                       # Linux Virtual Machine operations
├── aks.md                            # Azure Kubernetes Service (AKS)
├── storage-account-blob.md           # Azure Blob Storage management
├── storage-account-file.md           # Azure File Storage management
├── function-app.md                   # Azure Functions management
├── logic-app.md                      # Azure Logic Apps management
├── vnet-subnet-pe-dns.md            # Networking (VNet, Subnet, Private Endpoints, DNS)
├── key-vault.md                      # Azure Key Vault management
├── api-gateway.md                    # Azure API Management
├── azure-dns.md                      # Azure DNS zones and records
├── firewall.md                       # Azure Firewall management
├── daily-activity.md                 # Daily operational commands by role
└── nfr-checking.md                   # Non-functional requirements validation
```

## 🚀 Quick Start

1. **Prerequisites**

   - Install [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
   - Have an active Azure subscription

2. **Authentication**

   ```bash
   # Login to Azure
   az login

   # Set your subscription
   az account set --subscription "your-subscription-name"

   # Verify current context
   az account show
   ```

3. **Choose Your Service**
   - Navigate to the relevant `.md` file for the Azure service you want to work with
   - Each file contains comprehensive commands and examples

## 📚 Documentation Overview

### Core Infrastructure

- **[login.md](./login.md)** - Authentication, account management, service principals
- **[resource-group.md](./resource-group.md)** - Resource organization, tagging, lifecycle management

### Compute Services

- **[windows-vm.md](./windows-vm.md)** - Windows VM creation, management, extensions, monitoring
- **[linux-vm.md](./linux-vm.md)** - Linux VM operations, Docker integration, automation
- **[aks.md](./aks.md)** - Kubernetes cluster management, node pools, scaling, monitoring

### Storage Services

- **[storage-account-blob.md](./storage-account-blob.md)** - Blob storage, containers, lifecycle policies
- **[storage-account-file.md](./storage-account-file.md)** - File shares, SMB mounting, backup

### Application Services

- **[function-app.md](./function-app.md)** - Serverless functions, deployment, monitoring
- **[logic-app.md](./logic-app.md)** - Workflow automation, connectors, B2B integration
- **[api-gateway.md](./api-gateway.md)** - API Management, policies, developer portal

### Networking & Security

- **[vnet-subnet-pe-dns.md](./vnet-subnet-pe-dns.md)** - Virtual networks, private endpoints, DNS zones
- **[azure-dns.md](./azure-dns.md)** - DNS zone management, record types, private DNS
- **[firewall.md](./firewall.md)** - Azure Firewall rules, policies, monitoring
- **[key-vault.md](./key-vault.md)** - Secret management, certificates, access policies

### Operations & Monitoring

- **[daily-activity.md](./daily-activity.md)** - Role-based daily operational commands
- **[nfr-checking.md](./nfr-checking.md)** - Non-functional requirements validation

## 🎯 Common Use Cases

### Development Environment Setup

```bash
# 1. Create resource group
az group create --name dev-environment --location eastus

# 2. Create virtual network
az network vnet create --resource-group dev-environment --name dev-vnet --address-prefix 10.0.0.0/16

# 3. Create Linux VM for development
az vm create --resource-group dev-environment --name dev-vm --image Ubuntu2204 --generate-ssh-keys
```

### Production Web Application

```bash
# 1. Create AKS cluster
az aks create --resource-group prod-rg --name prod-cluster --node-count 3 --enable-addons monitoring

# 2. Create storage account
az storage account create --name prodstorageaccount --resource-group prod-rg --sku Standard_LRS

# 3. Create function app for serverless components
az functionapp create --resource-group prod-rg --consumption-plan-location eastus --runtime node --name prod-functions
```

### Data Processing Pipeline

```bash
# 1. Create storage for data lake
az storage account create --name datalakestorage --resource-group data-rg --kind StorageV2 --enable-hierarchical-namespace

# 2. Create Logic App for orchestration
az logic workflow create --resource-group data-rg --name data-pipeline --definition @workflow.json

# 3. Create Function App for data processing
az functionapp create --resource-group data-rg --name data-processor --runtime python
```

## 🛠️ Best Practices

### Resource Naming Convention

```bash
# Format: {environment}-{application}-{resource-type}-{region}
# Examples:
prod-webapp-vm-eastus
dev-api-aks-westus2
staging-data-storage-centralus
```

### Tagging Strategy

```bash
# Consistent tagging across all resources
az resource create --tags \
  environment=production \
  application=webapp \
  owner=devteam \
  costcenter=12345 \
  project=ecommerce \
  created-date=$(date +%Y-%m-%d)
```

### Security Best Practices

```bash
# Use managed identities
az vm identity assign --name myVM --resource-group myRG

# Enable private endpoints
az network private-endpoint create --name myPE --vnet-name myVNet --subnet private

# Use Key Vault for secrets
az keyvault create --name myKeyVault --resource-group myRG
```

## 🔧 Automation Scripts

Each documentation file includes automation scripts for common scenarios:

- **Deployment Scripts** - Complete environment setup
- **Backup Scripts** - Automated backup procedures
- **Monitoring Scripts** - Health checks and alerting
- **Cleanup Scripts** - Resource cleanup and cost optimization

## 📖 How to Use This Repository

1. **Find Your Service** - Use the table of contents to locate the Azure service you need
2. **Copy Commands** - Each file contains copy-paste ready commands
3. **Customize Parameters** - Replace placeholder values with your specific requirements
4. **Run Examples** - Use the provided examples as starting points for your implementations

## 🆘 Troubleshooting

### Common Issues

```bash
# Check Azure CLI version
az --version

# Update Azure CLI
az upgrade

# Clear authentication cache
az account clear && az login

# Verify permissions
az role assignment list --assignee $(az account show --query user.name -o tsv)
```

### Debug Mode

```bash
# Enable debug logging for any command
az <command> --debug

# Example: Debug VM creation
az vm create --resource-group myRG --name myVM --image Ubuntu2204 --debug
```

## 🔗 Useful Links

- [Azure CLI Documentation](https://docs.microsoft.com/en-us/cli/azure/)
- [Azure CLI Reference](https://docs.microsoft.com/en-us/cli/azure/reference-index)
- [Azure CLI Extensions](https://docs.microsoft.com/en-us/cli/azure/azure-cli-extensions-overview)
- [Azure Resource Manager Templates](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/)

## 🤝 Contributing

To add new services or improve existing documentation:

1. Follow the existing format and structure
2. Include comprehensive examples
3. Add troubleshooting sections
4. Test all commands before submitting

## 📝 Notes

- All commands are tested with the latest Azure CLI version
- Replace placeholder values (like `myResourceGroup`, `myVM`) with your actual resource names
- Some commands may require specific Azure CLI extensions
- Always verify you're in the correct subscription before running commands

---

**💡 Tip**: Use `az account show` frequently to verify you're working in the correct subscription and context.

**⚠️ Warning**: Some operations (like VM deletion, resource group deletion) are irreversible. Always double-check your commands before execution.
