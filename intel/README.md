# Intel GPU Observability en Kubernetes

Stack de monitorización de iGPU Intel en un clúster Kubernetes single-node con Prometheus y Grafana.

**Hardware de referencia:** Intel Core Ultra 7 255U (Arrow Lake) con iGPU Intel Arc 115U  
**OS:** Ubuntu 24.04 (Noble)  
**Kubernetes:** MicroK8s

---

## Arquitectura

```
iGPU Intel (/dev/dri/renderD128)
    │
    ▼
Intel GPU Device Plugin          ← expone gpu.intel.com/i915 como recurso K8s
    │
    ▼
intel-gpu-exporter (DaemonSet)   ← lee métricas via intel_gpu_top, expone /metrics en :8080
    │
    ▼
Prometheus (ServiceMonitor)      ← scraping cada 15s
    │
    ▼
Grafana (Dashboard ID 23251)     ← visualización
```

---

## Requisitos previos

- Ubuntu 24.04 instalado y actualizado
- Usuario con `sudo`
- Conexión a internet

Verificar que la iGPU está presente:

```bash
ls /dev/dri/
# Debe aparecer renderD128

lsmod | grep -E "i915|xe"
# Debe aparecer al menos uno de los dos
```

---

## Paso 1 — Instalar MicroK8s

MicroK8s corre Kubernetes directamente sobre el host, lo que permite acceso real a `/dev/dri`.
No usar Kind ni Minikube para este caso — corren K8s dentro de Docker y no pueden acceder al hardware.

```bash
sudo snap install microk8s --classic
sudo microk8s status --wait-ready
```

Añadir el usuario al grupo y configurar kubectl:

```bash
sudo usermod -a -G microk8s $USER
sudo mkdir -p ~/.kube
sudo chown -R $USER ~/.kube
newgrp microk8s

microk8s config > ~/.kube/config
kubectl get nodes
```

El nodo debe aparecer en estado `Ready`.

Habilitar addons necesarios:

```bash
microk8s enable dns storage helm3 rbac
```

---

## Paso 2 — Intel GPU Device Plugin

Expone la iGPU Intel como recurso nativo de Kubernetes (`gpu.intel.com/i915`).

```bash
kubectl apply -f \
  https://raw.githubusercontent.com/intel/intel-device-plugins-for-kubernetes/v0.34.1/deployments/gpu_plugin/base/intel-gpu-plugin.yaml
```

Verificar que el plugin está corriendo y el recurso registrado:

```bash
kubectl get pods -A | grep intel
kubectl describe node | grep -i gpu
# Debe aparecer: gpu.intel.com/i915: 1
```

> **Nota:** En sistemas con driver `xe` (Arrow Lake y posteriores), el recurso se registra igualmente como `gpu.intel.com/i915`.

---

## Paso 3 — kube-prometheus-stack

Instala Prometheus, Grafana y AlertManager con un solo comando Helm.

```bash
microk8s helm3 repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
microk8s helm3 repo update

kubectl create namespace monitoring

microk8s helm3 install kube-prom-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=admin123 \
  --set grafana.sidecar.skipTlsVerify=true
```

> **¿Por qué `skipTlsVerify=true`?:** La imagen del sidecar de Grafana 12.4.x usa Python 3.14, que es más estricto validando certificados SSL. Los certificados CA que genera MicroK8s no incluyen la extensión `keyUsage` requerida por Python 3.14, lo que provoca un `CrashLoopBackOff` en el pod de Grafana. Este flag resuelve la incompatibilidad y es necesario en cualquier instalación con esta combinación de versiones.

Verificar que todos los pods están en Running:

```bash
kubectl get pods -n monitoring
```

Resultado esperado:

```
alertmanager-kube-prom-stack-...-0        2/2     Running   0
kube-prom-stack-grafana-...               3/3     Running   0
kube-prom-stack-kube-prome-operator-...   1/1     Running   0
kube-prom-stack-kube-state-metrics-...    1/1     Running   0
kube-prom-stack-prometheus-node-...       1/1     Running   0
prometheus-kube-prom-stack-...-0          2/2     Running   0
```

---

## Paso 4 — xpu-smi (herramienta de diagnóstico, opcional)

Herramienta de Intel para inspeccionar la GPU desde el host. Útil para diagnóstico pero **no** se usa en el pipeline de monitorización — en iGPUs integradas solo lee la frecuencia, el resto de métricas son N/A.

```bash
wget -qO - https://repositories.intel.com/gpu/intel-graphics.key | \
  sudo gpg --dearmor -o /usr/share/keyrings/intel-graphics.gpg

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/intel-graphics.gpg] \
  https://repositories.intel.com/gpu/ubuntu noble unified" | \
  sudo tee /etc/apt/sources.list.d/intel-gpu-noble.list

sudo apt update && sudo apt install -y xpu-smi

xpu-smi discovery
```

---

## Paso 5 — intel-gpu-exporter

> ⚠️ **Aviso:** El repositorio original ([onedr0p/intel-gpu-exporter](https://github.com/onedr0p/intel-gpu-exporter))
> está abandonado desde el 30 de mayo de 2025. No existe un exporter oficial de Prometheus para iGPUs Intel.
> Se usa esta imagen mientras no haya alternativa mejor — considerar hacer un fork o reemplazarlo
> por un exporter propio basado en `intel_gpu_top -J`.

Exporter de Prometheus basado en `intel_gpu_top`. Funciona correctamente con iGPUs integradas Intel y expone métricas reales de uso, frecuencia y potencia.

- **Repo:** https://github.com/onedr0p/intel-gpu-exporter
- **Imagen:** `ghcr.io/onedr0p/intel-gpu-exporter:rolling`
- **Puerto:** 8080

Crear el fichero de manifiestos:

```bash
mkdir -p ~/intel-gpu-observability

cat <<'EOF' > ~/intel-gpu-observability/intel-gpu-exporter.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: intel-gpu-exporter
  namespace: monitoring
  labels:
    app.kubernetes.io/name: intel-gpu-exporter
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: intel-gpu-exporter
  template:
    metadata:
      labels:
        app.kubernetes.io/name: intel-gpu-exporter
    spec:
      containers:
      - name: intel-gpu-exporter
        image: ghcr.io/onedr0p/intel-gpu-exporter:rolling
        ports:
        - containerPort: 8080
          name: metrics
        securityContext:
          privileged: true
        volumeMounts:
        - name: dev-dri
          mountPath: /dev/dri
        resources:
          limits:
            gpu.intel.com/i915: 1
      volumes:
      - name: dev-dri
        hostPath:
          path: /dev/dri
---
apiVersion: v1
kind: Service
metadata:
  name: intel-gpu-exporter
  namespace: monitoring
  labels:
    app.kubernetes.io/name: intel-gpu-exporter
spec:
  selector:
    app.kubernetes.io/name: intel-gpu-exporter
  ports:
  - name: metrics
    port: 8080
    targetPort: metrics
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: intel-gpu-exporter
  namespace: monitoring
  labels:
    release: kube-prom-stack
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: intel-gpu-exporter
  endpoints:
  - port: metrics
    interval: 15s
    relabelings:
    - action: replace
      replacement: intel-gpu
      targetLabel: job
EOF
```

Aplicar:

```bash
kubectl apply -f ~/intel-gpu-observability/intel-gpu-exporter.yaml
```

Verificar que el pod está corriendo y leyendo métricas:

```bash
kubectl get pods -n monitoring | grep intel
kubectl logs -n monitoring -l app.kubernetes.io/name=intel-gpu-exporter --tail=5
# Debe aparecer: Started intel_gpu_top -J -s 10000
```

Verificar que el endpoint responde:

```bash
POD_IP=$(kubectl get pod -n monitoring \
  -l app.kubernetes.io/name=intel-gpu-exporter \
  -o jsonpath='{.items[0].status.podIP}')
curl http://$POD_IP:8080/metrics | grep igpu
```

Debe devolver métricas como:

```
igpu_engines_render_3d_0_busy 5.2
igpu_frequency_actual 400.0
igpu_power_package 6.5
igpu_rc6 72.0
```

> **Nota sobre el puerto:** La imagen usa el puerto 8080, no el 9101 que aparece en algunos ejemplos de la comunidad.

---

## Paso 6 — Acceder a los servicios

Los servicios no están expuestos externamente por defecto. Usar port-forward para acceder desde el navegador.

**Grafana** — http://localhost:3000 — usuario: `admin` / contraseña: `admin123`

```bash
kubectl port-forward service/kube-prom-stack-grafana 3000:80 -n monitoring
```

**Prometheus** — http://localhost:9090

```bash
kubectl port-forward service/kube-prom-stack-kube-prome-prometheus 9090:9090 -n monitoring
```

---

## Paso 7 — Dashboard de Grafana

1. Abrir Grafana en http://localhost:3000
2. Ir a **Dashboards → Import**
3. Introducir el ID **23251** y pulsar Load
4. Seleccionar Prometheus como datasource
5. Importar

El dashboard muestra frecuencias, uso de motores (Render/3D, Video, Blitter) y potencia de la iGPU en tiempo real.

> Si el dashboard muestra "No data" tras importar,
> esperar 30 segundos y refrescar — Prometheus necesita
> completar al menos un ciclo de scraping.

---

## Métricas disponibles

| Métrica                             | Descripción                         |
| ----------------------------------- | ----------------------------------- |
| `igpu_frequency_actual`             | Frecuencia real de la GPU (MHz)     |
| `igpu_frequency_requested`          | Frecuencia solicitada (MHz)         |
| `igpu_engines_render_3d_0_busy`     | Uso del motor Render/3D (%)         |
| `igpu_engines_blitter_0_busy`       | Uso del motor Blitter (%)           |
| `igpu_engines_video_0_busy`         | Uso del motor Video (%)             |
| `igpu_engines_video_enhance_0_busy` | Uso del motor VideoEnhance (%)      |
| `igpu_power_gpu`                    | Potencia consumida por la GPU (W)   |
| `igpu_power_package`                | Potencia total del paquete (W)      |
| `igpu_rc6`                          | Tiempo en estado de reposo RC6 (%)  |
| `igpu_interrupts`                   | Interrupciones por segundo          |
| `igpu_imc_bandwidth_reads`          | Ancho de banda de lectura (MiB/s)   |
| `igpu_imc_bandwidth_writes`         | Ancho de banda de escritura (MiB/s) |

---

## Verificación rápida del stack completo

```bash
# Todos los pods en Running
kubectl get pods -n monitoring

# Métricas de GPU en Prometheus
# Abrir http://localhost:9090 y ejecutar: igpu_frequency_actual
# Debe devolver un valor con label job="intel-gpu"

# Logs del exporter sin errores
kubectl logs -n monitoring -l app.kubernetes.io/name=intel-gpu-exporter --tail=10
```

---

## Problemas conocidos

**Grafana en CrashLoopBackOff al instalar**  
Causa: incompatibilidad entre Python 3.14 (sidecar) y los certificados CA de MicroK8s.  
Solución: `--set grafana.sidecar.skipTlsVerify=true` en el install/upgrade de Helm. Ya incluido en el Paso 3.

**xpu-smi muestra N/A en casi todas las métricas**  
Normal en iGPUs integradas. xpu-smi está diseñado para GPUs discretas Intel Arc y tarjetas de datacenter. Usar `intel_gpu_top` o el exporter del Paso 5 para métricas reales.

**Dashboard 23251 muestra "No data"**  
Verificar que el label `job` en Prometheus es `intel-gpu`. Ejecutar `igpu_frequency_actual` en http://localhost:9090 y confirmar el label. El relabeling del ServiceMonitor del Paso 5 se encarga de esto automáticamente.

---

## Referencias

- [Intel GPU Device Plugin](https://github.com/intel/intel-device-plugins-for-kubernetes)
- [intel-gpu-exporter](https://github.com/onedr0p/intel-gpu-exporter)
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [Dashboard Grafana 23251](https://grafana.com/grafana/dashboards/23251)
- [Intel XPU Manager](https://github.com/intel/xpumanager)

## Limpiar el clúster

Para eliminar todos los recursos creados manteniendo MicroK8s instalado:

```bash
# Eliminar el exporter
kubectl delete -f ~/intel-gpu-observability/intel-gpu-exporter.yaml

# Eliminar kube-prometheus-stack
microk8s helm3 uninstall kube-prom-stack -n monitoring
kubectl delete namespace monitoring

# Eliminar Intel GPU Device Plugin
kubectl delete -f \
  https://raw.githubusercontent.com/intel/intel-device-plugins-for-kubernetes/v0.34.1/deployments/gpu_plugin/base/intel-gpu-plugin.yaml

# Verificar que no queda nada
kubectl get pods -A
kubectl get ns
```
