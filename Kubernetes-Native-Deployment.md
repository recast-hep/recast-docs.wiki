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

#sometimes it's useful to get a in-cluster container for testing
```
kubectl run --image cern/cc7-base testing --  tail -f /dev/null
```

# Example Deployment Files

```
infra.yml
---------
InternalServiceType: NodePort
ResourceRequirements: false
Storage:
  Type: localfs
  HostFS:
    CCPath: /Users/lukas/Code/example/data/controlcenter
    FrontendPath: /Users/lukas/Code/example/data/frontend
    WorkerPath: /Users/lukas/Code/example/data/worker
    InfraPath: /Users/lukas/Code/example/data/infra
    WorkflowSvcPath: /Users/lukas/Code/example/data/wflowserver
    YadageSvcPath: /Users/lukas/Code/example/data/yadagesvc
wflow.yml
---------
ImageTags:
  worker: dev
  wflow_server: dev
  wflow_logging: dev
files:
  shiptarget_id_rsa: secrets/wflowserver/id_rsa
  shiptarget_id_rsa_pub: secrets/wflowserver/id_rsa.pub
yad.yml
---------
InternalServiceType: NodePort
ResourceRequirements: false
NodeAffinity: false
OAuth:
  Dummy: true
ImageTags:
  yadage_web: dev
files:
  yadage_ssl_crt: secrets/yadagesvc/ssl.crt
  yadage_ssl_key: secrets/yadagesvc/ssl.key
```

For CephFS based infrastructure
```
infra.yml
-----
InternalServiceType: NodePort
ResourceRequirements: false
Storage:
  Type: cephfs
  CephFS:
    AuthKey: '[INSERT_KEY]'
    Monitors:
    - '[INSERT_MONITOR_1]'
    - '[INSERT_MONITOR_2]'
    - '[INSERT_MONITOR_3]'
    Path: '[INSERT_PATH]'
    User: '[INSERT_USER]'
```
