# Zadanie

1. Napisz `service.yaml` dla Pod-a python (z `day1/05_pod`) typu `NodePort`.
2. Otwórz w przeglądarce `<IP-node>:<NodePort>` i sprawdź, że aplikacja odpowiada.
3. Sprawdź dostęp od wewnątrz klastra przez DNS (krótka i pełna nazwa) — np. z Pod-a nginx `myapp-pod`.
4. Obejrzyj `/etc/resolv.conf` w Pod-zie — co zawiera linia `search`?

```sh
kubectl apply -f <twoj-plik>.yaml
kubectl exec -ti myapp-pod -- curl <nazwa-service>:<port>/healthz
kubectl exec -ti myapp-pod -- curl <nazwa-service>.default.svc.cluster.local:<port>/healthz
kubectl exec -ti myapp-pod -- cat /etc/resolv.conf
```
