# Stage 7.0: Network policy layer

Extend the [health probes overlay](../6.1-probes/README.md) with NetworkPolicies that restrict
the Todo List application to its required communication paths.

Define policies that:

- allow only the API Pods to reach MariaDB through `backend` on port 3306;
- allow only the web UI Pods (the Nuxt server calls the API) and the Envoy Gateway
  proxy Pods (namespace `envoy-gateway-system`, `/api/v1` from outside) to reach the API;
- allow only the Envoy Gateway proxy Pods to reach the web UI; and
- allow the API to reach only MariaDB and the cluster DNS.

This exercise requires a CNI implementation that enforces `NetworkPolicy`
resources: add Cilium to your running cluster with Helm, as in
[the helloworld 7.0-netpol README](../../../classroom-samples/helloworld/overlays/7.0-netpol/README.md#adding-cilium-to-your-cluster)
(Week 7, slide 44). The cluster and the database are kept; only the Pods are recreated, so check that
the todolist still works afterwards. Select Pods by the application tier
labels (`api`, `frontend`, `backend`).

Check that the browser and `/api/v1` still work through the Gateway, and that a
toolbox Pod in the `todolist` namespace can no longer reach the API or MariaDB.

**Question.** Run the 6.0 load test again after applying this stage:
`kubectl create -f overlays/6.0-hpa/test-api-load-job.yaml`. What happens, and why? (No need to make
it work: don't loosen your policies for it.) Do the 4.1 test Jobs still work?

Include all prior layers so the secured application can be deployed with:

```bash
kubectl apply -k .
```
