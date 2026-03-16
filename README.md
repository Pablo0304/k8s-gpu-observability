# GPU Observability en Kubernetes

Guías de instalación y configuración de un stack de monitorización de GPU en Kubernetes single-node con Prometheus y Grafana.

Cubre dos escenarios habituales de laboratorio:

- **[Intel](./intel/README.md)** — iGPU integrada Intel (Arrow Lake / Arc) en MicroK8s sobre bare-metal
- **[NVIDIA](./nvidia/README.md)** — GPU NVIDIA (Tesla T4) en K3s sobre VM OpenStack _(pendiente)_

---

## Arquitectura común

En ambos casos el stack sigue el mismo patrón:

```
GPU física
    │
    ▼
Device Plugin (K8s)     ← registra la GPU como recurso del clúster
    │
    ▼
Exporter (DaemonSet)    ← lee métricas del dispositivo, expone /metrics
    │
    ▼
Prometheus              ← scraping vía ServiceMonitor
    │
    ▼
Grafana                 ← dashboards
```

La diferencia entre Intel y NVIDIA está en las capas inferiores — el Device Plugin y el Exporter cambian, el resto del stack es idéntico.

---

## Comparativa

|                       | Intel (iGPU Arc)                                 | NVIDIA (Tesla T4)                                  |
| --------------------- | ------------------------------------------------ | -------------------------------------------------- |
| **Kubernetes**        | MicroK8s                                         | K3s                                                |
| **Device Plugin**     | Intel GPU Device Plugin                          | NVIDIA GPU Operator                                |
| **Recurso K8s**       | `gpu.intel.com/i915`                             | `nvidia.com/gpu`                                   |
| **Exporter**          | intel-gpu-exporter (onedr0p)                     | DCGM Exporter (oficial NVIDIA)                     |
| **Métricas**          | Frecuencia, uso de motores, potencia del paquete | Utilización, VRAM, temperatura, potencia, SM clock |
| **Dashboard Grafana** | ID 23251                                         | ID 12239                                           |
| **Cobertura en iGPU** | Parcial (sin temperatura ni VRAM)                | N/A                                                |

---

## Notas

El caso Intel usa `intel-gpu-top` como fuente de métricas a través de un exporter no oficial ([onedr0p/intel-gpu-exporter](https://github.com/onedr0p/intel-gpu-exporter), abandonado desde mayo 2025). No existe un exporter oficial de Prometheus para iGPUs Intel integradas — `xpu-smi` solo cubre GPUs discretas Arc y tarjetas de datacenter.

El caso NVIDIA usa DCGM Exporter, que el GPU Operator despliega automáticamente, y proporciona cobertura de métricas significativamente más completa.
