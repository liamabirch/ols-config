# Cluster access (template)

Copy this file to `cluster-access.md` and fill in your lab values.  
`cluster-access.md` is gitignored — do not commit real passwords.

| Resource | URL |
|----------|-----|
| OpenShift Console | `https://console-openshift-console.apps.ocp.<cluster>.<domain>` |
| RHOAI Dashboard | `https://data-science-gateway.apps.ocp.<cluster>.<domain>` |
| OpenShift API | `https://api.ocp.<cluster>.<domain>:6443` |
| Argo CD | `https://openshift-gitops-server-openshift-gitops.apps.ocp.<cluster>.<domain>` |

| Credential | Value |
|------------|-------|
| Username | `admin` |
| Password | `<from your lab handout>` |

```bash
oc login https://api.ocp.<cluster>.<domain>:6443 \
  -u admin -p '<password>' --insecure-skip-tls-verify
```
