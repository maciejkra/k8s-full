# 07 — Gateway API (Envoy Gateway)

## Cel
Wystawić aplikację python-api (z D1/11) na zewnątrz klastra przez Gateway API.

## Co to jest
Gateway API zastępuje Ingress. Składa się z trzech obiektów:

| Obiekt | Co opisuje | Plik |
|---|---|---|
| `GatewayClass` | **czym** obsługujemy ruch (tu: Envoy Gateway) | `gatewayclass*.yaml` |
| `Gateway` | **gdzie** słuchamy (port 80, później 443) | `gateway-http.yaml` |
| `HTTPRoute` | **dokąd** kierujemy ruch (host/ścieżka → Service) | `httproute-*.yaml` |

```
curl ──▶ Gateway (Envoy, :80) ──▶ HTTPRoute (host, ścieżka) ──▶ Service ──▶ Pod
```

## 1. Instalacja (raz na klaster)
```bash
kubectl apply --server-side -f https://github.com/envoyproxy/gateway/releases/download/v1.9.0/install.yaml
kubectl wait --timeout=5m -n envoy-gateway-system deployment/envoy-gateway --for=condition=Available
```
Potem **jeden** z dwóch plików — zależnie od tego, na czym masz klaster:
```bash
kubectl apply -f gatewayclass-kind.yaml   # Kind
kubectl apply -f gatewayclass.yaml        # Docker Desktop / K3d
```
Oba tworzą tę samą `GatewayClass eg`. Wersja dla Kind dodatkowo przypina Envoya do
control-plane i otwiera na nim porty 80/443 (Kind nie ma LoadBalancera — szczegóły w komentarzu w pliku).

## 2. Gateway + test
Potrzebna jest aplikacja python-api z D1/11 (Service `python-service`, port **80**).
```bash
kubectl apply -f gateway-http.yaml -f app.yaml -f httproute-welcome.yaml
kubectl wait --for=condition=Programmed gateway/training-gateway --timeout=2m
curl -s http://localhost/ | head -4      # strona powitalna nginx
```
`httproute-welcome.yaml` nie ma `hostnames`, więc łapie każdy ruch. Route'y z konkretnym
hostem mają pierwszeństwo, więc może zostać w klastrze.

## 3. Zadanie
`task.md` — napisz własny HTTPRoute do python-api.

---

## Dla chętnych

### Routing po nazwie domeny
Dwa HTTPRoute, dwa różne hosty, ten sam Gateway:
```bash
kubectl apply -f httproute-domain.yaml
curl http://python.127-0-0-1.nip.io/api/v1/info
curl http://nginx.127-0-0-1.nip.io/
```
`<cokolwiek>.127-0-0-1.nip.io` to zawsze `127.0.0.1` — bez DNS i `/etc/hosts`.

### URLRewrite — przepisanie ścieżki
Klient woła `/old-api/v1/info`, backend zna tylko `/api/v1/info`:
```bash
kubectl apply -f httproute-uri.yaml -f httproute-rewrite.yaml
curl http://demo.127-0-0-1.nip.io/old-api/v1/info
```
Inne filtry: `RequestHeaderModifier`, `RequestRedirect` (np. HTTP→HTTPS), `RequestMirror`.

### TLS z certyfikatem self-signed
```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /tmp/tls.key -out /tmp/tls.crt \
  -subj "/CN=python.127-0-0-1.nip.io" \
  -addext "subjectAltName=DNS:python.127-0-0-1.nip.io,DNS:demo.127-0-0-1.nip.io,DNS:nginx.127-0-0-1.nip.io"
kubectl create secret tls app-tls --cert=/tmp/tls.crt --key=/tmp/tls.key
kubectl apply -f gateway-https.yaml -f httproute-domain.yaml
curl -kv https://python.127-0-0-1.nip.io/api/v1/info 2>&1 | grep -E "subject|issuer|HTTP/"
# subject == issuer  => self-signed
```
`gateway-https.yaml` dodaje listener 443, który wczytuje Secret `app-tls` i rozszyfrowuje ruch.

### Prawdziwy certyfikat (Let's Encrypt) na DOKS
Wymaga klastra z publicznym IP — osobny przepis: `extra-letsencrypt-doks.md`.

## Linki
- [Gateway API](https://gateway-api.sigs.k8s.io/)
- [Envoy Gateway](https://gateway.envoyproxy.io/)
- [HTTPRoute — filtry](https://gateway-api.sigs.k8s.io/api-types/httproute/)
- [nip.io](https://nip.io/)
- [ingress2gateway](https://github.com/kubernetes-sigs/ingress2gateway)
