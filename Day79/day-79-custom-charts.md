# Day 79 -- Creating a Custom Helm Chart for AI-BankApp

## Overview
Yesterday I deployed MySQL using a community Helm chart. Today I built a **custom Helm chart** for the AI-BankApp itself, converting the 12 raw YAML files in `k8s/` into one templated, configurable, reusable chart.

The AI-BankApp has three services:
- **BankApp**: the Spring Boot banking application
- **MySQL**: the database
- **Ollama**: the AI chatbot (model: `tinyllama`)

Repo: https://github.com/TrainWithShubham/AI-BankApp-DevOps (branch `feat/gitops`)

**Result:** the whole stack deploys with a single `helm install`, and one boolean (`ollama.enabled=false`) removes the entire AI component.

---

## 1. Mapping the Raw Manifests

| Raw file (`k8s/`) | Purpose | Helm template |
|---|---|---|
| `namespace.yml` | Creates `bankapp` namespace | Replaced by `--create-namespace` |
| `configmap.yml` | MySQL host, port, database, Ollama URL | `templates/configmap.yaml` |
| `secrets.yml` | MySQL credentials (base64) | `templates/secrets.yaml` |
| `pv.yml` | StorageClass (gp3 via EBS CSI) | `templates/storage.yaml` |
| `pvc.yml` | PVCs for MySQL (5Gi) and Ollama (10Gi) | `templates/storage.yaml` |
| `bankapp-deployment.yml` | BankApp with init containers, probes, envFrom | `templates/bankapp-deployment.yaml` |
| `mysql-deployment.yml` | MySQL with volume mount, probes | `templates/mysql-deployment.yaml` |
| `ollama-deployment.yml` | Ollama with postStart model pull, probes | `templates/ollama-deployment.yaml` |
| `service.yml` | ClusterIP services for all 3 components | `templates/services.yaml` |
| `hpa.yml` | HPA for BankApp (2-4 replicas, 70% CPU) | `templates/hpa.yaml` |
| `gateway.yml` | Envoy Gateway + HTTPRoute + TLS | Not converted (optional, `gateway.enabled: false` in values) |
| `cert-manager.yml` | Let's Encrypt ClusterIssuer | Not converted (cluster-level, outside the app chart) |

### Chart structure
```
helm-chart/bankapp/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── _helpers.tpl
    ├── NOTES.txt
    ├── configmap.yaml
    ├── secrets.yaml
    ├── storage.yaml
    ├── bankapp-deployment.yaml
    ├── mysql-deployment.yaml
    ├── ollama-deployment.yaml
    ├── services.yaml
    └── hpa.yaml
```

### Scaffolding
```bash
mkdir helm-chart && cd helm-chart
helm create bankapp
rm -rf bankapp/templates/*.yaml bankapp/templates/tests/
```

📸 **Screenshot: `ls k8s/` and the chart folder structure (`tree bankapp/` or `ls -R bankapp/`)**

![k8s files and chart structure](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/ls%20k8s.png)

---

## 2. Raw Manifest vs Helm Template (Side by Side)

### 2.1 Secret: `k8s/secrets.yml` vs `templates/secrets.yaml`

**Raw manifest** -- credentials are base64-encoded by hand and hardcoded:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: bankapp-secret
  namespace: bankapp
type: Opaque
data:
  MYSQL_ROOT_PASSWORD: VGVzdEAxMjM=   # Test@123
  MYSQL_USER: cm9vdA==                 # root
  MYSQL_PASSWORD: VGVzdEAxMjM=         # Test@123

```

**Helm template** -- credentials come from `values.yaml` and are encoded automatically:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "bankapp.fullname" . }}-secret
  namespace: {{ .Release.Namespace }}
  labels:
    {{- include "bankapp.labels" . | nindent 4 }}
type: Opaque
data:
  MYSQL_ROOT_PASSWORD: {{ .Values.secrets.mysqlRootPassword | b64enc | quote }}
  MYSQL_USER: {{ .Values.secrets.mysqlUser | b64enc | quote }}
  MYSQL_PASSWORD: {{ .Values.secrets.mysqlPassword | b64enc | quote }}
```

**What changed:** no manual base64 encoding, and each environment can override credentials with `--set` or its own values file without editing YAML.

---

### 2.2 ConfigMap: `k8s/configmap.yml` vs `templates/configmap.yaml`

**Raw manifest** -- hostnames and URLs are hardcoded:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bankapp-config
  namespace: bankapp
data:
  MYSQL_HOST: mysql-service
  MYSQL_PORT: "3306"
  MYSQL_DATABASE: bankappdb
  OLLAMA_URL: http://ollama-service:11434
  SERVER_FORWARD_HEADERS_STRATEGY: native

```

**Helm template** -- names are generated from the release, the Ollama URL is auto-built unless overridden:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "bankapp.fullname" . }}-config
  namespace: {{ .Release.Namespace }}
  labels:
    {{- include "bankapp.labels" . | nindent 4 }}
data:
  MYSQL_HOST: {{ include "bankapp.fullname" . }}-mysql
  MYSQL_PORT: "3306"
  MYSQL_DATABASE: {{ .Values.config.mysqlDatabase | quote }}
  OLLAMA_URL: {{ default (printf "http://%s-ollama:11434" (include "bankapp.fullname" .)) .Values.config.ollamaUrl | quote }}
  SERVER_FORWARD_HEADERS_STRATEGY: "native"
```

**What changed:** the service names follow the release name, and `default` means `OLLAMA_URL` only needs setting when pointing at an external Ollama.

---

### 2.3 Deployment: `k8s/bankapp-deployment.yml` vs `templates/bankapp-deployment.yaml`

**Raw manifest:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bankapp
  namespace: bankapp
spec:
  replicas: 4
  selector:
    matchLabels:
      app: bankapp
  template:
    metadata:
      labels:
        app: bankapp
    spec:
      initContainers:
        - name: wait-for-mysql
          image: busybox:1.36
          command: ["/bin/sh", "-c", "until nc -z mysql-service 3306; do sleep 2; done"]
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "64Mi"
              cpu: "100m"
        - name: wait-for-ollama
          image: busybox:1.36
          command: ["/bin/sh", "-c", "until nc -z ollama-service 11434; do sleep 2; done"]
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "64Mi"
              cpu: "100m"
      containers:
        - name: bankapp
          image: trainwithshubham/ai-bankapp-eks:1c7cb0e
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: bankapp-config
            - secretRef:
                name: bankapp-secret
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 30
            failureThreshold: 15
          livenessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 10
            failureThreshold: 5

```

**Helm template (key parts):**
```yaml
spec:
  {{- if not .Values.bankapp.autoscaling.enabled }}
  replicas: {{ .Values.bankapp.replicaCount }}
  {{- end }}
  ...
      initContainers:
        - name: wait-for-mysql
          image: busybox:1.36
          command: ["/bin/sh", "-c", "until nc -z {{ include "bankapp.fullname" . }}-mysql 3306; do sleep 2; done"]
        {{- if .Values.ollama.enabled }}
        - name: wait-for-ollama
          image: busybox:1.36
          command: ["/bin/sh", "-c", "until nc -z {{ include "bankapp.fullname" . }}-ollama 11434; do sleep 2; done"]
        {{- end }}
      containers:
        - name: bankapp
          image: "{{ .Values.bankapp.image.repository }}:{{ .Values.bankapp.image.tag }}"
          {{- with .Values.bankapp.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
```

**What changed:**
- Image, tag, pull policy and resources are values
- `replicas` is omitted when the HPA is enabled, so Helm upgrades don't reset what the autoscaler chose
- The Ollama init container only exists when Ollama is enabled
- The init containers and probes from the original manifest are preserved

---

## 3. Complete `values.yaml` With Explanations

```yaml
# BankApp configuration
bankapp:
  replicaCount: 4
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "latest"
    pullPolicy: Always
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "500m"
  service:
    type: ClusterIP
    port: 8080
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 4
    targetCPUUtilization: 70

# MySQL configuration
mysql:
  enabled: true
  image:
    repository: mysql
    tag: "8.0"
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "500m"
  persistence:
    size: 5Gi
    storageClass: gp3

# Ollama AI configuration
ollama:
  enabled: true
  image:
    repository: ollama/ollama
    tag: "latest"
  model: tinyllama
  resources:
    requests:
      memory: "2Gi"
      cpu: "900m"
    limits:
      memory: "2.5Gi"
      cpu: "1500m"
  persistence:
    size: 10Gi
    storageClass: gp3

# Shared configuration
config:
  mysqlDatabase: bankappdb
  ollamaUrl: ""  # Auto-generated from service name if empty

# Secrets
secrets:
  mysqlRootPassword: Test@123
  mysqlUser: root
  mysqlPassword: Test@123

# Storage
storageClass:
  create: true
  name: gp3
  provisioner: ebs.csi.aws.com

# Gateway (optional -- for EKS with Envoy Gateway)
gateway:
  enabled: false
  hostname: ""
  tls:
    enabled: false
```

### What each section does

| Key | Explanation |
|---|---|
| `bankapp.replicaCount` | Replica count, only used when autoscaling is disabled |
| `bankapp.image.*` | Image repository, tag and pull policy. Override the tag per release (for example a commit SHA). |
| `bankapp.resources` | CPU and memory requests/limits, injected with `toYaml` |
| `bankapp.service.*` | Service type and port for the BankApp |
| `bankapp.autoscaling.*` | Turns the HPA on or off and sets min/max replicas and the CPU target |
| `mysql.enabled` | Switch for the MySQL Deployment, Service and PVC |
| `mysql.image.*` | MySQL image and version |
| `mysql.persistence.*` | PVC size and which StorageClass it uses |
| `ollama.enabled` | Switch for the Ollama Deployment, Service, PVC and BankApp's init container for it |
| `ollama.model` | Model pulled in the `postStart` hook and checked in the readiness probe |
| `config.mysqlDatabase` | Database name used by MySQL and the app |
| `config.ollamaUrl` | Leave empty to use the in-chart Ollama; set to point at an external one |
| `secrets.*` | Database credentials, base64-encoded by the template |
| `storageClass.*` | Whether the chart creates a StorageClass, plus its name and provisioner |
| `gateway.*` | Reserved for an optional Envoy Gateway setup (disabled) |

> Note: plain-text credentials in `values.yaml` are acceptable for a learning lab. In production, use a secret manager (External Secrets, Sealed Secrets) or pass secrets at install time.

---

## 4. Go Template Syntax Cheat Sheet

| Syntax | What it does | Example from this chart |
|---|---|---|
| `{{ .Values.x.y }}` | Reads a value from `values.yaml` | `{{ .Values.ollama.model }}` |
| `{{ .Release.Name }}` / `.Release.Namespace` | Built-in release info | `namespace: {{ .Release.Namespace }}` |
| `{{- ... }}` / `{{ ... -}}` | Trims whitespace before / after the action | `{{- if .Values.mysql.enabled }}` |
| `if` / `else` / `end` | Conditional blocks | `{{- if .Values.ollama.enabled }} ... {{- end }}` |
| `not` | Negates a condition | `{{- if not .Values.bankapp.autoscaling.enabled }}` |
| `with` | Runs a block only if the value is set, and changes the scope (`.`) to it | `{{- with .Values.mysql.resources }} ... {{- end }}` |
| `range` | Loops over a list or map | See example below |
| `include` | Calls a named helper and returns a string (pipeable) | `{{ include "bankapp.fullname" . }}` |
| `toYaml` | Converts a values object back to YAML | `{{- toYaml . \| nindent 12 }}` |
| `nindent N` | Adds a newline, then indents every line by N spaces | `{{- include "bankapp.labels" . \| nindent 4 }}` |
| `b64enc` | Base64-encodes a string | `{{ .Values.secrets.mysqlPassword \| b64enc }}` |
| `quote` | Wraps the value in double quotes | `{{ .Values.config.mysqlDatabase \| quote }}` |
| `default A B` | Uses B if set, otherwise A | `default (printf ...) .Values.config.ollamaUrl` |
| `printf` | Formats a string | `printf "http://%s-ollama:11434" (include "bankapp.fullname" .)` |

**`range` example** (not used in this chart, but common):
```yaml
env:
{{- range $key, $value := .Values.extraEnv }}
  - name: {{ $key }}
    value: {{ $value | quote }}
{{- end }}
```

**`include` vs `template`:** `include` returns a string, so it can be piped (`| nindent 4`). `template` writes directly to the output and cannot be piped.

---

## 5. Validation

### 5.1 `helm lint`
```bash
helm lint bankapp/
```
```
# Paste the output here
```

📸 **Screenshot: `helm lint` passing**

![helm lint output](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/Helm%20lint.png)

### 5.2 `helm template`
```bash
helm template my-bankapp bankapp/
```
```yaml
# Source: bankapp/templates/secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-bankapp-secret
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
type: Opaque
data:
  MYSQL_ROOT_PASSWORD: "VGVzdEAxMjM="
  MYSQL_USER: "cm9vdA=="
  MYSQL_PASSWORD: "VGVzdEAxMjM="
---
# Source: bankapp/templates/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-bankapp-config
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
data:
  MYSQL_HOST: my-bankapp-mysql
  MYSQL_PORT: "3306"
  MYSQL_DATABASE: "bankappdb"
  OLLAMA_URL: "http://my-bankapp-ollama:11434"
  SERVER_FORWARD_HEADERS_STRATEGY: "native"
---
# Source: bankapp/templates/storage.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true

---
# Source: bankapp/templates/storage.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-bankapp-mysql-pvc
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
spec:
  storageClassName: gp3
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi

---
# Source: bankapp/templates/storage.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-bankapp-ollama-pvc
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
spec:
  storageClassName: gp3
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
# Source: bankapp/templates/services.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-bankapp-mysql
  namespace: default
spec:
  selector:
    app: my-bankapp-mysql
  ports:
    - port: 3306

---
# Source: bankapp/templates/services.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-bankapp-ollama
  namespace: default
spec:
  selector:
    app: my-bankapp-ollama
  ports:
    - port: 11434

---
# Source: bankapp/templates/services.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-bankapp-service
  namespace: default
spec:
  type: ClusterIP
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600
  selector:
    app: my-bankapp
  ports:
    - port: 8080
      targetPort: 8080
---
# Source: bankapp/templates/bankapp-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-bankapp
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
spec:
  selector:
    matchLabels:
      app: my-bankapp
  template:
    metadata:
      labels:
        app: my-bankapp
    spec:
      initContainers:
        - name: wait-for-mysql
          image: busybox:1.36
          command: ["/bin/sh", "-c", "until nc -z my-bankapp-mysql 3306; do sleep 2; done"]
          resources:
            requests: { memory: "32Mi", cpu: "50m" }
            limits: { memory: "64Mi", cpu: "100m" }
        - name: wait-for-ollama
          image: busybox:1.36
          command: ["/bin/sh", "-c", "until nc -z my-bankapp-ollama 11434; do sleep 2; done"]
          resources:
            requests: { memory: "32Mi", cpu: "50m" }
            limits: { memory: "64Mi", cpu: "100m" }
      containers:
        - name: bankapp
          image: "trainwithshubham/ai-bankapp-eks:latest"
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: my-bankapp-config
            - secretRef:
                name: my-bankapp-secret
          resources:
            limits:
              cpu: 500m
              memory: 512Mi
            requests:
              cpu: 250m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 30
            failureThreshold: 15
          livenessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 10
            failureThreshold: 5
---
# Source: bankapp/templates/mysql-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-bankapp-mysql
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
spec:
  selector:
    matchLabels:
      app: my-bankapp-mysql
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: my-bankapp-mysql
    spec:
      containers:
        - name: mysql
          image: "mysql:8.0"
          ports:
            - containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: my-bankapp-secret
                  key: MYSQL_ROOT_PASSWORD
            - name: MYSQL_DATABASE
              valueFrom:
                configMapKeyRef:
                  name: my-bankapp-config
                  key: MYSQL_DATABASE
          resources:
            limits:
              cpu: 500m
              memory: 512Mi
            requests:
              cpu: 250m
              memory: 256Mi
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
          readinessProbe:
            exec:
              command: ["mysqladmin", "ping", "-h", "localhost"]
            initialDelaySeconds: 15
            failureThreshold: 10
          livenessProbe:
            exec:
              command: ["mysqladmin", "ping", "-h", "localhost"]
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 5
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: my-bankapp-mysql-pvc
---
# Source: bankapp/templates/ollama-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-bankapp-ollama
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
spec:
  selector:
    matchLabels:
      app: my-bankapp-ollama
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: my-bankapp-ollama
    spec:
      containers:
        - name: ollama
          image: "ollama/ollama:latest"
          ports:
            - containerPort: 11434
          resources:
            limits:
              cpu: 1500m
              memory: 2.5Gi
            requests:
              cpu: 900m
              memory: 2Gi
          volumeMounts:
            - name: ollama-storage
              mountPath: /root/.ollama
          lifecycle:
            postStart:
              exec:
                command:
                  - /bin/sh
                  - -c
                  - |
                    until ollama list > /dev/null 2>&1; do sleep 2; done
                    ollama pull tinyllama
          readinessProbe:
            exec:
              command: ["/bin/sh", "-c", "ollama list | grep -q tinyllama"]
            initialDelaySeconds: 30
            failureThreshold: 30
          livenessProbe:
            httpGet:
              path: /
              port: 11434
            initialDelaySeconds: 60
            periodSeconds: 10
            failureThreshold: 5
      volumes:
        - name: ollama-storage
          persistentVolumeClaim:
            claimName: my-bankapp-ollama-pvc
---
# Source: bankapp/templates/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-bankapp-hpa
  namespace: default
  labels:
    helm.sh/chart: bankapp-0.1.0
    app.kubernetes.io/name: bankapp
    app.kubernetes.io/instance: my-bankapp
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-bankapp
  minReplicas: 2
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60

```

📸 **Screenshot: rendered output of `helm template`**

![helm template output](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/Helm%20templates.png)

### 5.3 Template with overrides
```bash
helm template my-bankapp bankapp/ \
  --set bankapp.image.tag=abc1234 \
  --set bankapp.replicaCount=2 \
  --set ollama.enabled=false
```

Observations:
- Image becomes `trainwithshubham/ai-bankapp-eks:abc1234`
- No Ollama resources are rendered
- `replicas` still doesn't appear, because autoscaling is enabled and the HPA owns the replica count

📸 **Screenshot: template with overrides**

![helm template with overrides](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/Helm%20templates%20with%20overrides.png)

### 5.4 Dry run
```bash
helm install my-bankapp bankapp/ --dry-run --debug -n bankapp --create-namespace
```

📸 **Screenshot: dry run output**

![helm dry run](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/Helm%20dry%20run.png)

---

## 6. Deploying on Kind

### 6.1 Cluster ready
```bash
kind get clusters
kubectl get nodes
```

📸 **Screenshot: Kind cluster and node `Ready`**

![kind cluster](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/kind%20get%20clusters.png)

### 6.2 Install
Kind has its own StorageClass (`standard`), so I skipped creating `gp3` and pointed both PVCs at `standard`:
```bash
helm install my-bankapp bankapp/ \
  -n bankapp --create-namespace \
  --set storageClass.create=false \
  --set mysql.persistence.storageClass=standard \
  --set ollama.persistence.storageClass=standard
```

📸 **Screenshot: `helm install` with `STATUS: deployed` and the NOTES output**

![helm install](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/helm%20install.png)

### 6.3 Verify resources
```bash
helm list -n bankapp
kubectl get all -n bankapp
kubectl get pvc -n bankapp
kubectl get configmap,secret -n bankapp
```

📸 **Screenshot: `helm list` and `kubectl get all`**

![kubectl get all](./screenshots/08-kubectl-get-all.png)

📸 **Screenshot: PVCs, ConfigMap and Secret**

![pvc configmap secret](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/kubectl%20get%20all.png)

### 6.4 Pods starting up
```bash
kubectl get pods -n bankapp -w
```
Startup order observed:
1. MySQL becomes ready
2. Ollama starts and pulls the `tinyllama` model (the slowest step)
3. BankApp pods wait in `Init` until MySQL and Ollama accept connections, then start

📸 **Screenshot: all pods `Running` and `READY`**

![pods running](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/kubectl%20get%20pods%20.png)

### 6.5 Access the app
```bash
kubectl port-forward svc/my-bankapp-service -n bankapp 8080:8080
```
Open `http://localhost:8080`.

> The Service is named `my-bankapp-service`, not `my-bankapp-bankapp-service`. The default `fullname` helper skips repeating the chart name when the release name already contains it.

📸 **Screenshot: AI-BankApp Dashboard page running via Helm on Kind**

![bankapp Dashboard page](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/AI-Bankapp-Dashborad.png)

---

## 7. How `ollama.enabled=false` Removes Everything Related to Ollama

One boolean is checked in several templates:

| Template | What the `if .Values.ollama.enabled` guard controls |
|---|---|
| `ollama-deployment.yaml` | The whole Ollama Deployment |
| `services.yaml` | The `-ollama` Service |
| `storage.yaml` | The `-ollama-pvc` PersistentVolumeClaim |
| `bankapp-deployment.yaml` | The `wait-for-ollama` init container on BankApp |

Resource count comparison (`helm template ... | grep '^kind:' | sort | uniq -c`):

| Kind | Default | `ollama.enabled=false` |
|---|---|---|
| ConfigMap | 1 | 1 |
| Secret | 1 | 1 |
| StorageClass | 1 | 1 |
| PersistentVolumeClaim | 2 | 1 |
| Deployment | 3 | 2 |
| Service | 3 | 2 |
| HorizontalPodAutoscaler | 1 | 1 |

```bash
helm template my-bankapp bankapp/ | grep '^kind:' | sort | uniq -c
helm template my-bankapp bankapp/ --set ollama.enabled=false | grep '^kind:' | sort | uniq -c
```

📸 **Screenshot: both commands side by side showing the difference**

![ollama disabled comparison](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/ollama%20Disable%20comparison.png)

---

## 8. Problems I Hit and How I Fixed Them

| Problem | Cause | Fix |
|---|---|---|
| `helm lint` failed: `nil pointer evaluating interface {}.enabled` in `NOTES.txt` | The generated `NOTES.txt` referenced values like `.Values.httpRoute.enabled` that my custom `values.yaml` doesn't define | Rewrote `NOTES.txt` to use only my own values |
| Invalid YAML from stray characters (`[O`, `[I`) in the copied snippets | Copy/paste artifacts in the `tls:` block of `values.yaml` and the MySQL PVC `namespace:` line | Removed the stray characters |
| Service name in the task (`my-bankapp-bankapp-service`) didn't exist | The `fullname` helper doesn't repeat the chart name when the release name contains it | Used `my-bankapp-service` |

## 9. Improvement Ideas
- Wrap the BankApp `wait-for-mysql` init container in `if .Values.mysql.enabled`, so the chart works with an external database
- Add the `mysql.enabled` guard to the MySQL Service (done in my `services.yaml`)
- Move credentials out of `values.yaml` into a secret manager
- Add `gateway.yaml` and `cert-manager` templates behind `gateway.enabled`

---

## 10. Clean Up
```bash
helm uninstall my-bankapp -n bankapp
kubectl get all,pvc -n bankapp
```

📸 **Screenshot: release uninstalled and namespace empty**

![uninstall](https://github.com/Workwithaditya01/90DaysOfDevOps/blob/4f1cff24e3e2c6cb26e0901442ead5b3e01c78c9/Day79/Screenshots/Helm%20uninstall.png)

---

## Key Takeaways
- **12 raw YAML files became 1 chart and 1 command**: configurable, versionable and rollback-safe
- `values.yaml` is the single place to change image tags, sizes, credentials and component switches
- `helm lint` and `helm template` catch most mistakes before anything touches the cluster
- Conditional blocks (`if .Values.x.enabled`) turn whole components on or off
- Shared helpers (`bankapp.fullname`, `bankapp.labels`) keep names and selectors consistent across templates

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`
