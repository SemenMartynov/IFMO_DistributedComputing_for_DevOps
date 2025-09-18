# ЛР-3. Мониторинг кластера БД для WordPress

Цель, развернуть мониторинг кластера MariaDB (ЛР-2) и WordPress (ЛР-1) средствами Ansible. Стек мониторинга, Prometheus, Alertmanager, Grafana, node-exporter, mysqld-exporter, blackbox-exporter

## Что делает роль `monitoring`

* Создает директории под конфиги и данные в `/opt/monitoring`
* Кладет конфиги Prometheus, Alertmanager, Grafana provisioning, правила алертов
* Поднимает контейнеры:

  * Prometheus v2.54.1 на 9090, host network, флаги `--config.file`, `--web.enable-lifecycle`
  * Alertmanager v0.27.0 на 9093
  * Grafana 10.4.3 на 3000, admin логин/пароль из vars, автопровиженинг Prometheus data source
  * node-exporter v1.8.2 на 9100 (host/pid namespace, rootfs=/host)
  * mysqld-exporter v0.15.1 для primary на 9104 и replica на 9105
  * blackbox-exporter v0.25.0 на 9115
* Ждет готовность Prometheus и страницу логина Grafana

## Требования

* ЛР-1 и ЛР-2 уже выполнены на целевой ВМ. Контейнеры `wp-db-primary` и `wp-db-replica` живы, репликация работает
* Ansible 2.13+ на контроллере. Коллекции из `requirements.yml` установлены
* SSH-доступ к ВМ, пользователь с правами sudo без пароля или с `--ask-become-pass`
* Vault-пароль, если используем зашифрованные vars

## Проверки работоспособности

### Контейнеры мониторинга

```bash
ssh -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 \
  "sudo docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}' | egrep 'prometheus|grafana|alertmanager|exporter|node-exporter'"
```

```
mysqld-exporter-replica   prom/mysqld-exporter:v0.15.1     Up 3 hours              
mysqld-exporter-primary   prom/mysqld-exporter:v0.15.1     Up 3 hours              
grafana                   grafana/grafana:10.4.3           Up 4 hours              
prometheus                prom/prometheus:v2.54.1          Up 4 hours              
alertmanager              prom/alertmanager:v0.27.0        Up 5 hours              
blackbox-exporter         prom/blackbox-exporter:v0.25.0   Up 5 hours              
node-exporter             prom/node-exporter:v1.8.2        Up 5 hours     
```

### Порты слушают

```bash
ssh -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 \
  "sudo ss -ltnp | egrep ':9090|:9093|:3000|:9100|:9104|:9105|:9115' || true"
```

```
LISTEN 0      4096               *:3000            *:*    users:(("grafana",pid=476856,fd=13))                   
LISTEN 0      4096               *:9100            *:*    users:(("node_exporter",pid=424814,fd=3))              
LISTEN 0      4096               *:9090            *:*    users:(("prometheus",pid=476778,fd=7))                 
LISTEN 0      4096               *:9093            *:*    users:(("alertmanager",pid=426309,fd=8))               
LISTEN 0      4096               *:9115            *:*    users:(("blackbox_export",pid=425971,fd=3))            
LISTEN 0      4096               *:9104            *:*    users:(("mysqld_exporter",pid=494916,fd=3))            
LISTEN 0      4096               *:9105            *:*    users:(("mysqld_exporter",pid=494974,fd=3)) 
```

### Сводка targets

```bash
ssh -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 \
  "curl -sS 127.0.0.1:9090/api/v1/targets | python3 -c 'import sys,json; d=json.load(sys.stdin); \
t=d.get(\"data\",{}).get(\"activeTargets\",[]); \
[print(x[\"labels\"].get(\"job\"), x[\"labels\"].get(\"instance\"), x.get(\"health\"), x.get(\"lastError\",\"\")) for x in t]'"
```

```
blackbox-http http://127.0.0.1:8080/wp-admin/install.php up 
mysql-primary 127.0.0.1:9104 up 
mysql-replica 127.0.0.1:9105 up 
node 127.0.0.1:9100 up 
prometheus 127.0.0.1:9090 up 
```

### Blackbox по WordPress

```bash
ssh -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 \
  "curl -fsS 'http://127.0.0.1:9115/probe?module=http_2xx&target=http://127.0.0.1:8080/wp-login.php' | egrep '^(probe_http_status_code|probe_success)'"
```

```
probe_http_status_code 200
probe_success 1
```

### Наличие правил

```bash
ssh -o ConnectTimeout=5 -o ConnectionAttempts=3 -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 \
  "curl -sS 127.0.0.1:9090/api/v1/rules | egrep '\"name\":\"(InstanceDown|MySQLExporterDown|MySQLReplicationLag)\"'"
```


```
kirilldikalin@MacBook-Air-Kirill-2 IFMO_DistributedComputing_for_DevOps % ssh -o ConnectTimeout=5 -o ConnectionAttempts=3 -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 \
  "curl -sS 127.0.0.1:9090/api/v1/rules | egrep '\"name\":\"(InstanceDown|MySQLExporterDown|MySQLReplicationLag)\"'"
{"status":"success","data":{"groups":[{"name":"infra","file":"/etc/prometheus/rules/alert_rules.yml","rules":[{"state":"inactive","name":"InstanceDown","query":"up == 0","duration":120,"keepFiringFor":0,"labels":{"severity":"critical"},"annotations":{"description":"{{ $labels.job }} on {{ $labels.instance }} is down","summary":"Instance down"},"alerts":[],"health":"ok","evaluationTime":0.00035624,"lastEvaluation":"2025-09-18T19:08:33.125009004Z","type":"alerting"},{"state":"inactive","name":"MySQLExporterDown","query":"up{job=~\"mysql-primary|mysql-replica\"} == 0","duration":120,"keepFiringFor":0,"labels":{"severity":"warning"},"annotations":{"description":"Exporter {{ $labels.job }} on {{ $labels.instance }} is not scraping","summary":"MySQL exporter down"},"alerts":[],"health":"ok","evaluationTime":0.00010662,"lastEvaluation":"2025-09-18T19:08:33.125369926Z","type":"alerting"},{"state":"inactive","name":"MySQLReplicationLag","query":"mysql_slave_status_seconds_behind_master \u003e 10","duration":300,"keepFiringFor":0,"labels":{"severity":"warning"},"annotations":{"description":"Lag {{ $value }}s on {{ $labels.instance }}","summary":"Replication lag"},"alerts":[],"health":"ok","evaluationTime":0.000062582,"lastEvaluation":"2025-09-18T19:08:33.125479521Z","type":"alerting"}],"interval":30,"limit":0,"evaluationTime":0.0005589,"lastEvaluation":"2025-09-18T19:08:33.124985225Z"}]}}
```

### Readiness/доступность сервисов

```bash
ssh -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 "curl -fsS 127.0.0.1:9090/-/ready && echo OK" || true
ssh -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 "curl -fsS 127.0.0.1:9093/-/ready && echo OK"
ssh -i ~/.ssh/itmo/itmo_key distributedadmin@51.250.25.239 "curl -sS -o /dev/null -w 'HTTP=%{http_code}\n' http://127.0.0.1:3000/login"
```

```
Prometheus Server is Ready.
OK
OKOK
HTTP=200
```

Скрины UI

![Скрин1](./Prometheus_1.png)

![Скрин2](./Prometheus_2.png)