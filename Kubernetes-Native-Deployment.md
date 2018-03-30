make sure you have access to `kubectl` and `helm`

```
git clone --recursive https://github.com/recast-hep/recast-cloudutils.git
cd recast-cloudutils && pip install -e . && cd -
```

```
kubectl apply  -f kube-state-metrics/kubernetes
kubectl create -f recast-cloudutils/helm/tiller_rbac.yml
helm init --service-account tiller
```

```
helm install ../recast-cloudutils/helm/infra -f deploy_infra/deploy.yml

make secrets -f ../recast-cloudutils/utils/Makefile
recast-cloud make_helm_values wflow.yml secrets|helm install ../recast-cloudutils/helm/wflowsvc -f -
recast-cloud make_helm_values yad.yml secrets|helm install ../recast-cloudutils/helm/yadsvc -f -
```