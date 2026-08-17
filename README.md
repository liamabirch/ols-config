# Granite 3.0 8B on RHOAI for OpenShift Lightspeed (HTTPS)

Deploy **IBM Granite 3.0 8B Instruct** on Red Hat OpenShift AI (RHOAI) and connect it to **OpenShift Lightspeed** over **HTTPS with token authentication** — GUI-first, with YAML only where the console has no form.

**Tested on:** OpenShift 4.20–4.21, RHOAI 3.4+, Lightspeed Operator 1.1.1, NVIDIA GPU sandbox and CPU-only clusters

**Time:** ~2–3 hours (mostly model download and model load)

> **No GPUs?** Use [`CPU-NO-GPU-GUIDE.md`](CPU-NO-GPU-GUIDE.md) — same HTTPS + token-auth flow, but vLLM CPU (x86) sizing (`3 CPU / 32 Gi` + `VLLM_CPU_KVCACHE_SPACE=4`).

---

## Cluster access

Lab URLs change each sandbox. Copy [`cluster-access.example.md`](cluster-access.example.md) to `cluster-access.md` and fill in your values. `cluster-access.md` is gitignored.

| Resource | URL pattern |
|----------|-------------|
| RHOAI Dashboard | `https://data-science-gateway.apps.ocp.<cluster>.<domain>` |
| OpenShift Console | `https://console-openshift-console.apps.ocp.<cluster>.<domain>` |

```bash
oc login https://api.ocp.<cluster>.<domain>:6443 \
  -u admin -p '<password>' --insecure-skip-tls-verify
```

---

## What you are building

```
OpenShift Console
  └── Lightspeed chat (sparkles icon, bottom-right)
        ↓
openshift-lightspeed
  ├── OLSConfig cluster
  ├── Secret rhoai-api-keys  (JWT from RHOAI)
  └── ConfigMap trusted-certs  (cluster service CA)
        ↓  HTTPS :8443 + Authorization: Bearer <JWT>
ols-backend
  ├── InferenceService: granite-8b
  │     ├── kserve-container (vLLM)
  │     └── kube-rbac-proxy  (TLS + token validation)
  ├── ServiceAccount: granite-lightspeed-client  ← set during deploy
  ├── Hardware profile: granite-8b-gpu
  └── PVC: granite-model-storage / granite-model (~16 GB)
```

When **Require token authentication** is enabled, RHOAI adds `kube-rbac-proxy` in front of vLLM. Lightspeed calls **`https://…:8443/v1`**, not plain HTTP on `:8080`.

---

## Token auth and the service account (read this first)

HTTPS + Lightspeed requires **two related steps** at deploy time:

| Step | When | What |
|------|------|------|
| **10a — Pre-create SA** (recommended) | Before deploy | Create `granite-lightspeed-client` in `ols-backend` so the name exists |
| **10 — Deploy wizard** (required) | During deploy | Enable **Require token authentication** and set **Service account name** to `granite-lightspeed-client` |

```text
Pre-create SA (optional but recommended)
        ↓
Deploy wizard: token auth ON + service account name filled in  ← this wires it up
        ↓
RHOAI issues JWT bound to that service account
        ↓
Copy JWT → rhoai-api-keys secret → OLSConfig (HTTPS :8443)
```

- **Pre-creating the SA** avoids deploy failures if the name does not exist yet.
- **The deploy wizard** is where RHOAI actually **associates** the model with the service account and enables token auth.
- You **cannot** add token auth or change the service account on an existing deployment — delete and redeploy if needed.

---

## Important rules

| Rule | Why |
|------|-----|
| **Set service account name in deploy wizard** | This is how RHOAI binds the inference token to your SA |
| **Require token authentication ON** | Enables HTTPS `:8443` and issues the JWT for Lightspeed |
| **Copy the real JWT into OLS secret** | `apitoken: unused` causes 401 errors |
| **Create `trusted-certs` ConfigMap** | Lightspeed must trust the cluster service CA for `:8443` |
| **OLS URL is `https://…:8443/v1`** | Not `:8080` when token auth is enabled |
| **One GPU = one model** | Delete other GPU deployments before deploying Granite |
| **Stop workbench before deploy** | RWO PVC allows only one pod at a time |
| **Add all three Granite vLLM args** | Missing any causes CrashLoopBackOff |
| **Use Recreate deployment strategy** | Rolling update briefly needs 2 GPUs on a single-GPU cluster |
| **OLS model name must match deploy name** | Same name in OLSConfig `defaultModel` and `models[].name` |
| **introspection off for Granite** | 4096 context is too small for MCP cluster queries |

---

## Checklist

- [ ] Step 1: Enable single-model serving + vLLM NVIDIA runtime
- [ ] Step 2: Create project `ols-backend`
- [ ] Step 3: Create PVC `granite-model-storage` (50 GiB, RWO)
- [ ] Steps 4–6: Workbench + download Granite to `./granite-model`
- [ ] Step 7: Create hardware profile `granite-8b-gpu`
- [ ] Step 8: Stop workbench + delete other GPU models
- [ ] Step 9: Placeholder URI connection (if wizard needs it)
- [ ] Step 10a: **(Recommended)** Pre-create SA `granite-lightspeed-client`
- [ ] Step 10: **Deploy Granite** — token auth ON, SA name set, three args, Recreate
- [ ] Step 11: Granite **Ready** + verify SA/token + copy JWT
- [ ] Step 12: Install Lightspeed operator
- [ ] Step 13: Create `rhoai-api-keys` secret with real JWT
- [ ] Step 14a: Create `trusted-certs` ConfigMap
- [ ] Step 14: Create OLSConfig (`https://…:8443/v1`)
- [ ] Step 15: OLS status **Ready**
- [ ] Step 16: Test Lightspeed in console

---

## Step 1 — Enable RHOAI cluster settings

One-time setup. Skip if already enabled.

1. Open the **RHOAI Dashboard**
2. Log in as **admin**
3. **Settings** → **Cluster settings** → enable **Single-model serving** → Save
4. **Settings** → **Serving runtimes** → enable **vLLM NVIDIA GPU ServingRuntime for KServe** → Save

**You should see:** Both settings enabled.

---

## Step 2 — Create the `ols-backend` project

1. OpenShift Console → **Administrator** → **Home** → **Projects** → **Create Project**
2. Name: `ols-backend`, Display name: `OLS Backend`
3. **Create**

**You should see:** Project appears in RHOAI → **Projects** within ~30 seconds.

---

## Step 3 — Create model storage (PVC)

1. RHOAI → **Projects** → **ols-backend** → **Cluster storage** → **Add cluster storage**

| Field | Value |
|-------|--------|
| Name | `granite-model-storage` |
| Size | **50 GiB** |
| Storage class | cluster default (e.g. `gp3-csi`, Ceph RBD) |
| Access mode | **ReadWriteOnce (RWO)** |

3. **Create** → wait for **Bound**

---

## Step 4 — Create the workbench

RHOAI → **ols-backend** → **Workbenches** → **Create workbench**

| Section | Field | Value |
|---------|-------|-------|
| General | Name | `granite-workbench` |
| Image | Workbench image | **code-server** (Python 3.12) |
| Size | Workbench size | **Small** or **Medium** |
| Accelerators | GPU | **None** |
| Cluster storage | Storage | **Create new storage**, **20 GiB**, **RWO** |

**Create workbench** → status should be **Stopped**.

---

## Step 5 — Attach model PVC to the workbench

1. **Workbenches** → **granite-workbench** → **Actions** → **Edit workbench**
2. **Cluster storage** → **Add cluster storage**

| Field | Value |
|-------|--------|
| Storage option | **Use existing storage** |
| Persistent storage claim | `granite-model-storage` |
| Mount path | `/opt/app-root/src/granite-model-storage` |

3. **Save**

---

## Step 6 — Download the Granite model

### 6.1 Start the workbench

**Start workbench** → wait for **Running** → **Open workbench**

### 6.2 Install Hugging Face CLI

```bash
pip install -U pip huggingface_hub
hf --version
```

### 6.3 Download Granite

```bash
cd /opt/app-root/src/granite-model-storage

hf download ibm-granite/granite-3.0-8b-instruct \
  --local-dir ./granite-model \
  --exclude "*.bin" \
  --exclude "*.pt" \
  --exclude "*.msgpack" \
  --exclude "*.h5" \
  --exclude "*.ot"
```

**Time:** 30–60 minutes (~16 GB).

### 6.4 Verify

```bash
du -sh ./granite-model
ls -lh ./granite-model/*.safetensors
ls ./granite-model/config.json
```

---

## Step 7 — Create the GPU hardware profile

RHOAI → **Settings** → **Hardware profiles** → **Create hardware profile**

Display name: `granite-8b-gpu`

### CPU

| Field | Value |
|-------|--------|
| Resource identifier | `cpu` |
| Default | **4** Cores |
| Minimum | **2** |
| Maximum | **6** |

### Memory

| Field | Value |
|-------|--------|
| Resource identifier | `memory` |
| Default | **16** GiB |
| Minimum | **8** GiB |
| Maximum | **24** GiB |

### GPU

| Field | Value |
|-------|--------|
| Resource identifier | `nvidia.com/gpu` |
| Resource type | **Other** |
| Default / Min / Max | **1** |

> Do not set memory maximum to 8 GiB — Granite needs up to 24 GiB.

---

## Step 8 — Prepare for deployment

### 8.1 Stop the workbench

RHOAI → **Workbenches** → **Stop workbench** → wait for **Stopped**

The inference pod needs exclusive access to the model PVC.

### 8.2 Free the GPU

Delete **`llama-32-3b-instruct`** in **`my-first-model`** (or any other GPU deployment) before deploying Granite.

```bash
oc get inferenceservice -A
oc delete inferenceservice llama-32-3b-instruct -n my-first-model   # if present
```

---

## Step 9 — Placeholder URI connection (if needed)

RHOAI may hide **Cluster storage** in the deploy wizard until the project has at least one connection.

1. RHOAI → **ols-backend** → **Connections** → **Create connection**

| Field | Value |
|-------|--------|
| Connection type | **URI** |
| Name | `placeholder-uri` |
| URI | `https://example.com` |

2. **Create** (not used for deploy — only unlocks Cluster storage)

---

## Step 10a — Pre-create the service account (recommended)

Do this **before** opening the deploy wizard. You will **reference this same name during deploy** in Step 10.

### Option A — Import YAML

OpenShift Console → project **`ols-backend`** → **+** → **Import YAML**:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: granite-lightspeed-client
  namespace: ols-backend
```

Or apply [`granite-lightspeed-client-sa.yaml`](granite-lightspeed-client-sa.yaml).

### Option B — CLI

```bash
oc create serviceaccount granite-lightspeed-client -n ols-backend
```

### Verify

```bash
oc get serviceaccount granite-lightspeed-client -n ols-backend
```

**You should see:** `granite-lightspeed-client` listed in `ols-backend`.

> **Skip this step?** You can try entering `granite-lightspeed-client` only in the deploy wizard — but if the SA does not exist, deploy may fail. Pre-creating is the reliable approach.

---

## Step 10 — Deploy Granite (token auth + service account)

RHOAI → **Projects** → **ols-backend** → **Deploy model**

This is where you **enable HTTPS/token auth** and **wire up the service account**.

### Screen 1 — Model details

| Field | Value |
|-------|--------|
| Model name | e.g. `granite-8b` — **remember this name** |
| Model location | **Cluster storage** |
| Cluster storage | `granite-model-storage` |
| Model path | `granite-model` |

Click **Next**.

### Screen 2 — Model deployment

| Field | Value |
|-------|--------|
| Selection | **Manual selection** |
| Deployment resource | **vLLM NVIDIA GPU ServingRuntime for KServe** |
| Hardware profile | `granite-8b-gpu` |
| Number of replicas | **1** |

Click **Next**.

### Screen 3 — Advanced settings (HTTPS + service account)

#### Required custom runtime arguments

Check **Add custom runtime arguments** and enter **one argument per line**:

```
--enable-auto-tool-choice
--tool-call-parser=granite
--max-model-len=4096
```

| Argument | Why |
|----------|-----|
| `--enable-auto-tool-choice` | Enables tool/function calls for Lightspeed |
| `--tool-call-parser=granite` | Granite-specific parser — default will fail |
| `--max-model-len=4096` | Granite's real limit — **8192 crashes vLLM** |

#### Token authentication and service account

| Setting | Value |
|---------|--------|
| Publish as AI asset endpoint | **Unchecked** |
| External route | **Unchecked** |
| **Require token authentication** | **Checked** |
| **Service account name** | **`granite-lightspeed-client`** |
| Deployment strategy | **Recreate** |

| Setting | What it does |
|---------|----------------|
| **Require token authentication** | Adds `kube-rbac-proxy`, exposes **HTTPS on :8443**, generates a JWT |
| **Service account name** | Binds the deployment and token to `granite-lightspeed-client` |

Click **Next**.

### Screen 4 — Review and deploy

Confirm on the review screen:

- [ ] Model path `granite-model` on PVC `granite-model-storage`
- [ ] Hardware profile `granite-8b-gpu`
- [ ] All three custom runtime args present
- [ ] **Require token authentication** checked
- [ ] **Service account name** = `granite-lightspeed-client`
- [ ] Deployment strategy **Recreate**

Click **Deploy**.

**You should see:**

- Predictor pod with **2 containers** (`kserve-container` + `kube-rbac-proxy`)
- InferenceService URL using **`https://…:8443`** (not `http://…:8080`)

---

## Step 11 — Wait for Ready, verify auth, copy JWT

### 11.1 Wait for Ready

1. RHOAI → **Model Serving** → watch **`granite-8b`** → **Ready**
2. **Time:** ~15–25 minutes on GPU

```bash
oc get inferenceservice granite-8b -n ols-backend -o wide
oc get pods -n ols-backend -o wide
```

**You should see:**

- InferenceService **Ready=True**
- Pod **2/2 Running** (both containers ready)
- URL: `https://granite-8b-predictor.ols-backend.svc.cluster.local:8443`

OLSConfig uses: `https://granite-8b-predictor.ols-backend.svc.cluster.local:8443/v1`

### 11.2 Verify service account and token auth

```bash
# Service account exists
oc get sa granite-lightspeed-client -n ols-backend

# Token auth enabled on the InferenceService
oc get inferenceservice granite-8b -n ols-backend \
  -o jsonpath='auth={.metadata.annotations.security\.opendatahub\.io/enable-auth}{"\n"}'

# Predictor uses two containers when auth is on
oc get deployment granite-8b-predictor -n ols-backend \
  -o jsonpath='{.spec.template.spec.containers[*].name}{"\n"}'
```

**You should see:** `auth=true` and containers `kserve-container kube-rbac-proxy`.

### 11.3 Copy the inference token (for Step 13)

RHOAI created a JWT when you enabled token authentication.

1. RHOAI → **Model Serving** → **`granite-8b`**
2. **⋮** menu or expand row → **Token authentication** → **Token secret** → **Copy**
3. Save the JWT (`eyJ…`) — **do not commit it to git**

**CLI alternative:**

```bash
oc get secrets -n ols-backend
# Look for a secret tied to granite-8b / granite-lightspeed-client
oc get secret <token-secret-name> -n ols-backend \
  -o jsonpath='{.data.token}' | base64 -d && echo
```

| Symptom | Fix |
|---------|-----|
| Pending + `Insufficient nvidia.com/gpu` | Delete other GPU models (Step 8.2) |
| Pending | Stop workbench (Step 8.1) |
| CrashLoopBackOff | Add all three custom runtime args |
| Pod `0/2` for a long time | Normal during model load — wait for vLLM |
| URL shows `:8080` only | Token auth not enabled — delete and redeploy Step 10 |
| No token in Model Serving UI | Confirm **Require token authentication** was checked |
| Deploy failed on service account | Run Step 10a first, then redeploy |

---

## Step 12 — Install OpenShift Lightspeed operator

1. OpenShift → **Administrator** → **Ecosystem** → **OperatorHub**
2. Search **OpenShift Lightspeed** → **Install** (defaults)
3. Wait for status **Succeeded**

**You should see:** Namespace `openshift-lightspeed` created.

---

## Step 13 — Create OLS credentials secret

Lightspeed reads this secret and sends `apitoken` as `Authorization: Bearer <token>` on every inference request. **Use the real JWT from Step 11.3.**

No GUI form exists for this secret — use **Import YAML** or CLI.

### Option A — Import YAML

OpenShift → project **`openshift-lightspeed`** → **+** → **Import YAML**:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: rhoai-api-keys
  namespace: openshift-lightspeed
type: Opaque
stringData:
  apitoken: <your-rhoai-inference-token>
```

### Option B — CLI

```bash
oc create secret generic rhoai-api-keys \
  --namespace openshift-lightspeed \
  --from-literal=apitoken='<your-rhoai-inference-token>'
```

Or edit and import [`rhoai-api-keys-secret.yaml`](rhoai-api-keys-secret.yaml).

**You should see:** Secret `rhoai-api-keys` in **openshift-lightspeed** → **Secrets**.

---

## Step 14a — Create trusted CA ConfigMap (required for HTTPS)

Token auth terminates TLS on port **8443** using the cluster service CA. Lightspeed must trust that CA.

```bash
# IMPORTANT: use openshift-service-ca.crt (not service-ca)
oc get configmap openshift-service-ca.crt -n openshift-config-managed \
  -o jsonpath='{.data.service-ca\.crt}' > /tmp/service-ca.crt

# Must be ~1000+ bytes, not 0
wc -c /tmp/service-ca.crt

oc create configmap trusted-certs \
  --from-file=service-ca.crt=/tmp/service-ca.crt \
  -n openshift-lightspeed
```

If OLS reports `certificate is empty`, delete and recreate using the commands above.

---

## Step 14 — Create OLSConfig

**Before you start:** Granite **Ready** (Step 11), Step 13 secret exists, Step 14a ConfigMap exists.

### Option A — Operator GUI

**Ecosystem** → **Installed Operators** → **OpenShift Lightspeed Operator** → **OLSConfig** → **Create OLSConfig**

**Alternative:** **Home** → **Search** → **OLSConfig** → **Create OLSConfig**

Replace `<your-model-name>` (e.g. `granite-8b`):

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
        url: https://<your-model-name>-predictor.ols-backend.svc.cluster.local:8443/v1
        credentialsSecretRef:
          name: rhoai-api-keys
        models:
          - name: <your-model-name>
            contextWindowSize: 4096
            parameters:
              maxTokensForResponse: 512
              toolBudgetRatio: 0.1
  ols:
    additionalCAConfigMapRef:
      name: trusted-certs
    defaultProvider: red_hat_openshift_ai
    defaultModel: <your-model-name>
    introspectionEnabled: false
    logLevel: INFO
```

### Option B — Import YAML

Project **`openshift-lightspeed`** → **+** → **Import YAML** — paste the same YAML, or use [`olsconfig-granite-template.yaml`](olsconfig-granite-template.yaml) after replacing placeholders.

### OLS settings

| Setting | Value | Why |
|---------|-------|-----|
| `metadata.name` | `cluster` | Always `cluster` |
| `url` | `https://…:8443/v1` | Token auth + TLS |
| `additionalCAConfigMapRef` | `trusted-certs` | Trust cluster service CA |
| `credentialsSecretRef` | `rhoai-api-keys` | JWT from Step 11.3 |
| `defaultModel` | Your Step 10 model name | Must match exactly |
| `contextWindowSize` | `4096` | Granite maximum |
| `introspectionEnabled` | `false` | MCP won't fit in 4096 tokens |

---

## Step 15 — Wait for Lightspeed to become Ready

Wait 2–5 minutes, then check:

```bash
oc get olsconfig cluster -o jsonpath='{.status.overallStatus}{"\n"}'
oc get pods -n openshift-lightspeed
```

1. **Home** → **Search** → **OLSConfig** → **cluster** → status **Ready**
2. **openshift-lightspeed** → **Pods** — all **Running**

| Symptom | Fix |
|---------|-----|
| `ResourceReconciliation Failed` / `certificate is empty` | Recreate `trusted-certs` from `openshift-service-ca.crt` |
| `LLM is not ready` (401) | JWT in `rhoai-api-keys` must match RHOAI token secret — re-copy from Step 11.3 |
| Connection error | Confirm `https://` and `:8443/v1` in OLSConfig |
| Wrong model name | `defaultModel` must match deploy name exactly |

---

## Step 16 — Test Lightspeed

1. Open **OpenShift Console** (Developer or Administrator view)
2. Hard refresh (Ctrl+Shift+R)
3. Click **Lightspeed** (sparkles icon, bottom-right)
4. Ask: **What is an OpenShift project?**

**You should see:** An answer within a few seconds (GPU) or longer on CPU.

---

## Quick reference

| Item | Value |
|------|--------|
| Project | `ols-backend` |
| Service account (pre-create Step 10a, set in deploy Step 10) | `granite-lightspeed-client` |
| Model name | `granite-8b` (your choice — use everywhere) |
| Hugging Face model | `ibm-granite/granite-3.0-8b-instruct` |
| PVC / folder | `granite-model-storage` / `granite-model/` |
| Hardware profile | `granite-8b-gpu` (4 CPU, 16–24 GiB, 1 GPU) |
| Custom runtime args | `--enable-auto-tool-choice`, `--tool-call-parser=granite`, `--max-model-len=4096` |
| Token auth | **Enabled** (deploy wizard Screen 3) |
| Deployment strategy | **Recreate** |
| Internal HTTPS URL | `https://<model>-predictor.ols-backend.svc.cluster.local:8443/v1` |
| OLS secret | `rhoai-api-keys` → key `apitoken` = JWT from Model Serving |
| Trusted CA | ConfigMap `trusted-certs` in `openshift-lightspeed` |
| OLSConfig name | `cluster` |

---

## YAML files

| File | Step |
|------|------|
| [`granite-lightspeed-client-sa.yaml`](granite-lightspeed-client-sa.yaml) | Step 10a — optional pre-create service account |
| [`rhoai-api-keys-secret.yaml`](rhoai-api-keys-secret.yaml) | Step 13 — OLS credentials (real JWT) |
| [`olsconfig-granite-template.yaml`](olsconfig-granite-template.yaml) | Step 14 — OLSConfig HTTPS template |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Insufficient nvidia.com/gpu` | Delete `llama-32-3b-instruct` in `my-first-model` |
| Multi-Attach error on PVC | Stop workbench before deploy |
| vLLM CrashLoopBackOff | Add all three custom runtime args; confirm `--max-model-len=4096` |
| Deploy fails on service account | Pre-create SA (Step 10a), then redeploy with SA name in wizard |
| OLS URL still `:8080` | Redeploy with **Require token authentication** checked |
| No JWT in Model Serving | Token auth was not enabled at deploy — redeploy Step 10 |
| Lightspeed: 401 | Re-copy JWT into `rhoai-api-keys` |
| Lightspeed: certificate error | Fix `trusted-certs` ConfigMap |
| Lightspeed: prompt too long | Keep `introspectionEnabled: false` |

---

## HTTP fallback (not recommended)

If token authentication is **disabled** at deploy time, you can use `http://…:8080/v1` and omit `additionalCAConfigMapRef`. Lightspeed still requires `credentialsSecretRef`, but RHOAI will not validate the token. **For demos and production-like setups, use HTTPS + token auth (this guide).**
