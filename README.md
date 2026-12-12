# Istio restrictions

This Helm chart renders Istio VirtualService and Gateway resources from the
`virtualServices` and `gateways` values. Each map key becomes the resource
name. Entries accept a `spec` and an optional `namespace` that defaults to the
Helm release namespace. No resources are created by default.

For example, use an override values file to configure an ingress gateway and
route:

```yaml
gateways:
  app-gateway:
    spec:
      selector:
        istio: ingressgateway
      servers:
        - port:
            number: 80
            name: http
            protocol: HTTP
          hosts:
            - app.example.com
virtualServices:
  app:
    spec:
      hosts:
        - app.example.com
      gateways:
        - app-gateway
      http:
        - route:
            - destination:
                host: app.default.svc.cluster.local
                port:
                  number: 80
```

Install the Istio CRDs before deploying this chart. Set the gateway selector,
hostnames, and destination Service to match your environment. A Gateway can
also be referenced from a VirtualService in another namespace using
`namespace/name`.

In `kubernetes.core.helm`, use this chart directory as `chart_ref`, set
`release_namespace` to the tenant service namespace, and pass environment
overrides through `values_files`.
