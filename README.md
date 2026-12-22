<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="README.ru.md"><b>Русский</b></a>
</div>

<div align="left">
  ⬅️ Back to <a href="https://github.com/devops-arcgeom/devops-portfolio#track-c"><b>DevOps Portfolio</b></a> &nbsp;·&nbsp; <b>Topic:</b> delivery &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/zero-trust-cicd"><b>zero-trust-cicd</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/gitops-flux-canary"><b>gitops-flux-canary</b></a>
</div>

<div align="center">

# Helm Platform &amp; Library Charts

### Write Once. Harden Everywhere. Ship via OCI.

**Two-tier Helm v3 architecture combining a DRY library chart with domain-layered infrastructure overlays.**

<br />

[![YAML Reduction](https://img.shields.io/badge/DUPLICATED%20YAML-~80%25%20LESS-0F1689?style=for-the-badge&logo=helm&logoColor=white)](#overview)
[![Security](https://img.shields.io/badge/POD%20DEFAULTS-100%25%20RESTRICTED-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#security)
[![Validation](https://img.shields.io/badge/OFFLINE%20LINT-%3C%205S-10B981?style=for-the-badge)](#deploy)
[![ESO](https://img.shields.io/badge/SECRETS-ESO%20V1-466BB0?style=for-the-badge)](#features)

<p>
  <a href="#overview">💎 <b>Overview</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Features</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>How It Works</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Security</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Files</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20LINT%20%26%20RENDER-0066FF?style=for-the-badge" alt="Lint and Render" /></a>
  <a href="charts/app-library/templates/_deployment.yaml"><img src="https://img.shields.io/badge/INSPECT%20LIBRARY%20CHART-181717?style=for-the-badge&logo=helm&logoColor=white" alt="Inspect Library Chart" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ALL%20REPOS-10B981?style=for-the-badge" alt="All Repos" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Overview &amp; Measured Impact

Microservices consume a single versioned **library chart (app-library)** while cluster add-ons live in 4 clean domain folders (**networking, security, delivery, observability**) — fully portable across AWS EKS and on-premises Kubernetes.

| Challenge | Before | **After (Measured Impact)** |
| :--- | :--- | :--- |
| **YAML Copy-Paste** | 20+ repos duplicating templates | **~80% less YAML** — update app-library once |
| **Insecure Defaults** | Containers run as root by mistake | **100% restricted defaults** (non-root, read-only FS) |
| **Slow Validation** | Requires registry access to lint | **&lt; 5s offline lint &amp; render** via local dependency |
| **Deprecated APIs** | Old v1beta1 ExternalSecrets fail | **Stable ESO v1** across every chart |

> 🚀 Topic: **delivery** — zero cloud lock-in, works on AWS EKS and On-Premises Kubernetes.

---

<a id="features"></a>
## ✨ Key Features

<table>
<tr>
<td valign="top" width="50%">

### 🧩 DRY Library Chart
* **1-line templates** in service-app delegating all YAML to app-library
* **Built-in guards** for PriorityClass, ResourceQuota, LimitRange, and PDB
* **HPA &amp; spread constraints** toggleable cleanly per environment

</td>
<td valign="top" width="50%">

### 🔧 Domain Infrastructure Overlays
* **4 clean domains:** networking, security, delivery, and observability
* **Mirror-friendly ingress** clearing pinned digests for proxy registries
* **Canary-ready** Flagger + Istio + VictoriaMetrics SLO toggle

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ How It Works

1. **Maintain shared standards** inside app-library (security context, probes, ESO, PDB, canary).
2. **Compose microservices** with thin values files pointing at app-library.
3. **Lint completely offline** in under 5 seconds during local development or CI.
4. **Publish to OCI &amp; layer overlays** for networking, security, delivery, and observability.

```mermaid
flowchart LR
    LIB["app-library v1.0.0\n(DRY Shared Templates)"] --> APP["service-app\n(1-line includes + values)"]
    PLAT["platform/ Overlays\n(01 Net · 02 Sec · 03 Del · 04 Obs)"] --> K8S["Kubernetes Cluster\n(AWS EKS or On-Prem)"]
    APP --> K8S
```

---

<a id="security"></a>
## 🛡️ Security &amp; Reliability

<table>
<tr>
<td valign="top" width="50%">

### 👤 Non-Root &amp; Read-Only FS
Enforces UID 10001, read-only root filesystem, RuntimeDefault seccomp, and dropped Linux capabilities.

</td>
<td valign="top" width="50%">

### 🧱 Quota &amp; PDB Protection
Production enables PriorityClass, ResourceQuota, LimitRange, and PodDisruptionBudget automatically.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🔐 External Secrets v1
Zero secrets in values files — credentials sync dynamically from ClusterSecretStore.

</td>
<td valign="top" width="50%">

### 🌐 Role-Taint Isolation
Platform overlays pin ingress, monitoring, and apps onto dedicated node pools.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Quick Start

| Step | Action | Expected Time |
| :-: | :--- | :--- |
| **1** | Build local app-library dependency | **&lt; 2s** offline |
| **2** | Run Helm lint &amp; render production YAML | **&lt; 3s** offline |
| **3** | Push versioned chart archive to OCI registry | CI main / tags |

<details>
<summary>📋 <b>View Lint &amp; OCI Publish Commands</b></summary>

```console
helm dependency build charts/service-app
helm lint charts/service-app
helm template platform-app charts/service-app -f charts/service-app/values-prod.yaml
helm package charts/app-library -d /tmp/charts
helm push /tmp/charts/app-library-1.0.0.tgz oci://registry.internal.example.com:8088/charts
```

</details>

---

<a id="files"></a>
## 🏗️ Tech Stack &amp; Key Files

<div align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,docker,grafana" alt="Kubernetes, Docker, Grafana" />
</div>

<br />

| File | Purpose |
| :--- | :--- |
| **[charts/app-library/templates/_deployment.yaml](charts/app-library/templates/_deployment.yaml)** | Hardened Deployment defaults |
| **[charts/app-library/templates/_canary.yaml](charts/app-library/templates/_canary.yaml)** | Flagger Canary + Istio + VictoriaMetrics |
| **[charts/app-library/templates/_resource-isolation.yaml](charts/app-library/templates/_resource-isolation.yaml)** | PriorityClass, Quota, LimitRange &amp; PDB |
| **[charts/service-app/values-prod.yaml](charts/service-app/values-prod.yaml)** | Production override example |
| **[platform/02-security/external-secrets/clustersecretstore.yaml](platform/02-security/external-secrets/clustersecretstore.yaml)** | Vault AppRole ClusterSecretStore (v1) |

<details>
<summary>📂 <b>View Directory Tree</b></summary>

```text
helm-platform-charts/
├── charts/    # app-library (DRY) + service-app (consumer)
├── platform/  # 01-networking, 02-security, 03-delivery, 04-observability
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

</details>

---

<a id="faq"></a>
## ❓ Quick FAQ

<details>
<summary><b>Can service-app validate without internet access?</b></summary>

Yes — it references the local app-library directory, so dependency build, lint, and render finish completely offline.

</details>

<details>
<summary><b>Why clear the image digest in ingress-nginx?</b></summary>

Allowing tag-based pulls lets internal pull-through proxy registries cache and serve images seamlessly.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#track-c">🏠 <b>Back to Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/zero-trust-cicd"><b>zero-trust-cicd</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/gitops-flux-canary"><b>gitops-flux-canary</b></a> &nbsp;·&nbsp;
  <a href="#deploy">quick start</a> &nbsp;·&nbsp;
  <a href="#security">security</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Part of the <a href="https://github.com/devops-arcgeom/devops-portfolio">DevOps Portfolio</a> — Topic: delivery.</b></p>

<p><sub>#Helm &nbsp;·&nbsp; #LibraryChart &nbsp;·&nbsp; #Kubernetes &nbsp;·&nbsp; #OCI &nbsp;·&nbsp; #ExternalSecrets</sub></p>

</div>
