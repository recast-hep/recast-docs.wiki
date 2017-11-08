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

for i in `seq 1 3`;do 
 kubectl label node $minions[$i] role=$roles[$i]
done

recast-cloud make_helm_values local_deploy.yml .. local_filled.yml
helm install ../../helm/recastchart -f local_filled.yml

kubectl exec $(kubectl get pods|grep frontend |awk '{print $1}') \
-- recast-frontend-admin create_db -c /secrets/config/config.yaml

kubectl exec $(kubectl get pods|grep frontend |awk '{print $1}') \
-- recast-frontend-admin fill_db -c /secrets/config/config.yaml

kubectl exec -it $(kubectl get pods|grep control-center |awk '{print $1}') \
-- recast-control-center-admin rebuild_catalogue -c /secrets/config/config.yaml



## Switch Hostnames

for x in $hostnames;do
done

for i in `seq 1 3`;do 
  openstack server unset --property landb-alias $(dig "$hostnames[$i].cern.ch|grep CNAME|awk '{print $NF}'|sed 's|.cern.ch.||');
  openstack server set --property landb-alias=$hostnames[$i] $minions[$i]
done




```
