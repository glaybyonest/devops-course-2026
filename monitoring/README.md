# monitoring

Стек наблюдаемости для VM `devops-vm`: Prometheus, Grafana, Node Exporter и cAdvisor.
Разворачивается в Docker Compose; интерфейсы слушают только `127.0.0.1`, доступ — через
SSH-туннель.

## Состав

| Файл | Назначение |
|---|---|
| `compose.yml` | сервисы стека, тома `prometheus-data` и `grafana-data` |
| `prometheus.yml` | задания сбора: `prometheus`, `node` (9100), `cadvisor` (18080) |
| `datasources.yml` | провижининг источника Grafana с фиксированным `uid` |
| `dashboard.json` | экспорт дашборда «DevOps VM — Сецков» (5 панелей) |

## Запуск на VM

```bash
mkdir -p ~/monitoring && cd ~/monitoring    # скопировать сюда четыре файла
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

Доступ к интерфейсам — через туннель с управляющего узла:

```bash
ssh -i ~/.ssh/devops_vm -N \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@<IP>
```

Prometheus: http://127.0.0.1:9090, Grafana: http://127.0.0.1:3000 (вход по логину,
пароль задаётся при первом запуске и в репозиторий не попадает).

## Запросы панелей

- VM CPU: `100 * (1 - avg(rate(node_cpu_seconds_total{job="node",mode="idle"}[1m])))`
- VM RAM: `100 * (1 - node_memory_MemAvailable_bytes{job="node"} / node_memory_MemTotal_bytes{job="node"})`
- Container CPU: `100 * sum by (name) (rate(container_cpu_usage_seconds_total{job="cadvisor",name!=""}[1m]))`
- Container RAM: `container_memory_working_set_bytes{job="cadvisor",name!=""} / 1024 / 1024`
- Targets up: `up`

Состояние (метрики и база Grafana) хранится в именованных томах, поэтому переживает
`docker compose down` и пересоздание контейнеров; `down -v` удаляет тома вместе с данными.
