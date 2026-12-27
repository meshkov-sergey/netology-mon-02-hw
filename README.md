# Домашнее задание к занятию «14. Средство визуализации Grafana» — Мешков Сергей

---

## Задание 1. Запуск Prometheus + Grafana и подключение Datasource

### 1. Развёртывание стека

Создан `docker-compose.yml` на основе `help`-манифеста с тремя сервисами: `prometheus`, `nodeexporter`, `grafana`. Запуск:

```bash
docker compose up -d
```

**Флаги:** `up` — создать и запустить контейнеры, `-d` — в фоне (detach).

Проверка, что контейнеры поднялись:

```bash
docker ps
```

Все три сервиса в статусе `Up`: `grafana`, `prometheus`, `nodeexporter`.

![Статус контейнеров](img/00_docker_ps.png)

### 2. Проверка Prometheus

В `docker-compose.yml` у Prometheus указан `expose: 9090`, а не `ports`, поэтому порт доступен только внутри Docker-сети `monitor-net`. Проверка из контейнера Grafana:

```bash
docker exec grafana wget -qO- http://prometheus:9090/api/v1/targets | head
```

В ответе `"health":"up"` для джоба `nodeexporter` — Prometheus видит цель.

### 3. Подключение Prometheus как Datasource

В Grafana (`http://localhost:3000`, логин `admin` / `admin`) открыто **Configuration → Data Sources → Add data source → Prometheus**. URL: `http://prometheus:9090`. Нажата **Save & Test** — «Data source is working».

![Список подключённых Datasource в Grafana](img/01_grafana_datasource.png)

---
## Задание 2. Dashboard с панелями и PromQL-запросами

Создан Dashboard **Node Exporter Dashboard** с четырьмя панелями.

### PromQL-запросы

**1. CPU utilization (100 - idle):**
```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

**2. CPULA 1/5/15:**
```promql
node_load1
```
```promql
node_load5
```
```promql
node_load15
```

**3. Количество свободной оперативной памяти:**
```promql
node_memory_MemAvailable_bytes
```

**4. Количество места на файловой системе:**
```promql
node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay"}
```

### Пояснения к запросам

- **CPU utilization**: `rate(node_cpu_seconds_total{mode="idle"}[5m])` — скорость роста idle-времени CPU; `100 - ...` даёт процент утилизации.
- **CPULA**: `node_load1`, `node_load5`, `node_load15` — load average за 1, 5 и 15 минут.
- **RAM**: `node_memory_MemAvailable_bytes` — доступная память (учитывает кэш, который можно освободить).
- **Диск**: `node_filesystem_avail_bytes` с фильтром `mountpoint="/"` и исключением `tmpfs|overlay` — свободное место на корневой ФС.

### Панели

Для RAM и диска использована визуализация **Gauge** с единицами `bytes(IEC)` и порогами в режиме **Absolute** (Base — зелёный, красный порог убран), чтобы отображались человекочитаемые GiB.

![Итоговая Dashboard](img/06_dashboard_full.png)

## Задание 3. Alert-правило для Dashboard

Для панели **CPU utilization (100 - idle)** создано alert-правило.

### Настройки алерта

- **Name**: `High CPU utilization`
- **Evaluate every**: `1m`, **For**: `5m`
- **Condition**: `WHEN avg() OF query(A, 5m, now) IS ABOVE 80`

**Пояснение:** алерт срабатывает, если среднее значение CPU utilization за 5 минут превышает 80% и держится на этом уровне 5 минут (`For: 5m`).

После сохранения панели на Dashboard рядом с её заголовком появляется индикатор состояния алерта: зелёное сердце — Normal, красное разбитое — Alerting.

![Alert-правило для панели CPU](img/07_grafana_alert_rule.png)

## Задание 4. Сохранение Dashboard в JSON Model

Dashboard сохранён через **Dashboard settings → JSON Model**. Содержимое сохранено в файл `dashboard.json` в корне репозитория.

Первые 20 строк файла:

![Листинг dashboard.json (первые 20 строк)](img/08_dashboard_json_head.png)

Полный файл: [dashboard.json](dashboard.json)

---

## Автор
- **Студент**: Мешков Сергей
- **Курс**: Netology, DevOps
