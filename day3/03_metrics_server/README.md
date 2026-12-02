# Metrics server
https://github.com/kubernetes-sigs/metrics-server

```sh
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Na Kind / Docker Desktop kubelet ma certyfikat self-signed, więc metrics-server nie wstanie
(`x509: cannot validate certificate`). Dodaj mu flagę `--kubelet-insecure-tls`:

```sh
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deployment/metrics-server
kubectl top nodes
```
