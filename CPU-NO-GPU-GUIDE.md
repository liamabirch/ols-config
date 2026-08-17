# Granite 8B on RHOAI without GPUs (CPU) + OpenShift Lightspeed

End-to-end guide for deploying **IBM Granite 3.0 8B Instruct** on Red Hat OpenShift AI using the **vLLM CPU (x86)** runtime, then connecting it to **OpenShift Lightspeed** with **token authentication** (HTTPS Path B).

**Tested on:** OpenShift 4.21.10, 3 control + 3 worker nodes (~16 CPU / ~64 GiB RAM each), RHOAI with vLLM CPU (x86), no GPUs

**Time:** ~2–3 hours (model download dominates; CPU model load ~5–15 min)

**Related:** For GPU sandboxes, use [`README.md`](README.md) instead.

---

## What you are building

```
OpenShift Console
  └── Lightspeed chat
        ↓
openshift-lightspeed
  ├── OLSConfig cluster
  ├── Secret rhoai-api-keys (JWT)
  └── ConfigMap trusted-certs (service CA)
        ↓  HTTPS :8443 + Bearer token
ols-backend
  ├── InferenceService: granite-8b  (token auth ON)
  │     ├── kserve-container (vLLM CPU)
  │     └── kube-rbac-proxy
  ├── ServingRuntime: granite-8b  (+ VLLM_CPU_KVCACHE_SPACE=4)
  ├── Hardware profile: granite-hardware
  └── PVC: ols-model-storage / granite-model (~16 GB)
```

---

## Critical lessons from this setup

| Lesson | Why it matters |
|--------|----------------|
| **Do not use the NVIDIA vLLM runtime** | There is no GPU — use **vLLM CPU (x86)** |
| **Memory must fit node free *requests*** | Workers look empty in `oc adm top` but are full of reserved requests |
| **Token auth adds `kube-rbac-proxy` (+100m CPU)** | Use **3 CPU / 32 Gi** with auth; **4 CPU / 32 Gi** often fails to schedule |
| **Always set `VLLM_CPU_KVCACHE_SPACE=4`** | Without it, vLLM tries ~31 GiB KV cache and OOMs at 32 Gi |
| **Redeploy recreates ServingRuntime** | Re-add the KV env var after every delete/redeploy |
| **Stop the workbench before deploy** | RWO PVC — only one pod can mount it |
| **Path B URL is `https://…:8443/v1`** | Token auth terminates TLS on the proxy, not plain `:8080` |
| **`introspectionEnabled: false`** | Granite 4096 context is too small for MCP introspection |

---

## Checklist (new cluster)

- [ ] Step 1: Enable single-model serving
- [ ] Step 2: Create project `ols-backend`
- [ ] Step 3: Create PVC for the model
- [ ] Step 4: Workbench + download Granite
- [ ] Step 5: Stop workbench
- [ ] Step 6: Create CPU hardware profile
- [ ] Step 7: Placeholder URI connection (if needed)
- [ ] Step 8: Deploy with token auth + CPU runtime
- [ ] Step 9: Add `VLLM_CPU_KVCACHE_SPACE=4`
- [ ] Step 10: Wait for Ready + copy JWT
- [ ] Step 11: Install Lightspeed operator
- [ ] Step 12: Create `rhoai-api-keys` secret
- [ ] Step 13: Create `trusted-certs` ConfigMap
- [ ] Step 14: Create OLSConfig Path B
- [ ] Step 15: Test Lightspeed in console

---

## Quick reference

| Item | Value |
|------|--------|
| Project | `ols-backend` |
| Model name | `granite-8b` |
| Hugging Face model | `ibm-granite/granite-3.0-8b-instruct` |
| PVC / path | `ols-model-storage` / `granite-model` |
| Runtime | **vLLM CPU (x86) ServingRuntime for KServe** |
| Hardware profile | `granite-hardware` — **3 CPU / 32 Gi** (with token auth) |
| Custom args | `--enable-auto-tool-choice`, `--tool-call-parser=granite`, `--max-model-len=4096` |
| Env (ServingRuntime) | `VLLM_CPU_KVCACHE_SPACE=4` |
| Token auth | **Enabled** |
| Strategy | **Recreate** |
| Internal URL | `https://granite-8b-predictor.ols-backend.svc.cluster.local:8443/v1` |
| OLS secret | `rhoai-api-keys` → key `apitoken` = JWT |
| Trusted CA | ConfigMap `trusted-certs` in `openshift-lightspeed` |
| OLSConfig name | `cluster` |

---

## Step 1 — Enable RHOAI single-model serving

1. Open the **RHOAI Dashboard**
2. **Settings** → **Cluster settings** → enable **Single-model serving** → Save
3. **Settings** → **Serving runtimes** → ensure **vLLM CPU (x86) ServingRuntime for KServe** is available/enabled

You do **not** need the NVIDIA GPU runtime for this path.

---

## Step 2 — Create project `ols-backend`

1. OpenShift Console → **Administrator** → **Home** → **Projects** → **Create Project**
2. Name: `ols-backend`
3. **Create**

Wait until it appears in RHOAI → **Projects**.

---

## Step 3 — Create model PVC

1. RHOAI → **Projects** → **ols-backend** → **Cluster storage**
2. **Add cluster storage**

| Field | Value |
|-------|--------|
| Name | `ols-model-storage` |
| Size | **50 GiB** |
| Storage class | cluster default (e.g. Ceph RBD / gp3-csi) |
| Access mode | **ReadWriteOnce (RWO)** |

3. **Create** → wait for **Bound**

---

## Step 4 — Download Granite via workbench

### 4.1 Create workbench

RHOAI → **ols-backend** → **Workbenches** → **Create workbench**

| Field | Value |
|-------|--------|
| Name | `ols-workbench` (or similar) |
| Image | code-server / Python |
| Size | Small or Medium |
| GPU | **None** |
| Storage | new small PVC for workbench home (optional) |

### 4.2 Attach model PVC

**Edit workbench** → add existing storage `ols-model-storage`  
Mount path example: `/opt/app-root/src/ols-model-storage`

### 4.3 Start workbench and download

```bash
pip install -U pip huggingface_hub

cd /opt/app-root/src/ols-model-storage   # use your mount path

hf download ibm-granite/granite-3.0-8b-instruct \
  --local-dir ./granite-model \
  --exclude "*.bin" \
  --exclude "*.pt" \
  --exclude "*.msgpack" \
  --exclude "*.h5" \
  --exclude "*.ot"
```

Verify:

```bash
du -sh ./granite-model
ls ./granite-model/config.json ./granite-model/*.safetensors
```

Expect ~16 GB and multiple `.safetensors` files.

---

## Step 5 — Stop the workbench

RHOAI → **Workbenches** → **Stop**. Wait until **Stopped**.

The inference pod needs exclusive access to the RWO PVC.

---

## Step 6 — Create CPU hardware profile

RHOAI → **Settings** → **Hardware profiles** → **Create**

Display name: `granite-hardware`

| Resource | Default | Min | Max |
|----------|---------|-----|-----|
| CPU | **3** | 2 | 8 |
| Memory | **32 Gi** | 24 Gi | 40 Gi |

**Do not** add `nvidia.com/gpu`.

### Why 3 CPU / 32 Gi?

| Scenario | Requests | Notes |
|----------|----------|--------|
| No token auth | 4 CPU / 32 Gi | Fits some workers |
| **Token auth ON** | **3 CPU / 32 Gi** + proxy 100m / 64Mi | Auth sidecar needs the extra 100m CPU |

On ~16-CPU / ~59-GiB workers that already reserve platform pods, **8 CPU / 48 Gi will not schedule**.

Before deploy, check free request capacity:

```bash
oc describe node -l node-role.kubernetes.io/worker | egrep 'Name:|Allocated resources|cpu |memory '
```

You need a worker with roughly **≥ 3.1 CPU** and **≥ 32.1 Gi** free in *requests* (not just `oc adm top` usage).

---

## Step 7 — Placeholder URI connection (if needed)

If the deploy wizard hides **Cluster storage**, create a dummy connection:

| Field | Value |
|-------|--------|
| Type | URI |
| Name | `placeholder-uri` |
| URI | `https://example.com` |

---

## Step 8 — Deploy Granite (token auth ON)

RHOAI → **ols-backend** → **Deploy model**

### Screen 1 — Model

| Field | Value |
|-------|--------|
| Model name | `granite-8b` |
| Location | **Cluster storage** |
| Cluster storage | `ols-model-storage` |
| Model path | `granite-model` |

### Screen 2 — Deployment

| Field | Value |
|-------|--------|
| Selection | **Manual** |
| Serving runtime | **vLLM CPU (x86) ServingRuntime for KServe** |
| Hardware profile | `granite-hardware` at **3 CPU / 32 Gi** |
| Replicas | **1** |

### Screen 3 — Advanced

Custom runtime arguments (one per line):

```
--enable-auto-tool-choice
--tool-call-parser=granite
--max-model-len=4096
```

| Setting | Value |
|---------|--------|
| External route | Unchecked |
| **Require token authentication** | **Checked** |
| Service account | `granite-lightspeed-client` (optional) or default |
| Deployment strategy | **Recreate** |

Optional pre-create SA:

```bash
oc create serviceaccount granite-lightspeed-client -n ols-backend
```

Review → **Deploy**.

---

## Step 9 — Add `VLLM_CPU_KVCACHE_SPACE` (required)

Deleting/redeploying recreates ServingRuntime `granite-8b`. Add the env every time.

### Console

1. OpenShift → project **`ols-backend`**
2. **Home** → **Search** → **ServingRuntime** → **`granite-8b`**
3. **YAML** → under `spec.containers[0].env`:

```yaml
    env:
    - name: HF_HOME
      value: /tmp/hf_home
    - name: VLLM_CPU_KVCACHE_SPACE
      value: "4"
```

4. **Save**

### CLI

```bash
oc patch servingruntime granite-8b -n ols-backend --type=json -p='[
  {
    "op": "add",
    "path": "/spec/containers/0/env/-",
    "value": { "name": "VLLM_CPU_KVCACHE_SPACE", "value": "4" }
  }
]'
```

If the predictor already started without it, restart the pod:

```bash
oc delete pod -n ols-backend -l serving.kserve.io/inferenceservice=granite-8b
```

Confirm:

```bash
oc get deployment granite-8b-predictor -n ols-backend \
  -o jsonpath='{.spec.template.spec.containers[0].env}' ; echo
```

---

## Step 10 — Wait for Ready and copy the token

### Wait

CPU load + warmup often takes **5–15 minutes**. With token auth the pod has **2 containers** (`kserve-container` + `kube-rbac-proxy`).

```bash
oc get inferenceservice granite-8b -n ols-backend -o wide
oc get pods -n ols-backend -o wide
oc logs -n ols-backend -l serving.kserve.io/inferenceservice=granite-8b -c kserve-container -f
```

Success looks like:

- Pod `2/2 Running` (or both containers Ready)
- InferenceService **Ready=True**
- Logs: `Application startup complete` / listening on `:8080`
- Memory ~22 Gi / 32 Gi (not pegged at the limit)
- URL: `https://granite-8b-predictor.ols-backend.svc.cluster.local:8443`

### Copy JWT

1. RHOAI → **Model Serving** → **`granite-8b`**
2. **Token authentication** → **Token secret** → **Copy**
3. Save the JWT (`eyJ…`) for Step 12 — do not commit it

---

## Step 11 — Install OpenShift Lightspeed

1. OpenShift → **Ecosystem** → **OperatorHub**
2. Search **OpenShift Lightspeed** → **Install** (defaults)
3. Wait for **Succeeded** and namespace `openshift-lightspeed`

---

## Step 12 — Create `rhoai-api-keys` secret

Paste the JWT from Step 10 into [`rhoai-api-keys-secret.yaml`](rhoai-api-keys-secret.yaml), then Import YAML in `openshift-lightspeed`, or:

```bash
oc create secret generic rhoai-api-keys \
  --namespace openshift-lightspeed \
  --from-literal=apitoken='<your-jwt>'
```

The key **must** be named `apitoken`.

---

## Step 13 — Create `trusted-certs` ConfigMap

Required for HTTPS `:8443`. Use **`openshift-service-ca.crt`** (not `service-ca`).

```bash
oc get configmap openshift-service-ca.crt -n openshift-config-managed \
  -o jsonpath='{.data.service-ca\.crt}' > /tmp/service-ca.crt

# Must be ~1000+ bytes, not 0
wc -c /tmp/service-ca.crt

oc create configmap trusted-certs \
  --from-file=service-ca.crt=/tmp/service-ca.crt \
  -n openshift-lightspeed
```

If OLS later reports `certificate is empty`, delete and recreate this ConfigMap.

---

## Step 14 — Create OLSConfig (Path B)

**Installed Operators** → **OpenShift Lightspeed** → **OLSConfig** → **Create**, or Import YAML.

Use [`olsconfig-granite-template.yaml`](olsconfig-granite-template.yaml) with `granite-8b`, or:

```yaml
apiVersion: ols.openshift.io/v1alpha1
kind: OLSConfig
metadata:
  name: cluster
spec:
  llm:
    providers:
      - name: red_hat_openshift_ai
        type: rhoai_vllm
        url: https://granite-8b-predictor.ols-backend.svc.cluster.local:8443/v1
        credentialsSecretRef:
          name: rhoai-api-keys
        models:
          - name: granite-8b
            contextWindowSize: 4096
            parameters:
              maxTokensForResponse: 512
              toolBudgetRatio: 0.1
  ols:
    additionalCAConfigMapRef:
      name: trusted-certs
    defaultProvider: red_hat_openshift_ai
    defaultModel: granite-8b
    introspectionEnabled: false
    logLevel: INFO
```

Wait 2–5 minutes:

```bash
oc get olsconfig cluster -o jsonpath='{.status.overallStatus}{"\n"}'
oc get pods -n openshift-lightspeed
```

Want: overall status **Ready**, pods **Running**.

---

## Step 15 — Test Lightspeed

1. OpenShift Console → hard refresh (Ctrl+Shift+R)
2. Click **Lightspeed** (sparkles, bottom-right)
3. Ask: **What is an OpenShift project?**

Expect an answer in **~10–30+ seconds** on CPU (much slower than GPU).

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|--------|-----|
| `FailedScheduling` / Insufficient cpu or memory | Requests too high for free capacity | Use **3 CPU / 32 Gi** with token auth; check worker free requests |
| Pending after raising to 48 Gi | No worker has 48 Gi free requests | Lower to 32 Gi; free other workloads |
| Ready never comes; memory ~16 Gi then dies | Missing KV env | Set `VLLM_CPU_KVCACHE_SPACE=4` on ServingRuntime |
| Logs: `Using 31.39 GiB for KV cache` | KV env not applied | Patch ServingRuntime; restart predictor pod |
| Multi-Attach / PVC errors | Workbench still running | Stop workbench |
| Pod `0/2` after auth enabled | Normal until vLLM finishes loading | Wait; both containers must become Ready |
| OLS: `certificate is empty` | Bad/empty trusted-certs | Recreate from `openshift-service-ca.crt` |
| OLS: 401 / LLM not ready | Wrong JWT | Re-copy token into `rhoai-api-keys` |
| OLS: connection error | Wrong URL/port | Use `https://…:8443/v1` with token auth |
| Prompt too long | Introspection on | Keep `introspectionEnabled: false` |

### Useful commands

```bash
# Status
oc get inferenceservice granite-8b -n ols-backend -o wide
oc get pods -n ols-backend -o wide
oc adm top pod -n ols-backend

# Why Pending?
oc describe pod -n ols-backend -l serving.kserve.io/inferenceservice=granite-8b | tail -40

# Env + resources
oc get servingruntime granite-8b -n ols-backend -o jsonpath='{.spec.containers[0].env}{"\n"}'
oc get deployment granite-8b-predictor -n ols-backend \
  -o jsonpath='{.spec.template.spec.containers[*].name}{"\n"}{.spec.template.spec.containers[*].resources}{"\n"}'

# Lightspeed
oc get olsconfig cluster -o yaml | less
oc logs -n openshift-lightspeed deployment/lightspeed-app-server -c lightspeed-service-api --tail=50
```

---

## Path A vs Path B (Lightspeed URL)

| Path | When | URL | Extra setup |
|------|------|-----|-------------|
| **B (this guide)** | Token auth **enabled** | `https://…:8443/v1` | `trusted-certs` + JWT secret |
| **A** | Token auth **disabled** | `http://…:8080/v1` | Secret still required by OLS, but can be a dummy string |

For demos, prefer **Path B**.

---

## Files in this repo

| File | Use |
|------|-----|
| [`CPU-NO-GPU-GUIDE.md`](CPU-NO-GPU-GUIDE.md) | This guide |
| [`README.md`](README.md) | GPU sandbox variant |
| [`rhoai-api-keys-secret.yaml`](rhoai-api-keys-secret.yaml) | Step 12 template |
| [`olsconfig-granite-template.yaml`](olsconfig-granite-template.yaml) | Step 14 template |
| [`cluster-access.example.md`](cluster-access.example.md) | Copy to `cluster-access.md` for lab URLs/passwords |
