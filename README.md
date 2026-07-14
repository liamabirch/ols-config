# Granite 3.0 8B on RHOAI for OpenShift Lightspeed

Deploy **IBM Granite 3.0 8B Instruct** on Red Hat OpenShift AI (RHOAI) and connect it to **OpenShift Lightspeed** — GUI-first, with YAML only where the console has no form.

**Tested on:** OpenShift 4.20, RHOAI 3.4, Lightspeed Operator 1.1.1, single NVIDIA GPU sandbox

---

## What you are building

```
OpenShift Console
  └── Lightspeed chat (sparkles icon, bottom-right)
        ↓
openshift-lightspeed
  └── OLSConfig → your Granite model
        ↓
ols-backend
  ├── InferenceService: <your-model-name>
  ├── Hardware profile: granite-8b-gpu
  └── PVC: granite-model-storage/granite-model (~16 GB)
```

---

## Important rules

| Rule | Why |
|------|-----|
| **One GPU = one model** | Delete other GPU deployments before deploying Granite |
| **Stop workbench before deploy** | RWO PVC allows only one pod at a time |
| **Delete pre-provisioned Llama first** | Sandboxes often ship with `llama-32-3b-instruct` in `my-first-model` |
| **Add all three Granite vLLM args** | Required on deploy Screen 3 — missing any causes CrashLoopBackOff |
| **Use Recreate deployment strategy** | Rolling update briefly needs 2 GPUs on a single-GPU cluster |
| **OLS model name must match deploy name** | Use the exact name from Step 10 everywhere in OLSConfig |
| **OLS URL needs port `:8080`** | Required for RHOAI wizard deploys |
| **introspection off for Granite** | 4096 context is too small for MCP cluster queries |

---

## Step 1 — Enable RHOAI cluster settings

One-time setup. Skip if already enabled.

1. Open the **RHOAI Dashboard** (see `cluster-access.md`)
2. Log in as **admin**
3. **Settings** → **Cluster settings** → enable **Single-model serving** → Save
4. **Settings** → **Serving runtimes** → enable **vLLM NVIDIA GPU ServingRuntime for KServe** → Save

**You should see:** Both settings enabled.

---

## Step 2 — Create the `ols-backend` project

1. Open **OpenShift Console** → **Administrator** perspective
2. **Home** → **Projects** → **Create Project**
3. Name: `ols-backend`, Display name: `OLS Backend`
4. Click **Create**

**You should see:** Project appears in RHOAI → **Projects** within ~30 seconds.

---

## Step 3 — Create model storage (PVC)

1. RHOAI → **Projects** → **ols-backend** → **Cluster storage** tab
2. **Add cluster storage**

| Field | Value |
|-------|-------|
| Name | `granite-model-storage` |
| Size | **50 GiB** |
| Storage class | `gp3-csi` (or your cluster default) |
| Access mode | **ReadWriteOnce (RWO)** |

3. Click **Create**

**You should see:** PVC status **Bound**.

---

## Step 4 — Create the workbench

1. RHOAI → **ols-backend** → **Workbenches** → **Create workbench**

| Section | Field | Value |
|---------|-------|-------|
| General | Name | `granite-workbench` |
| Image | Workbench image | **code-server** (Python 3.12) |
| Size | Workbench size | **Small** or **Medium** |
| Accelerators | GPU | **None** |
| Cluster storage | Storage | **Create new storage**, **20 GiB**, **RWO** |

2. Click **Create workbench**

**You should see:** Workbench status **Stopped**.

---

## Step 5 — Attach model PVC to the workbench

1. **Workbenches** → **granite-workbench** → **Actions** → **Edit workbench**
2. **Cluster storage** → **Add cluster storage**

| Field | Value |
|-------|-------|
| Storage option | **Use existing storage** |
| Persistent storage claim | `granite-model-storage` |
| Mount path | `/opt/app-root/src/granite-model-storage` |

3. Click **Save**

---

## Step 6 — Download the Granite model

### 6.1 Start the workbench

1. **Start workbench** → wait for **Running**
2. Click **Open workbench** (↗)

### 6.2 Install Hugging Face CLI

In the workbench terminal:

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

**You should see:** ~16 GB, multiple `.safetensors` files, `config.json` present.

---

## Step 7 — Create the GPU hardware profile

1. RHOAI → **Settings** → **Hardware profiles** → **Create hardware profile**
2. Display name: `granite-8b-gpu`
3. Click **Add resource** for each row:

### CPU

| Field | Value |
|-------|-------|
| Resource identifier | `cpu` |
| Resource type | CPU |
| Default | **4** Cores |
| Minimum allowed | **2** Cores |
| Maximum allowed | **6** Cores |

### Memory

| Field | Value |
|-------|-------|
| Resource identifier | `memory` |
| Resource type | Memory |
| Default | **16** GiB |
| Minimum allowed | **8** GiB |
| Maximum allowed | **24** GiB |

### GPU

| Field | Value |
|-------|-------|
| Resource identifier | `nvidia.com/gpu` |
| Resource type | **Other** |
| Default | **1** |
| Minimum allowed | **1** |
| Maximum allowed | **1** |

4. Click **Create**

> **Do not** set memory maximum to 8 GiB — Granite needs up to 24 GiB.

**You should see:** Profile `granite-8b-gpu` in the list.

---

## Step 8 — Prepare for deployment

### 8.1 Stop the workbench

1. RHOAI → **ols-backend** → **Workbenches** → **Stop workbench**
2. Wait for status **Stopped**

The inference pod needs exclusive access to the model PVC.

### 8.2 Free the GPU

Many sandboxes ship with **`llama-32-3b-instruct`** in project **`my-first-model`**. Delete it before deploying Granite.

**Via RHOAI GUI:**

1. RHOAI → **Model Serving**
2. Find **`llama-32-3b-instruct`** (project: `my-first-model`) or any other GPU deployment
3. **⋮** → **Delete** → confirm
4. Wait 1–2 minutes

**Verify (optional CLI):**

```bash
oc get inferenceservice -A
oc delete inferenceservice llama-32-3b-instruct -n my-first-model   # if present
```

**You should see:** No other GPU model deployments running before Step 10.

---

## Step 9 — Add placeholder URI connection

RHOAI may hide **Cluster storage** in the deploy wizard until the project has at least one connection.

1. RHOAI → **ols-backend** → **Connections** → **Create connection**

| Field | Value |
|-------|-------|
| Connection type | **URI** |
| Name | `placeholder-uri` |
| URI | `https://example.com` |

2. Click **Create** (not used for deploy — only unlocks Cluster storage option)

---

## Step 10 — Deploy Granite

1. RHOAI → **Projects** → **ols-backend** → **Deploy model**

### Screen 1 — Model details

| Field | Value |
|-------|-------|
| Model name | e.g. `granite-8b` — **you choose; remember this name** |
| Model location | **Cluster storage** |
| Cluster storage | `granite-model-storage` |
| Model path | `granite-model` |

Click **Next**.

### Screen 2 — Model deployment

| Field | Value |
|-------|-------|
| Selection | **Manual selection** |
| Deployment resource | **vLLM NVIDIA GPU ServingRuntime for KServe** |
| Hardware profile | `granite-8b-gpu` |
| Number of replicas | **1** |

Click **Next**.

### Screen 3 — Advanced settings

#### Required custom runtime arguments

1. Check **Add custom runtime arguments**
2. Enter **one argument per line**:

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

#### Other settings

| Setting | Value |
|---------|-------|
| Publish as AI asset endpoint | **Unchecked** |
| External route | **Unchecked** |
| Require token authentication | **Unchecked** |
| Deployment strategy | **Recreate** |

Click **Next**.

### Screen 4 — Review and deploy

Confirm model path, hardware profile, all three custom args, and **Recreate** strategy. Click **Deploy**.

---

## Step 11 — Wait for Granite to become Ready

1. RHOAI → **Model Serving**
2. Watch your deployment: Pending → Deploying → **Ready**

**Time:** 15–25 minutes.

**Note for Step 14** — your OLS URL will be:

```
http://<your-model-name>-predictor.ols-backend.svc.cluster.local:8080/v1
```

| Symptom | Fix |
|---------|-----|
| Pending + `Insufficient nvidia.com/gpu` | Delete `llama-32-3b-instruct` (Step 8.2) |
| Pending | Stop workbench (Step 8.1) |
| CrashLoopBackOff | Add all three custom runtime args (Step 10 Screen 3) |

---

## Step 12 — Install OpenShift Lightspeed operator

1. OpenShift Console → **Administrator** → **Ecosystem** → **OperatorHub**
2. Search: `OpenShift Lightspeed`
3. Click tile → **Install** → accept defaults → **Install**
4. Wait for status **Succeeded**

**You should see:** Namespace `openshift-lightspeed` created.

---

## Step 13 — Create OLS credentials secret

No GUI form exists for this secret — use **Import YAML**.

1. OpenShift Console → **Administrator** → project **`openshift-lightspeed`**
2. Click **+** → **Import YAML**
3. Paste:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: rhoai-api-keys
  namespace: openshift-lightspeed
type: Opaque
stringData:
  apitoken: unused
```

4. Click **Create**

Or import [`rhoai-api-keys-secret.yaml`](rhoai-api-keys-secret.yaml).

> Granite does not enforce API token auth. Lightspeed requires the secret with an `apitoken` key.

---

## Step 14 — Create OLSConfig

**Before you start:** Granite must be **Ready** and the Step 13 secret must exist.

### Option A — GUI (recommended)

1. **Ecosystem** → **Installed Operators** → **OpenShift Lightspeed Operator**
2. **OLSConfig** tab → **Create OLSConfig**

**Alternative:** **Home** → **Search** → **OLSConfig** → **Create OLSConfig**

3. Paste the YAML below
4. Replace every `<your-model-name>` with the name from Step 10
5. Click **Create**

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
        url: http://<your-model-name>-predictor.ols-backend.svc.cluster.local:8080/v1
        credentialsSecretRef:
          name: rhoai-api-keys
        models:
          - name: <your-model-name>
            contextWindowSize: 4096
            parameters:
              maxTokensForResponse: 512
              toolBudgetRatio: 0.1
  ols:
    defaultProvider: red_hat_openshift_ai
    defaultModel: <your-model-name>
    introspectionEnabled: false
    logLevel: INFO
```

### Option B — Import YAML

1. Project **`openshift-lightspeed`** → **+** → **Import YAML**
2. Paste the same YAML (with your model name), or use [`olsconfig-granite-template.yaml`](olsconfig-granite-template.yaml) after replacing `<your-model-name>`

### OLS settings

| Setting | Value | Why |
|---------|-------|-----|
| `metadata.name` | `cluster` | Always `cluster` |
| `url` | `…:8080/v1` | Required for RHOAI wizard deploy |
| `defaultModel` | Your Step 10 model name | Must match exactly |
| `contextWindowSize` | `4096` | Granite maximum |
| `introspectionEnabled` | `false` | MCP won't fit in 4096 tokens |

---

## Step 15 — Wait for Lightspeed to become Ready

Wait 2–5 minutes, then check:

1. **Home** → **Search** → **OLSConfig** → **cluster** → status **Ready**
2. **openshift-lightspeed** → **Pods** — all Running

If **NotReady** with `LLM is not ready`:

- Confirm URL includes **`:8080`**
- Confirm `defaultModel` matches your Step 10 model name exactly

```bash
oc get olsconfig cluster -o jsonpath='{.status.overallStatus}{"\n"}'
oc get pods -n openshift-lightspeed
```

---

## Step 16 — Test Lightspeed

1. Open **OpenShift Console** (Developer or Administrator view)
2. Hard refresh (Ctrl+Shift+R)
3. Click **Lightspeed** (sparkles icon, bottom-right)
4. Ask: **"What is an OpenShift project?"**

**You should see:** An answer within ~5–15 seconds.

---

## Checklist

- [ ] Step 1: Enable single-model serving + vLLM NVIDIA runtime
- [ ] Step 2: Create project `ols-backend`
- [ ] Step 3: Create PVC `granite-model-storage` (50 GiB, RWO)
- [ ] Step 4: Create workbench `granite-workbench` (no GPU)
- [ ] Step 5: Attach model PVC to workbench
- [ ] Step 6: Download Granite to `./granite-model` (~16 GB)
- [ ] Step 7: Create hardware profile `granite-8b-gpu` (24 GiB max memory)
- [ ] Step 8: Stop workbench + delete other GPU models (e.g. Llama)
- [ ] Step 9: Create placeholder URI connection
- [ ] Step 10: Deploy Granite — vLLM, three custom args, Recreate strategy
- [ ] Step 11: Granite status **Ready**
- [ ] Step 12: Install Lightspeed operator
- [ ] Step 13: Create `rhoai-api-keys` secret (YAML)
- [ ] Step 14: Create OLSConfig (operator GUI or YAML)
- [ ] Step 15: OLS status **Ready**
- [ ] Step 16: Test Lightspeed in console

---

## Quick reference

| Item | Value |
|------|-------|
| Project | `ols-backend` |
| Hugging Face model | `ibm-granite/granite-3.0-8b-instruct` |
| PVC / folder | `granite-model-storage` / `granite-model/` |
| Hardware profile | `granite-8b-gpu` (4 CPU, 16–24 GiB, 1 GPU) |
| Custom runtime args | `--enable-auto-tool-choice`, `--tool-call-parser=granite`, `--max-model-len=4096` |
| Deployment strategy | **Recreate** |
| OLS URL | `http://<your-model-name>-predictor.ols-backend.svc.cluster.local:8080/v1` |
| OLSConfig name | `cluster` |
| GPU blocker | `llama-32-3b-instruct` in `my-first-model` |

---

## YAML files

Used only where the GUI has no form:

| File | Step |
|------|------|
| [`rhoai-api-keys-secret.yaml`](rhoai-api-keys-secret.yaml) | Step 13 — OLS credentials secret |
| [`olsconfig-granite-template.yaml`](olsconfig-granite-template.yaml) | Step 14 — OLSConfig (replace `<your-model-name>`) |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Insufficient nvidia.com/gpu` | Delete `llama-32-3b-instruct` in `my-first-model` |
| Multi-Attach error on PVC | Stop workbench before deploy |
| vLLM CrashLoopBackOff | Add all three custom runtime args; confirm `--max-model-len=4096` |
| Model reappears after delete | Disable Argo CD auto-sync on `models` app |
| Lightspeed: LLM is not ready | URL needs `:8080`; model name must match deploy name |
| Lightspeed: prompt too long | Keep `introspectionEnabled: false` for Granite |
