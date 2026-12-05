- Commands to check and apply the kustomization:

```bash
kubectl kustomize k8s/base      # dry look: prints all 7 objects as one YAML stream.
kubectl apply -k k8s/base       # expect "unchanged" on every line if the pods are already running.

kubectl delete -k k8s/base      # To delete everything in the kustomization file.
```
