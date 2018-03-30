make sure you have access to `kubectl` and `helm`

```
git clone https://github.com/recast-hep/recast-cloudutils.git
cd recast-cloudutils 
git checkout dev
git submodule update --init --recursive
pip install -e .
cd ..
```

```
kubectl apply  -f recast-cloudutils/kube-state-metrics/kubernetes
kubectl create -f recast-cloudutils/helm/tiller_rbac.yml
helm init --service-account tiller
```

```
make secrets data -f ./recast-cloudutils/utils/Makefile

helm install ./recast-cloudutils/helm/infra -f infra.yml
recast-cloud make_helm_values wflow.yml|helm install ./recast-cloudutils/helm/wflowserver -f -
recast-cloud make_helm_values yad.yml|helm install ./recast-cloudutils/helm/yadsvc -f -
```