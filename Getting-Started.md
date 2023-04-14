To install the kubectl-aks-cert-expiration plugin, download the appropriate binary for your platform and follow the installation instructions in the README.
### Prerequisites
- kubectl
- Azure CLI
- Go 1.16 or later
### Installation
1. Download the appropriate binary for your platform from the releases page.
2. Extract the tarball. 
3. Copy the `kubectl-aks_cert_expiration` binary to your `$PATH`. 
4. Run `kubectl plugin list` to verify that the plugin is installed.
## Usage

To use the kubectl-aks-cert-expiration plugin, run the following command:

```

kubectl aks-cert-expiration
```



By default, the plugin checks the expiration of the Kubernetes API server TLS certificates for all AKS clusters across all subscriptions in the Azure account. Use the `--subscription` flag to specify a specific subscription to check