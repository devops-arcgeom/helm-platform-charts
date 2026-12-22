<div align="right">
  🌍 <a href="README.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

<div align="left">
  ⬅️ Назад к <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-c"><b>DevOps-портфолио</b></a> &nbsp;·&nbsp; <b>Тег:</b> delivery &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/zero-trust-cicd/blob/main/README.ru.md"><b>zero-trust-cicd</b></a> &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/gitops-flux-canary/blob/main/README.ru.md"><b>gitops-flux-canary</b></a>
</div>

<div align="center">

# Helm Library и платформенные чарты

### Пиши один раз. Защищай везде. Поставляй через OCI.

**Двухуровневая архитектура Helm v3: DRY library-чарт для сервисов и доменные оверлеи для инфраструктуры.**

<br />

[![YAML Reduction](https://img.shields.io/badge/ДУБЛИ%20YAML-~80%25%20МЕНЬШЕ-0F1689?style=for-the-badge&logo=helm&logoColor=white)](#overview)
[![Security](https://img.shields.io/badge/ДЕФОЛТЫ%20ПОДОВ-100%25%20RESTRICTED-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#security)
[![Validation](https://img.shields.io/badge/ОФЛАЙН%20ЛИНТ-%3C%205С-10B981?style=for-the-badge)](#deploy)
[![ESO](https://img.shields.io/badge/СЕКРЕТЫ-ESO%20V1-466BB0?style=for-the-badge)](#features)

<p>
  <a href="#overview">💎 <b>Обзор</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Возможности</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>Как работает</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Безопасность</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Запуск</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Файлы</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20ЛИНТ%20И%20РЕНДЕР-0066FF?style=for-the-badge" alt="Линт и рендер" /></a>
  <a href="charts/app-library/templates/_deployment.yaml"><img src="https://img.shields.io/badge/СМОТРЕТЬ%20LIBRARY%20ЧАРТ-181717?style=for-the-badge&logo=helm&logoColor=white" alt="Смотреть library чарт" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ВСЕ%20РЕПО-10B981?style=for-the-badge" alt="Все репо" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Обзор и измеримый эффект

Микросервисы используют единый версионированный **library-чарт (app-library)**, а аддоны разложены по 4 доменным папкам (**networking, security, delivery, observability**) — решение одинаково работает на AWS EKS и on-premises Kubernetes.

| Задача | Было | **Стало (измеримый эффект)** |
| :--- | :--- | :--- |
| **Копипаст YAML** | 20+ репо с дублями шаблонов | **~80% меньше YAML** — правка в одном app-library |
| **Небезопасные дефолты** | Контейнеры запускаются от root | **100% restricted-дефолты** (non-root, read-only FS) |
| **Медленная проверка** | Нужен доступ к registry | **&lt; 5с офлайн-линт и рендер** через локальную зависимость |
| **Устаревшие API** | Старые v1beta1 ExternalSecrets | **Стабильный ESO v1** во всех чартах |

> 🚀 Тег: **delivery** — без привязки к облаку, работает на AWS EKS и On-Premises.

---

<a id="features"></a>
## ✨ Ключевые возможности

<table>
<tr>
<td valign="top" width="50%">

### 🧩 DRY Library-чарт
* **Однострочные шаблоны** в service-app делегируют всю генерацию в app-library
* **Встроенные защиты:** PriorityClass, ResourceQuota, LimitRange и PDB
* **HPA и spread constraints** включаются флагом под нужное окружение

</td>
<td valign="top" width="50%">

### 🔧 Доменные оверлеи
* **4 чистых домена:** networking, security, delivery и observability
* **Готовность к зеркалам:** сброс digest для прокси-registry
* **Поддержка Canary:** встроенный шаблон Flagger + Istio + VictoriaMetrics

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ Как это работает

1. **Единые стандарты** поддерживаются в app-library (securityContext, пробы, ESO, PDB, canary).
2. **Микросервисы** собираются из коротких values-файлов поверх app-library.
3. **Проверка офлайн** занимает менее 5 секунд локально и в CI.
4. **Публикация в OCI** поставляет чарты вместе с доменными оверлеями platform/.

```mermaid
flowchart LR
    LIB["app-library v1.0.0\n(Общие DRY-шаблоны)"] --> APP["service-app\n(1 строка + values)"]
    PLAT["platform/ оверлеи\n(01 Net · 02 Sec · 03 Del · 04 Obs)"] --> K8S["Kubernetes-кластер\n(AWS EKS или On-Prem)"]
    APP --> K8S
```

---

<a id="security"></a>
## 🛡️ Безопасность и надёжность

<table>
<tr>
<td valign="top" width="50%">

### 👤 Non-Root и Read-Only FS
UID 10001, read-only корневая ФС, RuntimeDefault seccomp и сброс Linux capabilities.

</td>
<td valign="top" width="50%">

### 🧱 Квоты и PDB
В production автоматически включаются PriorityClass, ResourceQuota, LimitRange и PDB.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🔐 External Secrets v1
Ноль секретов в values — доступы приходят динамически из ClusterSecretStore.

</td>
<td valign="top" width="50%">

### 🌐 Ролевая изоляция
Оверлеи фиксируют ingress, мониторинг и приложения на выделенных пулах нод.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Быстрый старт

| Шаг | Действие | Время |
| :-: | :--- | :--- |
| **1** | Собрать локальную зависимость app-library | **&lt; 2с** офлайн |
| **2** | Выполнить lint и рендер production-манифестов | **&lt; 3с** офлайн |
| **3** | Отправить версионированный архив в OCI registry | CI main / tags |

<details>
<summary>📋 <b>Показать команды проверки и публикации</b></summary>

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
## 🏗️ Стек и ключевые файлы

<div align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,docker,grafana" alt="Kubernetes, Docker, Grafana" />
</div>

<br />

| Файл | Назначение |
| :--- | :--- |
| **[charts/app-library/templates/_deployment.yaml](charts/app-library/templates/_deployment.yaml)** | Защищённые дефолты Deployment |
| **[charts/app-library/templates/_canary.yaml](charts/app-library/templates/_canary.yaml)** | Flagger Canary + Istio + VictoriaMetrics |
| **[charts/app-library/templates/_resource-isolation.yaml](charts/app-library/templates/_resource-isolation.yaml)** | PriorityClass, Quota, LimitRange и PDB |
| **[charts/service-app/values-prod.yaml](charts/service-app/values-prod.yaml)** | Пример production-конфигурации |
| **[platform/02-security/external-secrets/clustersecretstore.yaml](platform/02-security/external-secrets/clustersecretstore.yaml)** | Vault AppRole ClusterSecretStore (v1) |

<details>
<summary>📂 <b>Показать дерево файлов</b></summary>

```text
helm-platform-charts/
├── charts/    # app-library (DRY) + service-app (потребитель)
├── platform/  # 01-networking, 02-security, 03-delivery, 04-observability
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

</details>

---

<a id="faq"></a>
## ❓ Частые вопросы

<details>
<summary><b>Можно ли проверять service-app без интернета?</b></summary>

Да — он ссылается на локальный каталог app-library, поэтому сборка зависимостей, lint и рендер работают полностью офлайн.

</details>

<details>
<summary><b>Зачем убирать digest образа в ingress-nginx?</b></summary>

Загрузка по тегу позволяет внутренним прокси-registry корректно кэшировать и раздавать образ.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-c">🏠 <b>Назад к портфолио</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/zero-trust-cicd/blob/main/README.ru.md"><b>zero-trust-cicd</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/gitops-flux-canary/blob/main/README.ru.md"><b>gitops-flux-canary</b></a> &nbsp;·&nbsp;
  <a href="#deploy">запуск</a> &nbsp;·&nbsp;
  <a href="#security">безопасность</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Часть <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md">DevOps-портфолио</a> — Тег: delivery.</b></p>

<p><sub>#Helm &nbsp;·&nbsp; #LibraryChart &nbsp;·&nbsp; #Kubernetes &nbsp;·&nbsp; #OCI &nbsp;·&nbsp; #ExternalSecrets</sub></p>

</div>
