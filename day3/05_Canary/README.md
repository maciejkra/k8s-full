https://github.com/ContainerSolutions/k8s-deployment-strategies


## Task

1. Use 2 different Deployments: `python app` (from D1/11) and `nginx`, in the same namespace
2. Write an HTTPRoute with weighted `backendRefs` - 70% of traffic should hit python, 30% nginx
3. Run curl on the HTTPRoute hostname `canary.127-0-0-1.nip.io` and check the split

> Wymaga Gateway API z `day2/07_gateway_api` (`training-gateway`, `Programmed=True`).
> Gotowe manifesty weighted HTTPRoute: `solution/`. Szczegóły i progresywny rollout: `task.md`. Pozostałe strategie wdrożeń: `day1/11_deployment/strategies/`.
