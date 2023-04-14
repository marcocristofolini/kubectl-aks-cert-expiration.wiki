## Usage

To use the kubectl-aks-cert-expiration plugin, run the following command:

```
kubectl aks-cert-expiration
```



By default, the plugin checks the expiration of the Kubernetes API server TLS certificates for all AKS clusters across all subscriptions in the Azure account. Use the `--subscription` flag to specify a specific subscription to check