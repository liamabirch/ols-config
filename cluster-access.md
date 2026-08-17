# Cluster access — sandbox2077 (local only, do not commit)

| Resource | URL |
|----------|-----|
| OpenShift Console | https://console-openshift-console.apps.ocp.tppmw.sandbox2077.opentlc.com |
| RHOAI Dashboard | https://data-science-gateway.apps.ocp.tppmw.sandbox2077.opentlc.com |
| OpenShift API | https://api.ocp.tppmw.sandbox2077.opentlc.com:6443 |
| Argo CD | https://openshift-gitops-server-openshift-gitops.apps.ocp.tppmw.sandbox2077.opentlc.com |

| Credential | Value |
|------------|-------|
| Username | `admin` |
| Password | `NaRSHGP2DoaAZyvS` |

```bash
oc login https://api.ocp.tppmw.sandbox2077.opentlc.com:6443 \
  -u admin -p 'NaRSHGP2DoaAZyvS' --insecure-skip-tls-verify
```
