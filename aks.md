# Azure Kubernetes Service (AKS) Management

## Overview
This document covers creating, managing, and operating Azure Kubernetes Service (AKS) clusters using Azure CLI.

## Prerequisites
- Azure CLI installed and logged in
- kubectl installed
- Resource group created
- Appropriate permissions for AKS operations

## Basic AKS Operations

### Create AKS Cluster
```bash
# Create basic AKS cluster
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 3 \
  --enable-addons monitoring \
  --generate-ssh-keys

# Create with specific Kubernetes version
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --kubernetes-version 1.28.0 \
  --node-count 3 \
  --node-vm-size Standard_D2s_v3 \
  --generate-ssh-keys
```

### Advanced AKS Creation
```bash
# Create AKS with advanced configuration
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --kubernetes-version 1.28.0 \
  --node-count 3 \
  --min-count 1 \
  --max-count 10 \
  --enable-cluster-autoscaler \
  --node-vm-size Standard_D4s_v3 \
  --node-osdisk-size 100 \
  --network-plugin azure \
  --service-cidr 10.0.0.0/16 \
  --dns-service-ip 10.0.0.10 \
  --docker-bridge-address 172.17.0.1/16 \
  --vnet-subnet-id /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myVNet/subnets/mySubnet \
  --enable-addons monitoring,azure-policy \
  --generate-ssh-keys \
  --tags environment=production team=devops
```

### List Available Versions
```bash
# List available Kubernetes versions
az aks get-versions --location eastus --output table

# Get upgrades available for cluster
az aks get-upgrades --resource-group myResourceGroup --name myAKSCluster --output table
```

## Cluster Management

### Get Credentials
```bash
# Get cluster credentials
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster

# Get credentials and merge with existing kubeconfig
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster --overwrite-existing

# Get admin credentials
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster --admin
```

### Cluster Information
```bash
# Show cluster details
az aks show --resource-group myResourceGroup --name myAKSCluster

# List clusters
az aks list --output table

# Get cluster status
az aks show --resource-group myResourceGroup --name myAKSCluster --query provisioningState
```

### Start/Stop Cluster
```bash
# Stop cluster (saves costs)
az aks stop --resource-group myResourceGroup --name myAKSCluster

# Start cluster
az aks start --resource-group myResourceGroup --name myAKSCluster

# Check power state
az aks show --resource-group myResourceGroup --name myAKSCluster --query powerState
```

## Node Pool Management

### Default Node Pool Operations
```bash
# Scale default node pool
az aks scale --resource-group myResourceGroup --name myAKSCluster --node-count 5

# Update default node pool
az aks nodepool update \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name nodepool1 \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 10
```

### Additional Node Pools
```bash
# Add new node pool
az aks nodepool add \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name mynodepool \
  --node-count 3 \
  --node-vm-size Standard_D4s_v3 \
  --node-osdisk-size 100 \
  --max-pods 30 \
  --zones 1 2 3

# Add Windows node pool
az aks nodepool add \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name winnodepool \
  --node-count 2 \
  --os-type Windows \
  --node-vm-size Standard_D4s_v3

# Add spot instance node pool
az aks nodepool add \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name spotnodepool \
  --priority Spot \
  --eviction-policy Delete \
  --spot-max-price -1 \
  --enable-cluster-autoscaler \
  --min-count 0 \
  --max-count 10 \
  --node-vm-size Standard_D4s_v3
```

### Node Pool Management
```bash
# List node pools
az aks nodepool list --resource-group myResourceGroup --cluster-name myAKSCluster --output table

# Scale specific node pool
az aks nodepool scale \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name mynodepool \
  --node-count 5

# Delete node pool
az aks nodepool delete \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name mynodepool
```

## Cluster Upgrades

### Upgrade Cluster
```bash
# Upgrade control plane only
az aks upgrade \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --kubernetes-version 1.28.0 \
  --control-plane-only

# Upgrade entire cluster
az aks upgrade \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --kubernetes-version 1.28.0

# Upgrade specific node pool
az aks nodepool upgrade \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name nodepool1 \
  --kubernetes-version 1.28.0
```

## Networking

### Network Configuration
```bash
# Create AKS with Azure CNI
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --network-plugin azure \
  --vnet-subnet-id /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myVNet/subnets/myAKSSubnet \
  --service-cidr 10.0.0.0/16 \
  --dns-service-ip 10.0.0.10 \
  --docker-bridge-address 172.17.0.1/16

# Create AKS with Kubenet
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --network-plugin kubenet \
  --pod-cidr 10.244.0.0/16 \
  --service-cidr 10.0.0.0/16 \
  --dns-service-ip 10.0.0.10
```

### Load Balancer Configuration
```bash
# Create AKS with Standard Load Balancer
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --load-balancer-sku standard \
  --enable-managed-identity

# Update load balancer configuration
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --load-balancer-managed-outbound-ip-count 2
```

## Security and Identity

### Managed Identity
```bash
# Create AKS with system-assigned managed identity
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-managed-identity

# Create AKS with user-assigned managed identity
az identity create --resource-group myResourceGroup --name myAKSIdentity

az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --assign-identity /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.ManagedIdentity/userAssignedIdentities/myAKSIdentity
```

### Azure AD Integration
```bash
# Create AKS with Azure AD integration
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-aad \
  --aad-admin-group-object-ids {group-id} \
  --enable-azure-rbac

# Update existing cluster for Azure AD
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-aad \
  --aad-admin-group-object-ids {group-id}
```

### RBAC Configuration
```bash
# Enable Kubernetes RBAC
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-rbac

# Create role assignment
az role assignment create \
  --assignee {user-or-group-id} \
  --role "Azure Kubernetes Service Cluster User Role" \
  --scope /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.ContainerService/managedClusters/myAKSCluster
```

## Add-ons and Extensions

### Enable Add-ons
```bash
# Enable monitoring add-on
az aks enable-addons \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --addons monitoring

# Enable Azure Policy add-on
az aks enable-addons \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --addons azure-policy

# Enable ingress controller
az aks enable-addons \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --addons http_application_routing

# Enable Azure Key Vault provider
az aks enable-addons \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --addons azure-keyvault-secrets-provider
```

### Disable Add-ons
```bash
# Disable add-on
az aks disable-addons \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --addons http_application_routing
```

## Container Registry Integration

### Attach ACR
```bash
# Create Azure Container Registry
az acr create \
  --resource-group myResourceGroup \
  --name myACR \
  --sku Basic

# Attach ACR to AKS
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --attach-acr myACR

# Detach ACR from AKS
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --detach-acr myACR
```

## Monitoring and Logging

### Container Insights
```bash
# Enable Container Insights
az aks enable-addons \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --addons monitoring \
  --workspace-resource-id /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.OperationalInsights/workspaces/myLogAnalyticsWorkspace
```

### Diagnostic Settings
```bash
# Enable diagnostic logs
az monitor diagnostic-settings create \
  --resource /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.ContainerService/managedClusters/myAKSCluster \
  --name myDiagnosticSetting \
  --workspace /subscriptions/{subscription-id}/resourceGroups/myResourceGroup/providers/Microsoft.OperationalInsights/workspaces/myLogAnalyticsWorkspace \
  --logs '[{"category":"kube-apiserver","enabled":true},{"category":"kube-controller-manager","enabled":true},{"category":"kube-scheduler","enabled":true},{"category":"kube-audit","enabled":true},{"category":"cluster-autoscaler","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'
```

## Application Deployment

### Deploy Sample Application
```bash
# Get credentials first
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster

# Deploy nginx
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Deploy from YAML
cat > azure-vote.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: azure-vote-back
spec:
  replicas: 1
  selector:
    matchLabels:
      app: azure-vote-back
  template:
    metadata:
      labels:
        app: azure-vote-back
    spec:
      containers:
      - name: azure-vote-back
        image: mcr.microsoft.com/oss/bitnami/redis:6.0.8
        env:
        - name: ALLOW_EMPTY_PASSWORD
          value: "yes"
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 250m
            memory: 256Mi
        ports:
        - containerPort: 6379
          name: redis
---
apiVersion: v1
kind: Service
metadata:
  name: azure-vote-back
spec:
  ports:
  - port: 6379
  selector:
    app: azure-vote-back
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: azure-vote-front
spec:
  replicas: 1
  selector:
    matchLabels:
      app: azure-vote-front
  template:
    metadata:
      labels:
        app: azure-vote-front
    spec:
      containers:
      - name: azure-vote-front
        image: mcr.microsoft.com/azuredocs/azure-vote-front:v1
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 250m
            memory: 256Mi
        ports:
        - containerPort: 80
        env:
        - name: REDIS
          value: "azure-vote-back"
---
apiVersion: v1
kind: Service
metadata:
  name: azure-vote-front
spec:
  type: LoadBalancer
  ports:
  - port: 80
  selector:
    app: azure-vote-front
EOF

kubectl apply -f azure-vote.yaml
```

## Helm Integration

### Install Helm Charts
```bash
# Add Helm repository
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install NGINX Ingress Controller
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --create-namespace \
  --namespace ingress-basic \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz

# Install cert-manager
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

## Backup and Disaster Recovery

### Velero Backup
```bash
# Install Velero for backup
# First create storage account and container
az storage account create \
  --name myaksbackupstorage \
  --resource-group myResourceGroup \
  --sku Standard_LRS

# Install Velero
velero install \
  --provider azure \
  --plugins velero/velero-plugin-for-microsoft-azure:v1.5.0 \
  --bucket velero \
  --secret-file ./credentials-velero \
  --backup-location-config resourceGroup=myResourceGroup,storageAccount=myaksbackupstorage \
  --snapshot-location-config apiTimeout=5m,resourceGroup=myResourceGroup
```

## Troubleshooting

### Cluster Diagnostics
```bash
# Check cluster health
kubectl get nodes
kubectl get pods --all-namespaces

# Get cluster events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check system pods
kubectl get pods -n kube-system

# Describe problematic resources
kubectl describe node <node-name>
kubectl describe pod <pod-name> -n <namespace>
```

### Node Troubleshooting
```bash
# SSH to node (if enabled)
kubectl debug node/<node-name> -it --image=mcr.microsoft.com/dotnet/runtime-deps:6.0

# Check node logs
az aks nodepool get-upgrades \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --nodepool-name nodepool1

# Cordon and drain node
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

### Performance Monitoring
```bash
# Install metrics server (if not present)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Check resource usage
kubectl top nodes
kubectl top pods --all-namespaces

# Check cluster autoscaler logs
kubectl logs -n kube-system deployment/cluster-autoscaler
```

## Cost Optimization

### Cluster Autoscaler
```bash
# Enable cluster autoscaler on existing cluster
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 10

# Update autoscaler settings
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --cluster-autoscaler-profile scale-down-delay-after-add=10m \
  --cluster-autoscaler-profile scale-down-unneeded-time=10m
```

### Spot Node Pools
```bash
# Create spot node pool for cost savings
az aks nodepool add \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name spotnodes \
  --priority Spot \
  --eviction-policy Delete \
  --spot-max-price -1 \
  --enable-cluster-autoscaler \
  --min-count 0 \
  --max-count 10 \
  --node-vm-size Standard_D4s_v3 \
  --node-taints kubernetes.azure.com/scalesetpriority=spot:NoSchedule
```

## Examples

### Complete AKS Setup Script
```bash
#!/bin/bash
# Complete AKS cluster setup with monitoring and ingress

RG_NAME="aks-production-rg"
CLUSTER_NAME="production-aks"
ACR_NAME="productionacr$(date +%s)"
LOCATION="eastus"

# Create resource group
az group create --name $RG_NAME --location $LOCATION

# Create ACR
az acr create \
  --resource-group $RG_NAME \
  --name $ACR_NAME \
  --sku Standard

# Create Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group $RG_NAME \
  --workspace-name aks-monitoring

WORKSPACE_ID=$(az monitor log-analytics workspace show \
  --resource-group $RG_NAME \
  --workspace-name aks-monitoring \
  --query id -o tsv)

# Create AKS cluster
az aks create \
  --resource-group $RG_NAME \
  --name $CLUSTER_NAME \
  --kubernetes-version 1.28.0 \
  --node-count 3 \
  --min-count 1 \
  --max-count 10 \
  --enable-cluster-autoscaler \
  --node-vm-size Standard_D4s_v3 \
  --network-plugin azure \
  --enable-managed-identity \
  --enable-addons monitoring \
  --workspace-resource-id $WORKSPACE_ID \
  --attach-acr $ACR_NAME \
  --generate-ssh-keys \
  --tags environment=production

# Get credentials
az aks get-credentials --resource-group $RG_NAME --name $CLUSTER_NAME

# Install NGINX Ingress Controller
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --create-namespace \
  --namespace ingress-basic

echo "AKS cluster '$CLUSTER_NAME' created successfully!"
echo "ACR: $ACR_NAME"
echo "Use 'kubectl get nodes' to verify cluster status"
```

### Multi-Environment Setup
```bash
#!/bin/bash
# Create multiple AKS clusters for different environments

ENVIRONMENTS=("dev" "staging" "prod")
BASE_RG="aks-environments"
LOCATION="eastus"

for env in "${ENVIRONMENTS[@]}"; do
  RG_NAME="${BASE_RG}-${env}-rg"
  CLUSTER_NAME="${env}-aks-cluster"
  
  echo "Creating $env environment..."
  
  # Create resource group
  az group create --name $RG_NAME --location $LOCATION
  
  # Determine cluster size based on environment
  if [ "$env" = "prod" ]; then
    NODE_COUNT=5
    MIN_COUNT=3
    MAX_COUNT=20
    VM_SIZE="Standard_D4s_v3"
  elif [ "$env" = "staging" ]; then
    NODE_COUNT=3
    MIN_COUNT=1
    MAX_COUNT=10
    VM_SIZE="Standard_D2s_v3"
  else
    NODE_COUNT=2
    MIN_COUNT=1
    MAX_COUNT=5
    VM_SIZE="Standard_B2s"
  fi
  
  # Create AKS cluster
  az aks create \
    --resource-group $RG_NAME \
    --name $CLUSTER_NAME \
    --node-count $NODE_COUNT \
    --min-count $MIN_COUNT \
    --max-count $MAX_COUNT \
    --enable-cluster-autoscaler \
    --node-vm-size $VM_SIZE \
    --enable-managed-identity \
    --enable-addons monitoring \
    --generate-ssh-keys \
    --tags environment=$env
    
  echo "$env environment created successfully!"
done

echo "All environments created. Use 'az aks list --output table' to view clusters."
```
