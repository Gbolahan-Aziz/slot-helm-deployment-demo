mkdir slot-helm-demo && cd slot-helm-demo
helm create slot-platform
cd slot-platform

rm -rf templates/*
mkdir -p templates

helm template slots ./slot-platform -n demo-slots
kubectl create ns demo-slots
helm upgrade --install slots ./slot-platform -n demo-slots
1

kubectl get pods -n demo-slots
kubectl get svc -n demo-slots

Edit values.yaml 
- Set Prometheus.enabled: false
- Add new service (mailhog)

mailhog:
  enabled: true
  port: 8025
  image:
    repository: mailhog/mailhog
    tag: "v1.0.1"
  create:
    service: true
    config: false