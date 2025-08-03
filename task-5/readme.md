# Разграничение трафика между сервисами в Kubernetes

## Описание задачи
В рамках задания необходимо развернуть четыре сервиса в Kubernetes в одном namespace (`propdevelopment`) и изолировать трафик к одному из сервисов (`admin-backend-api`) от всех остальных подов, кроме разрешённых.

В качестве приложения используется образ **Nginx**, дополнительная бизнес-логика не требуется.

## Структура решения
Решение состоит из трёх YAML-файлов:
1. **deployments.yaml** — описывает развёртывание четырёх сервисов.
2. **services.yaml** — описывает соответствующие сервисы для доступа к подам.
3. **network-policy.yaml** — задаёт сетевые политики, ограничивающие взаимодействие подов.

## Развёртываемые сервисы
Внутри namespace `propdevelopment` развёрнуты следующие сервисы с соответствующими метками:

| Сервис                 | Метка `role`           | Назначение                                     |
|-----------------------|-----------------------|------------------------------------------------|
| front-end             | `frontend`            | Клиентский фронтенд                            |
| back-end-api          | `backend-api`         | Публичный API для клиентского фронтенда        |
| admin-front-end       | `admin-frontend`      | Административный фронтенд                     |
| admin-back-end-api    | `admin-backend-api`   | Административный API (только для админского FE)|

## Изоляция трафика
- Применена политика **default-deny** — весь входящий трафик в namespace блокируется по умолчанию.
- Сервис `admin-backend-api` доступен **только** для подов с меткой `role: admin-frontend`.
- Все остальные подключения к `admin-backend-api` запрещены.

## Файлы решения

### 1. Deployments
Файл `deployments.yaml` содержит описание `Deployment` для каждого сервиса:
- Образ `nginx`.
- Метки `role` для каждой роли.
- Один реплика для простоты (можно масштабировать).

### 2. Services
Файл `services.yaml` описывает объекты `Service` для доступа к подам:
- Порты сервиса — `80/TCP`.
- Селектор `role` соответствует каждой роли.

### 3. Network Policies
Файл `network-policy.yaml` содержит сетевые политики:
- `default-deny-ingress` — запрет входящего трафика ко всем подам.
- `admin-backend-api-allow-from-admin-frontend` — разрешает доступ к `admin-backend-api` только от `admin-frontend`.

## Развёртывание
Для применения конфигурации выполните:

kubectl apply -f deployments.yaml
kubectl apply -f services.yaml
kubectl apply -f network-policy.yaml

## Проверка созданных ресурсов:
kubectl get pods -n propdevelopment
kubectl get svc -n propdevelopment
kubectl get networkpolicy -n propdevelopment