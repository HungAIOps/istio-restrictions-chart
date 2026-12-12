# Istio restrictions

This Helm chart renders one Istio VirtualService per entry in
`virtualServices`. The map key becomes the resource name. Each entry accepts
an Istio VirtualService `spec` and an optional `namespace` that defaults to
the Helm release namespace. Add more entries in an override values file.

The default route serves `hyperdx.hungaiops.com` through
`myaiops-test-ac/istio-gateway` and forwards HTTP traffic to
`hyperdx-clickstack-app.myaiops-test-service.svc.cluster.local:3000`.

Install the Istio CRDs before deploying this chart. An existing Istio
`Gateway` resource must expose the hostname on an HTTP or TLS-terminating
HTTPS listener for ingress traffic to reach the route. For other environments,
override the gateway reference and the destination Service FQDN in your
Ansible Helm values.

In `kubernetes.core.helm`, use this chart directory as `chart_ref`, set
`release_namespace` to the tenant service namespace, and pass environment
overrides through `values_files`.
