Welcome to the recast-docs wiki!

```
minikube start
eval $(minikube docker-env)
```

```
helm init
recast-cloud make_helm_values local_deploy.yml .. local_filled.yml
helm install ../../helm/recastchart -f local_filled.yml

kubectl exec -it frontend-XXXX -- recast-frontend-admin create_db -c /secrets/config/config.yaml
kubectl exec -it frontend-XXXX -- recast-frontend-admin fill_db -c /secrets/config/config.yaml
kubectl exec -it control-center-XXXX -- recast-control-center-admin rebuild_catalogue -c /secrets/config/config.yaml
```
