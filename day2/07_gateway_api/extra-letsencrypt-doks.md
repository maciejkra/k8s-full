# Dla chętnych — Gateway API na DOKS + TLS z Let's Encrypt (cert-manager)

To rozszerzenie do `README.md`, na **innym klastrze** niż w ćwiczeniach: managed
DigitalOcean Kubernetes (DOKS) z wbudowanym Cilium. Na Kind / Docker Desktop
Let's Encrypt nie zadziała — HTTP-01 wymaga publicznego IP.

## Managed (DOKS / EKS / GKE) — nie instaluj Envoy Gateway
Na klastrze zarządzanym z własnym Gateway API **kontrolera nie instalujesz w ogóle**. Sprawdź, co już jest:
```bash
kubectl get gatewayclass
```
Na **DigitalOcean (DOKS)** zobaczysz `cilium  io.cilium/gateway-controller  Accepted=True` — wbudowany Cilium z włączonym Gateway API. Wystarczy `Gateway` z `gatewayClassName: cilium`, a DO sam nada mu publiczny `EXTERNAL-IP` (Service `cilium-gateway-<nazwa>`).

Instalacja Envoy Gateway na DOKS **padnie**: DO pinuje własne CRD-y Gateway API (bundle `v1.2.1`, field manager `c3`), a `install.yaml` v1.9.0 przynosi `v1.6.1` — Server-Side Apply kończy się `Apply failed ... conflicts with "c3"`. `--skip-crds` (Helm) tego nie ratuje, bo Envoy Gateway trzyma CRD-y w `templates/`, nie w `crds/`.

## TLS przez cert-manager + Let's Encrypt

HTTP-01 wymaga, by Let's Encrypt dotarł do Twojego IP z internetu — z `127.0.0.1` nie zadziała. Poniższy przepis jest przetestowany na **DOKS** (wbudowany Cilium, bez Envoy Gateway — patrz sekcja wyżej).

**1) Gateway na `cilium` — DO nada publiczny EXTERNAL-IP**
```bash
kubectl apply -f ../../day1/11_deployment/solution/   # python-api + redis
kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: training-gateway, namespace: default }
spec:
  gatewayClassName: cilium
  listeners:
    - { name: http, protocol: HTTP, port: 80, allowedRoutes: { namespaces: { from: All } } }
EOF
kubectl wait --for=condition=Programmed gateway/training-gateway --timeout=5m
IP=$(kubectl get gateway training-gateway -o jsonpath='{.status.addresses[0].value}')
echo $IP
```

**2) cert-manager (też bez Helma) + solver Gateway**
```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.1/cert-manager.yaml
kubectl wait --timeout=5m -n cert-manager \
  deployment/cert-manager deployment/cert-manager-webhook --for=condition=Available

kubectl -n cert-manager patch deploy cert-manager --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--enable-gateway-api"}]'
kubectl -n cert-manager rollout status deploy/cert-manager
```
Bez flagi `--enable-gateway-api` `gateway-shim` jest wyłączony i Challenge wisi w `pending` z `gateway api is not enabled`.

**3) HTTPRoute + pre-flight HTTP-01**

W `httproute.yaml` podmień `<GATEWAY-IP>` na IP z kroku 1 (`hostnames`), potem:
```bash
kubectl apply -f httproute.yaml
curl -s -o /dev/null -w "%{http_code}\n" http://python.$IP.nip.io/.well-known/acme-challenge/probe
# 404 z backendu = ścieżka drożna. refused/timeout => NIE wystawiaj certu (rate limit LE!)
```

**4) Certificate (issuer `letsencrypt-prod`)**

W `certificate.yaml` podmień `<GATEWAY-IP>` na to samo IP (`dnsNames` musi się zgadzać
z `hostnames` w `httproute.yaml`), potem:
```bash
kubectl apply -f cluster-issuer-letsencrypt.yaml
kubectl apply -f certificate.yaml
kubectl wait --for=condition=Ready certificate/app-tls --timeout=5m   # ~40 s
```

**5) Listener HTTPS — Cilium terminuje TLS Secretem `app-tls`**
```bash
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: training-gateway, namespace: default }
spec:
  gatewayClassName: cilium
  listeners:
    - { name: http, protocol: HTTP, port: 80, allowedRoutes: { namespaces: { from: All } } }
    - name: https
      protocol: HTTPS
      port: 443
      hostname: python.$IP.nip.io
      tls: { mode: Terminate, certificateRefs: [ { kind: Secret, name: app-tls } ] }
      allowedRoutes: { namespaces: { from: All } }
EOF

curl -sv https://python.$IP.nip.io/api/v1/info 2>&1 | grep -iE 'issuer:|subject:'
# issuer: C=US; O=Let's Encrypt  ->  zaufany łańcuch, curl BEZ -k
```

> `cluster-issuer-letsencrypt.yaml` definiuje oba issuery. Powyższy przepis idzie od razu na
> `letsencrypt-prod` (zielona kłódka bez `-k`) — ceną jest limit **5 nieudanych walidacji na
> godzinę na hostname**, stąd pre-flight `curl` w kroku 3. Jeśli iterujesz nad konfiguracją,
> przełącz `issuerRef` w `certificate.yaml` na `letsencrypt-staging`
> (cert niezaufany, `curl -k`, ale limity dużo wyższe).
