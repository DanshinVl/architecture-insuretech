# Task2. Динамическое масштабирование контейнеров

В директории находятся Kubernetes-манифесты для тестового приложения `scaletestapp`:

- `deployment.yaml` — Deployment с одной начальной репликой, request памяти `2Mi` и лимитом памяти `30Mi`;
- `service.yaml` — Service `NodePort` на порту `30080`, приложение слушает `8080`;
- `hpa.yaml` — HorizontalPodAutoscaler по утилизации памяти, целевое значение `80%`, максимум `10` реплик;
- `locustfile.py` — сценарий нагрузки для `GET /`.

Команды для запуска:

```bash
minikube start
minikube addons enable metrics-server
eval $(minikube docker-env)
docker build -t scaletestapp:1.0.0 ../scaletestapp-main
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
kubectl get pods
kubectl get hpa scaletestapp
minikube service scaletestapp --url
locust -f locustfile.py
```

В интерфейсе Locust укажите URL, который вернула команда `minikube service scaletestapp --url`.
Для проверки масштабирования можно смотреть:

```bash
kubectl get hpa scaletestapp --watch
kubectl get pods -l app=scaletestapp --watch
```
