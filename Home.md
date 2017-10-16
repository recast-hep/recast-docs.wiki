Welcome to the recast-docs wiki!

```
minikube start
eval $(minikube docker-env)
```

```
helm init

hostnames=(recast-control recast-frontend-beta yadage)
minions=($(kubectl get no|grep minion|awk '{print $1}'|head -n3))
roles=(ccnode frontendnode yadagesvcnode)

for x in $hostnames;do
  openstack server unset --property landb-alias $(dig "$x".cern.ch|grep CNAME|awk '{print $NF}'|sed 's|.cern.ch.||');
done

for i in `seq 1 3`;do 
  openstack server set --property landb-alias=$hostnames[$i] $minions[$i]
done

for i in `seq 1 3`;do 
 kubectl label node $minions[$i] role=$roles[$i]
done


recast-cloud make_helm_values local_deploy.yml .. local_filled.yml
helm install ../../helm/recastchart -f local_filled.yml

kubectl exec -it frontend-XXXX -- recast-frontend-admin create_db -c /secrets/config/config.yaml
kubectl exec -it frontend-XXXX -- recast-frontend-admin fill_db -c /secrets/config/config.yaml
kubectl exec -it control-center-XXXX -- recast-control-center-admin rebuild_catalogue -c /secrets/config/config.yaml


```
