## Priority Class
```sh
kubectl apply -f priorityclass.yaml
kubectl apply -f nginx-deploy.yaml
```

Fill the cluster: scale `nginx` (1 CPU per Pod) until some Pods are `Pending`.
How many replicas you need depends on CPU of your nodes (`kubectl describe nodes | grep -A6 Allocated`).
```sh
kubectl scale deployment nginx --replicas=<N>
kubectl get pods -l app=nginx
```

Now deploy `nginx-prio` (5 CPU) - there is no room for it, so it should be `Pending` too:
```sh
kubectl apply -f nginx-deploy-prio.yaml
kubectl get pods -l app=nginx-prio
```

Uncomment `priorityClassName` in `nginx-deploy-prio.yaml` and apply it again:
```sh
kubectl apply -f nginx-deploy-prio.yaml
kubectl get pods -o wide
kubectl get events --field-selector reason=Preempted
```

Check what happened - the scheduler evicted (preempted) `nginx` Pods with lower priority to make room for `nginx-prio`.
