## Taints

https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/

taint node (`<node-name>` from `kubectl get nodes`)

```sh
kubectl taint nodes <node-name> key=value:NoSchedule
kubectl apply -f python-deployment.yaml
kubectl describe pod -l app=python-taints
# remove comments
kubectl apply -f python-deployment.yaml
kubectl describe pod -l app=python-taints

# untaint
kubectl taint nodes <node-name> key:NoSchedule-
```

evict pods
```sh
kubectl taint nodes <node-name> key=value1:NoExecute
kubectl get pods
kubectl taint nodes <node-name> key=value1:NoExecute-

```