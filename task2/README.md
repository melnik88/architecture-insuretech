# Задание 2. Динамическое масштабирование контейнеров

Это задание демонстрирует настройку автоматического масштабирования приложений в Kubernetes на основе различных метрик.

> **Примечание:** Инструкции используют Colima - легковесную альтернативу Docker Desktop для macOS с встроенной поддержкой Kubernetes. Особенно рекомендуется для пользователей с процессорами Apple Silicon (M1/M2/M3).

## Структура файлов

- [`deployment.yaml`](deployment.yaml) - манифест Deployment для тестового приложения
- [`service.yaml`](service.yaml) - манифест Service для доступа к приложению
- [`hpa-memory.yaml`](hpa-memory.yaml) - HPA для масштабирования по утилизации памяти (Часть 1)
- [`hpa-rps.yaml`](hpa-rps.yaml) - HPA для масштабирования по RPS (Часть 2)
- [`locustfile.py`](locustfile.py) - сценарий нагрузочного тестирования
- [`servicemonitor.yaml`](servicemonitor.yaml) - ServiceMonitor для экспорта метрик в Prometheus
- [`prometheus-values.yaml`](prometheus-values.yaml) - конфигурация для установки Prometheus

## Часть 1. Масштабирование по утилизации памяти

### Предварительные требования

1. Установленный Colima
2. Установленный kubectl
3. Установленный Locust для нагрузочного тестирования

### Шаг 1. Запуск локального кластера Kubernetes

```bash
# Запуск Colima с Kubernetes (k3s)
colima start

# Переключение контекста kubectl
kubectl config use-context colima

# Проверка кластера
kubectl get nodes

# Проверка metrics-server (в k3s встроен по умолчанию)
kubectl get deployment metrics-server -n kube-system
```

**Примечание:** Colima - это легковесная альтернатива Docker Desktop для macOS, которая включает встроенную поддержку Kubernetes через k3s. Особенно эффективна на Apple Silicon (M1/M2/M3).

### Шаг 2. Сборка образа приложения (для локального использования)

```bash
# Переход в директорию с исходным кодом
cd scaletestapp

# Сборка Docker образа
docker build -t scaletestapp:local .

# Возврат в директорию task2
cd ..
```

**Примечание:** Образ из Yandex Container Registry (`cr.yandex/crp742p3qacifd2hcon2/scaletestapp:latest`) может быть недоступен без авторизации. Поэтому рекомендуется собрать образ локально.

### Шаг 3. Развертывание приложения

```bash
# Применение манифестов
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Проверка статуса подов
kubectl get pods -l app=scaletestapp

# Проверка сервиса
kubectl get svc scaletestapp
```

### Шаг 4. Настройка HPA для масштабирования по памяти

```bash
# Применение HPA
kubectl apply -f hpa-memory.yaml

# Проверка статуса HPA
kubectl get hpa scaletestapp-hpa-memory

# Детальная информация о HPA
kubectl describe hpa scaletestapp-hpa-memory
```

### Шаг 5. Генерация нагрузки с помощью Locust

```bash
# Получение URL сервиса
# Сервис доступен через NodePort на localhost
kubectl get svc scaletestapp
# Используйте http://localhost:<NodePort> (например, http://localhost:31991)

# В отдельном терминале запустить Locust
# Убедитесь, что locustfile.py находится в текущей директории
locust

# Откройте браузер и перейдите на http://localhost:8089
# Настройте параметры теста:
# - Number of users: 100
# - Spawn rate: 10
# - Host: http://localhost:31991 (или ваш NodePort)
```

### Шаг 6. Мониторинг масштабирования

```bash
# Наблюдать за изменениями в терминале
kubectl get hpa scaletestapp-hpa-memory --watch

# Просмотр количества реплик
kubectl get deployment scaletestapp --watch

# Просмотр использования ресурсов
kubectl top pods -l app=scaletestapp
```

### Ожидаемый результат

При увеличении нагрузки:
1. Утилизация памяти подов возрастет
2. Когда утилизация превысит 80%, HPA начнет создавать новые реплики
3. Количество реплик будет увеличиваться до максимального значения (10)
4. После снижения нагрузки количество реплик постепенно уменьшится

## Часть 2. Масштабирование по RPS (запросы в секунду)

### Шаг 1. Установка Prometheus

```bash
# Добавление репозитория Helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Установка Prometheus с prometheus-adapter
helm install prometheus prometheus-community/kube-prometheus-stack \
  -f prometheus-values.yaml

# Проверка установки
kubectl get pods -l "release=prometheus"

# Ожидание готовности всех подов
kubectl wait --for=condition=ready pod -l "release=prometheus" --timeout=300s
```

### Шаг 2. Настройка экспорта метрик

```bash
# Удаление предыдущего HPA (если применялся)
kubectl delete hpa scaletestapp-hpa-memory

# Применение ServiceMonitor для сбора метрик
kubectl apply -f servicemonitor.yaml

# Проверка ServiceMonitor
kubectl get servicemonitor scaletestapp-monitor
```

### Шаг 3. Проверка метрик в Prometheus

```bash
# Проброс порта для доступа к Prometheus UI
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090

# Откройте браузер и перейдите на http://localhost:9090
# В разделе Graph выполните запрос:
# rate(http_requests_total[1m])

# Проверка targets
# Перейдите в Status -> Targets
# Убедитесь, что endpoint scaletestapp отображается и имеет статус UP
```

### Шаг 4. Установка prometheus-adapter

```bash
# Установка prometheus-adapter для custom metrics
helm install prometheus-adapter prometheus-community/prometheus-adapter \
  --set prometheus.url=http://prometheus-kube-prometheus-prometheus.default.svc \
  --set prometheus.port=9090 \
  --set rules.default=false \
  --set-string 'rules.custom[0].seriesQuery'='http_requests_total{namespace!="",pod!=""}' \
  --set-string 'rules.custom[0].resources.overrides.namespace.resource'='namespace' \
  --set-string 'rules.custom[0].resources.overrides.pod.resource'='pod' \
  --set-string 'rules.custom[0].name.matches'='^(.*)_total' \
  --set-string 'rules.custom[0].name.as'='${1}_per_second' \
  --set-string 'rules.custom[0].metricsQuery'='rate(<<.Series>>{<<.LabelMatchers>>}[1m])'

# Проверка доступности custom metrics
kubectl get apiservice v1beta1.custom.metrics.k8s.io

# Проверка метрик
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1" | jq .
```

### Шаг 5. Применение HPA для масштабирования по RPS

```bash
# Применение HPA
kubectl apply -f hpa-rps.yaml

# Проверка статуса HPA
kubectl get hpa scaletestapp-hpa-rps

# Детальная информация
kubectl describe hpa scaletestapp-hpa-rps
```

### Шаг 6. Генерация нагрузки и мониторинг

```bash
# Запуск Locust (аналогично Части 1)
locust

# В браузере (http://localhost:8089) настройте:
# - Number of users: 200
# - Spawn rate: 20
# - Host: http://localhost:<NodePort> (например, http://localhost:31991)

# Мониторинг в отдельных терминалах:

# Терминал 1: Наблюдение за HPA
kubectl get hpa scaletestapp-hpa-rps --watch

# Терминал 2: Наблюдение за подами
kubectl get pods -l app=scaletestapp --watch

# Терминал 3: Метрики RPS
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1/namespaces/default/pods/*/http_requests_per_second" | jq .
```

### Ожидаемый результат

При увеличении нагрузки:
1. Метрика `http_requests_per_second` будет расти
2. Когда среднее значение RPS на под превысит 100, HPA создаст новые реплики
3. Количество реплик будет масштабироваться от 1 до 10
4. После снижения нагрузки количество реплик уменьшится

## Очистка ресурсов

```bash
# Удаление всех созданных ресурсов
kubectl delete -f .
helm uninstall prometheus 2>/dev/null || true
helm uninstall prometheus-adapter 2>/dev/null || true

# Остановка Colima
colima stop

# Удаление Colima (опционально)
colima delete
```

## Примечания

1. Образ приложения: `cr.yandex/crp742p3qacifd2hcon2/scaletestapp:latest`
2. Приложение предоставляет два endpoint:
   - `GET /` - возвращает идентификатор пода
   - `GET /metrics` - возвращает метрики в формате Prometheus
3. Метрика `http_requests_total` подсчитывает количество запросов к endpoint `/`
4. Для корректной работы HPA необходимо, чтобы metrics-server был активен
5. Для масштабирования по custom metrics требуется prometheus-adapter
