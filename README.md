# arus-rancher-charts

Colección de Helm charts personalizados para la orquestación de servicios empresariales (principalmente **logging y monitoreo**) en plataformas basadas en Kubernetes y **Rancher 2.x**. Los charts siguen la estructura de catálogo de Rancher (`app-readme.md` + `questions.yml`) para poder desplegarse desde la UI de Rancher, e incluyen scripts operativos de apoyo para OpenSearch/Elasticsearch.

## Tecnologías

- Helm 2/3 y catálogos de Rancher 2.x
- Elasticsearch OSS / Open Distro / OpenSearch, Fluent Bit, Kibana / OpenSearch Dashboards
- Prometheus y Grafana
- Drone CI + chart-testing (lint de charts)
- Bash, `kubectl`, `curl`, `jq`

## Estructura del repositorio

```
.
├── README.md
└── charts-custom/
    ├── .drone.yml                 # Pipeline de Drone para lint de charts
    ├── README.md                  # Guía de estructura de charts de Rancher (questions.yml, app-readme.md)
    ├── test/.testenv              # Configuración de chart-testing
    └── charts/
        ├── efk/
        │   ├── v0.1.2/ v0.1.3/ v0.1.4/   # Elasticsearch + Fluent Bit + Kibana (subcharts)
        ├── grafana/v0.0.31/              # Grafana para kube-prometheus (incluye dashboards)
        ├── prometheus/v6.2.1/            # Prometheus (dependencia empaquetada grafana-0.0.31.tgz)
        ├── opendistro-es/                # Open Distro for Elasticsearch 1.13.2 (+ Kibana)
        ├── opensearch/                   # OpenSearch con ajustes propios
        │   ├── templates/                # incluye pv.yaml y es-service-efk.yaml personalizados
        │   └── scripts/
        │       ├── creacion-usuarios/    # Roles y usuarios internos del plugin de seguridad
        │       ├── k8s-backup/           # Export de recursos del namespace efk
        │       └── migracion-datos/      # Backup/restore de índices vía snapshots
        └── opensearch-dashboards/        # OpenSearch Dashboards
```

## Charts incluidos

| Chart | Versión chart | Versión app / imagen | Descripción |
|-------|---------------|----------------------|-------------|
| `efk` | 0.1.2 – 0.1.4 | Elasticsearch/Kibana OSS 6.4.2, Fluent Bit 0.13.0 | Stack EFK con subcharts `elasticsearch`, `fluent-bit` y `kibana` habilitables por condición (`<subchart>.enabled`). |
| `grafana` | 0.0.31 | 5.1.2 | Grafana para kube-prometheus, con dashboards incluidos. |
| `prometheus` | 6.2.1 | 2.2.1 | Sistema de monitoreo y base de datos de series de tiempo. |
| `opendistro-es` | 1.13.2 | 1.13.2 | Open Distro for Elasticsearch y Kibana (incluye `values-nonroot.yaml`). |
| `opensearch` | 1.0.0 | `opensearchproject/opensearch:1.0.1` | OpenSearch con configuración de seguridad, PV local y servicio de compatibilidad `efk-elasticsearch`. |
| `opensearch-dashboards` | 1.0.0 | `opensearchproject/opensearch-dashboards:1.0.1` | UI de OpenSearch; por defecto apunta a `http://opensearch-cluster-master:9200`. |

> Nota: `efk/v0.1.4/Chart.yaml` declara `version: 0.1.3`; conviene alinearlo con el nombre del directorio.

### Personalizaciones del chart `opensearch`

- **Almacenamiento local** (`templates/pv.yaml`): crea el `StorageClass` `local-storage-es` (sin aprovisionador, `Retain`), un `PersistentVolume` en la ruta del nodo `/data/monitoreo/elastic` con afinidad a nodos etiquetados `group=monitoreo`, y el PVC `es-data-elasticsearch-0`. El tamaño se toma de `persistence.size`.
- **Servicio de compatibilidad** (`templates/es-service-efk.yaml`): expone el clúster como `efk-elasticsearch` para clientes que esperaban el stack EFK anterior.
- **Preguntas de Rancher** (`questions.yml`): persistencia y tamaño, ingress, `esJavaOpts` (por defecto `-Xms6g -Xmx6g`), memoria (`7Gi`) y CPU (`4`) del contenedor, y habilitación de `securityConfig`.

## Requisitos previos

- Clúster Kubernetes administrado con Rancher 2.x (o Helm CLI).
- Para `opensearch` con `pv.yaml`: nodo etiquetado con `group=monitoreo` y el directorio `/data/monitoreo/elastic` creado.
- Parámetro de kernel `vm.max_map_count` ≥ 262144 en los nodos de búsqueda (el chart lo define en `sysctlVmMaxMapCount`).

## Instalación

### Como catálogo de Rancher

1. En Rancher: *Tools → Catalogs → Add Catalog*.
2. Indicar la URL de este repositorio Git y la rama.
3. Desplegar los charts desde *Apps → Launch*; Rancher mostrará las preguntas definidas en `questions.yml`.

### Con Helm CLI

```bash
# OpenSearch
helm install opensearch ./charts-custom/charts/opensearch \
  --namespace efk --create-namespace \
  --set persistence.size=50Gi

# OpenSearch Dashboards
helm install opensearch-dashboards ./charts-custom/charts/opensearch-dashboards \
  --namespace efk

# EFK (versión específica)
helm install efk ./charts-custom/charts/efk/v0.1.4 --namespace efk
```

### Lint de charts (Drone CI)

El pipeline `.drone.yml` usa la imagen `guangbo/chart-testing:v1.0.3`:

```bash
git remote add rancher-charts https://github.com/rancher/charts
git fetch rancher-charts master
chart_test.sh --config test/.testenv --no-install
```

## Scripts operativos (`charts/opensearch/scripts`)

### `creacion-usuarios/`

- `README.md`: define los perfiles (`admin`, soporte, cliente, seguridad) y los comandos `PUT _plugins/_security/api/roles/...` y `rolesmapping/...` para los roles `arus_soporte`, `arus_seguridad` y `arus_cliente` (permisos sobre índices `auditoria-*`, `sso-logs-*`, `fluentbit-*`).
- `create-users.sh`: lee un CSV (`nombre,email,rol,uid`) y genera los comandos `PUT _plugins/_security/api/internalusers/<email>` para pegarlos en la consola de Dev Tools.
- `*.csv` / `*.commands`: listados de usuarios y comandos generados.

```bash
cd charts-custom/charts/opensearch/scripts/creacion-usuarios
# Editar INPUT en el script para elegir el CSV
./create-users.sh > nuevos-usuarios.commands
```

### `migracion-datos/`

Migración de índices entre clústeres mediante snapshots de tipo `fs` en el repositorio `my_fs_backup`:

- `es-backup.sh`: por cada índice de `indices.txt` (excluye `.kibana`) crea un snapshot, espera a que termine y lo comprime como `<indice>.tar.gz`.
- `es-restore.sh`: descomprime cada `<indice>.tar.gz`, restaura el snapshot y espera hasta que el número de documentos coincida; marca el índice como procesado con `<indice>.log`.
- `k8s-backup.sh`: exporta a JSON (limpiando metadatos con `jq`) los recursos del namespace `efk` y los recursos cluster-scoped.
- `README.md`: comandos de referencia (registro del repositorio de snapshots, `max_shards_per_node`, plantilla `daily_logs` con 5 shards y 0 réplicas, etc.).

Configurar antes de ejecutar las variables al inicio de cada script:

```bash
ELASTIC_HOST=<HOST>
ELASTIC_PORT=9200
SNAPSHOT_DIR=/data/arus-snapshot/
```

Los scripts sugieren ejecutarse desde un contenedor `yauritux/busybox-curl` con acceso al directorio de snapshots.

### `k8s-backup/create-backup.sh`

Exporta a YAML los recursos principales del namespace `efk`:

```bash
./create-backup.sh <directorio-destino>
```

## Notas y consideraciones

- **Seguridad:** varios archivos contienen credenciales por defecto o reales en texto plano (ver valores `adminPassword`, hashes de `securityconfig-secret.yaml`, contraseñas en scripts y en los README de scripts). Se recomienda eliminarlas del repositorio, rotarlas y usar `Secrets` / variables al desplegar.
- Los archivos de usuarios (`*.csv`, `*.commands`, `.xlsx`) contienen datos personales; evaluar si deben estar versionados.
- Las versiones de las imágenes (Elasticsearch 6.4.2, Open Distro 1.13.2, OpenSearch 1.0.1, Prometheus 2.2.1, Grafana 5.1.2) están desactualizadas.
- `es-backup.sh` y `es-restore.sh` ejecutan `rm -R` sobre los directorios de snapshot y temporales; verificar las rutas antes de usarlos.
- La guía completa de estructura de charts de Rancher y la referencia de `questions.yml` está en `charts-custom/README.md` (licencia Apache 2.0, Rancher Labs).
