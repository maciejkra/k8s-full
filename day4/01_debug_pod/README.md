# 01 — Debug Pod (ephemeral containers, kubectl debug)

## Cel
Zdebugować aplikację w obrazie distroless/scratch (bez shella) używając `kubectl debug` — ephemeral container oraz `--copy-to`.

## Prereqs
- Klaster K8s ≥1.25 (K3s / Kind / K3d)

## Debug Pod

```sh
kubectl apply -f scratch-deployment.yaml
```

Now let's try to debug the app - lets tcpdump all incoming traffic on port 8080
To do that lets enter the app and install tcpdump
```sh
kubectl exec -it <podname> -- sh
```
:(

We have 2 options:

```sh
kubectl debug -it <podname> --image=nicolaka/netshoot -- tcpdump -n port 8080
```
or this to make a copy of a pod for debugging
```sh
kubectl debug -it <podname> --image=ubuntu --share-processes --copy-to=myapp-debug
```

## Linki
- [Debug Running Pod](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container)
- [nicolaka/netshoot](https://github.com/nicolaka/netshoot)
